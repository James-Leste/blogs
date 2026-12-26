+++
date = '2026-12-01T22:59:32+02:00'
draft = false
title = 'gpuqueue v1: Building the Preemption Algorithm'
+++

# gpuqueue v1: Building the Preemption Algorithm

[gpuqueue](https://github.com/James-Leste/gpuqueue) is a Kubernetes operator
that queues GPU batch jobs and starts them strategically.

When a high-priority job arrives, the cluster is often already filled with Pods
from earlier jobs, some of which may be low-priority. To prevent high-priority
jobs from being starved, I added a preemption algorithm.

Preemption is attempted when a job can't be admitted for one of two reasons:

1. The queue doesn't have enough quota left for the job..
2. The cluster can't allocate enough resources for the job, even though there is
   enough quota.

This post describes the process of building the preemption algorithm for
gpuqueue v1.

I went through three versions of the algorithm:

1. **No preemption.** The urgent job waits.
2. **Greedy preemption.** Evict the lowest-priority jobs until it fits.
3. **Greedy preemption with a spare stage.** Do the same, then put back every
   victim that didn't need to go. This is the one I chose.

## The running example

Two nodes with 8 GPUs each, all in use:

| Running job | Priority | GPUs | Node |
|---|---|---|---|
| `serving` | 100 | 4 | `n1` |
| `low` | 1 | 4 | `n1` |
| `medium` | 5 | 8 | `n2` |

Now `urgent` arrives with priority 10. It has one Pod that needs 8 GPUs on a
single node. The queue has plenty of quota, so the only problem is space.

By eye, the answer is to evict `medium`. Evicting `low` doesn't help, because
`serving` holds the other half of `n1` and has a higher priority than `urgent`.

## 1. Admission without preemption

The first version only sorts waiting jobs in descending order by priority and
checks each one against the queue's quota, then the free GPUs. An admitted job
uses up quota and GPUs before the next job is checked.

```mermaid
flowchart LR
    A["Sort waiting jobs, highest priority first"] --> B{"Any jobs left?"}
    B -- No --> Z["Return results"]
    B -- Yes --> C["Take the next job"]
    C --> D{"Valid, within quota,<br/>and every Pod fits?"}
    D -- Yes --> E["Admit: deduct quota and GPUs"]
    D -- No --> F["Keep waiting, record the reason"]
    E --> B
    F --> B
```

```go
for _, job := range sortedJobs { // highest priority first
	result := Result{Job: job, Decision: Decide(job, queue, nodes)}
	if result.Decision.Admitted {
		nodes, result.Placement = updateNodes(job, nodes)
		queue.UsedGPUs += job.GPUsPerPod * job.Pods
	}
	results = append(results, result)
}
```

*`Decide` has no side effects: it answers "would this job fit?" without
reserving anything. Both later versions rely on that to try out evictions
safely.*

**In the example,** `urgent` is rejected with `InsufficientCapacity`, and waits.

### Cons

- **Priority only affects who is checked first.** Once a job is running, a more
  important one can't displace it.
- **Large jobs are prone to starvation.** A blocked job doesn't hold up the jobs
  behind it, so small low-priority jobs can keep taking GPUs as they free up.

## 2. Greedy preemption, lowest priority first

The first version of preemption simply greedily goes through the running jobs
whose priority are **strictly lower** than the blocked job in ascending order by
priority and dry-runs eviction on them until either the blocked job can fit or
reaching the end of the list.

```mermaid
flowchart LR
    A["Job blocked by quota or capacity"] --> B["Copy the cluster state"]
    B --> C["List running jobs with strictly<br/>lower priority, lowest first"]
    C --> D{"Any candidates left?"}
    D -- No --> X["Evict nothing,<br/>keep the original reason"]
    D -- Yes --> E["Release the next candidate<br/>and add it to the victims"]
    E --> F{"Does the job fit now?"}
    F -- No --> D
    F -- Yes --> G["Evict all victims, admit the job"]
```

```go
for _, r := range candidates { // strictly lower priority, lowest first
	queue = releaseJob(r, queue, nodes, nodeNameIndex)
	victims = append(victims, r)
	if Decide(job, queue, nodes).Admitted {

		return victims, true
	}
}
return nil, false // not enough even with every candidate gone
```

Two rules from this version survived into the final one:

- **Strictly lower priority only.** Two equal jobs can't keep evicting each
  other.
- **All or nothing.** If evicting every candidate still isn't enough, nobody is
  evicted.

**In the example,** it releases `low` (not enough), then `medium` (enough), and
evicts both.

### Cons

- **It evicts jobs for nothing.** `low` loses its progress, but its 4 GPUs on
  `n1` are no use to `urgent`. On the next pass, `low` can be admitted straight
  back onto the GPUs it was just evicted from.
- **It can't correct itself.** When `low` is released, the loop can't know that
  `medium` will be enough on its own. Once a job is on the list, it stays there.

### A detour: highest priority first

The obvious fix is to reverse the loop and try the highest-priority candidate
first. That solves the example, but only moves the waste. Here `low` and
`medium` run on separate nodes:

| Blocked job needs | `low` has | `medium` has | Lowest first | Highest first | Best |
|---|---|---|---|---|---|
| 8 GPUs | 4 | 8 | both | `medium` | `medium` |
| 4 GPUs | 4 | 4 | `low` | `medium` | `low` |
| 8 GPUs | 8 | 4 | `low` | both | `low` |

Highest first gets the first row right and the other two wrong. So the algorithm
needs a second pass.

## 3. Greedy preemption with a spare stage (chosen)

The final version keeps the greedy loop and treats its result as a draft. The
spare stage then walks back through the victims, from the last one chosen to the
first, and puts each one back. If the blocked job still fits, that victim is
spared. If not, it's released again.

```mermaid
flowchart LR
    A["Job blocked by quota or capacity"] --> B["Greedy stage: release lower-priority<br/>jobs, lowest first, until the job fits"]
    B --> C{"Does it ever fit?"}
    C -- No --> X["Evict nothing,<br/>keep the original reason"]
    C -- Yes --> D["Always keep the last victim"]
    D --> E{"Any other victims<br/>left to check?"}
    E -- "Yes, last chosen first" --> F["Put the victim back"]
    F --> G{"Does the job still fit?"}
    G -- Yes --> H["Spare it"]
    G -- No --> I["Release it again, keep as victim"]
    H --> E
    I --> E
    E -- No --> J["Evict the remaining victims,<br/>admit the job"]
```

```go
last := len(victims) - 1
needed = append(needed, victims[last]) // the job didn't fit without it
for _, v := range slices.Backward(victims[:last]) {
	queue = restoreJob(v, queue, nodes, nodeNameIndex)
	if !Decide(job, queue, nodes).Admitted {
		queue = releaseJob(v, queue, nodes, nodeNameIndex)
		needed = append(needed, v)
	}
}
slices.Reverse(needed) // back to the order they were chosen
```

**In the example,** the greedy stage picks `low` and `medium`. The spare stage
keeps `medium`, puts `low` back, and finds that `urgent` still fits on `n2`.
Only `medium` is evicted.

Two details matter here:

- **The last victim is never checked.** The greedy loop stops at the first
  victim that makes the job fit, so the job can't fit without it. Sparing others
  only takes GPUs away, so that stays true.
- **Going backwards protects priority.** Victims were chosen lowest priority
  first, so walking back gives the more important jobs the first chance to be
  spared.

### Why I chose it

| | No preemption | Greedy | Greedy + spare |
|---|---|---|---|
| `urgent` starts | No | Yes | Yes |
| Jobs evicted | none | `low`, `medium` | `medium` |
| GPUs interrupted | 0 | 12 | 8 |

It also gives two guarantees that are easy to explain to someone whose job was
just evicted:

1. **Every victim was needed.** If any one of them had kept running, the blocked
   job wouldn't have fit.
2. **The most important victim is as unimportant as possible.** Evicting every
   job with a lower priority than that victim wouldn't have been enough.

I am in good company: Kueue's [classic
preemption](https://kueue.sigs.k8s.io/docs/concepts/preemption/#classic-preemption)
also picks victims greedily, then goes back through them in reverse and drops
the ones it doesn't need.

### Cons

- **The victims aren't always the cheapest set.** Say a 1-GPU job is blocked,
  and the candidates are a 14-GPU training job at priority 1 and a 1-GPU
  notebook at priority 2. The training job goes first and makes enough room, so
  it's the last victim and is never spared. Evicting the notebook would have
  interrupted 1 GPU instead of 14.
- **Priority is the only cost.** A job that started a minute ago and one that is
  an hour from finishing a week-long run look the same.
- **Ties depend on input order.** Between equal priorities, the job listed first
  is evicted first. The caller has to choose an order that makes sense.

I accepted the first two for v1. Strict priority order is predictable, and
"lowest priority goes first" is a rule users can plan around.

## What production adds

The algorithm works on a snapshot where eviction is instant and nothing else
changes. A real cluster offers neither.

### Between the decision and the GPUs

- **Eviction takes time.** `releaseJob` frees GPUs in memory immediately.
  [Suspending a Kubernetes
  Job](https://kubernetes.io/docs/concepts/workloads/controllers/job/#suspending-a-job)
  sends its Pods a SIGTERM and honors their grace period, and they hold their
  GPUs until they exit. The controller has to suspend the victims, wait for the
  Pods to go, check quota and capacity again, and only then start the new job.
- **Freed GPUs need an owner.** While victims shut down, another queue could be
  given the GPUs they release. The victims would then have been evicted for
  nothing. The controller should save a claim *before* suspending anyone, and
  honor it across queues and restarts. A claim can't stop workloads that
  gpuqueue doesn't manage.
- **Snapshots go stale.** A job that was just admitted may not have Pods on
  nodes yet. If the next pass doesn't count it, the same GPUs are promised
  twice.
- **Admission isn't gang scheduling.** gpuqueue checks that every Pod fits, but
  by default kube-scheduler places them one by one, and may choose different
  nodes.
  A two-Pod job can evict two others and still start only one Pod. Kubernetes
  has native [gang
  scheduling](https://kubernetes.io/docs/concepts/scheduling-eviction/gang-scheduling/),
  in beta since v1.37 but disabled by default.

### Things the model doesn't see

- **Nodes aren't interchangeable.** gpuqueue only counts free GPUs. GPU models,
  taints, affinity, CPU and memory are all ignored, so it could evict a job from
  a node the new Pod isn't allowed to use.
- **Several queues share the same nodes.** `AdmitAll` handles one queue per call
  and can only evict jobs from that queue. The controller must carry GPU changes
  from one call to the next, and an urgent job can still be blocked by another
  team's low-priority work.
- **kube-scheduler preempts too.** If Pods use a `PriorityClass`, the scheduler
  can evict on its own, using different priorities from gpuqueue's. Setting
  [`preemptionPolicy:
  Never`](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#non-preempting-priority-class)
  in the `PriorityClass` of the Pods gpuqueue manages stops them from preempting
  others, but doesn't protect them from being preempted.

### The users whose jobs get evicted

- **Suspending isn't pausing.** The processes are stopped, and any work since
  the last checkpoint is lost. Jobs need to handle SIGTERM and save checkpoints,
  with a grace period long enough to do it.
- **The same job can be evicted again and again.** Strict priority prevents two
  jobs from evicting each other in a loop, but a steady stream of urgent work
  can keep restarting one unlucky job.
- **Evictions need an explanation.** `AdmitAll` already lists the victims on the
  job they made room for. The victim's owner should see it too, as a `Preempted`
  condition and an event that name the job responsible.

<!-- ## Possible improvements -->
<!---->
<!-- Roughly in the order I'd take them on: -->
<!---->
<!-- | Improvement | What it fixes | -->
<!-- |---|---| -->
<!-- | Suspend, wait, recheck, then start, with a saved claim | GPUs lost while victims shut down | -->
<!-- | Gang scheduling, plus a start deadline that requeues the job | Jobs that start only some of their Pods | -->
<!-- | Filter nodes by GPU type, taints and affinity before choosing victims | Evictions that can't help | -->
<!-- | Break ties by evicting the most recently started job first | Losing long-running work when priorities are equal | -->
<!-- | A minimum runtime before a job can be evicted, or a limit on evictions per job | Jobs that keep restarting | -->
<!-- | Compare victim sets by GPU-hours lost since the last checkpoint | Evicting a large job when a small one would do | -->
<!-- | Preemption across queues, with borrowing of unused quota | Urgent jobs blocked by another team's low-priority work | -->
<!-- | Metrics for evictions, spared victims and GPU-hours lost | Not knowing whether any of this is working | -->
<!---->
<!-- The cost-based one is the most tempting and the one we'd be most careful with. -->
<!-- It would sometimes evict a more important job because it's cheaper to restart, -->
<!-- which weakens the rule that makes today's behavior predictable. A safer first -->
<!-- step is to use cost only to choose between jobs of equal priority. -->
<!---->
## Summary

The next step is to investigate how to integrate the algorithm into
production-level environments and make a cluster do what the plan says.
