# The demo commands, explained

This page walks through the commands in [`demo.mp4`](demo.mp4) one step at a time. Each step shows
the frame from the video, then explains in plain words what the command asks for and how to read
its output. [`TRANSCRIPT.md`](TRANSCRIPT.md) has the same commands and output as text.

## Step 1: the GPU machines in the cluster

![Step 1 of the demo video: a table of the GPU machines in the cluster](explained/step-01.png)

The command asks Kubernetes for a table of the GPU machines in the cluster. It only reads
information and changes nothing.

```console
$ kubectl get nodes -l nvidia.com/gpu.product -o custom-columns='NODE:.metadata.name,KIND:.metadata.labels.ksa/gpu-kind,TYPE:.metadata.labels.node\.kubernetes\.io/instance-type,GPUS:.status.allocatable.nvidia\.com/gpu,GPU-PRODUCT:.metadata.labels.nvidia\.com/gpu\.product'
```

Piece by piece:

- **`kubectl get nodes`** asks Kubernetes for its machines. Kubernetes calls each machine a node.
- **`-l nvidia.com/gpu.product`** keeps only the machines that carry a GPU model label. A label is a
  name and value attached to a machine. Machines without a GPU are left out.
- **`-o custom-columns=...`** prints a table with five chosen columns instead of the default
  output. The backslashes are there because the label names contain dots, and a plain dot would
  mean "go one level deeper".

What each column shows:

- **NODE** is the machine's name.
- **KIND** is a label that [`setup.sh`](setup.sh) added for this demo. It marks each machine as
  `real` or `stand-in`.
- **TYPE** is the AWS instance size the machine runs on.
- **GPUS** is how many GPUs Kubernetes believes it can hand out on that machine.
- **GPU-PRODUCT** is the GPU model.

How to read the result:

- The five `real` machines hold eight real GPUs. One large machine (`g4dn.12xlarge`) has four
  NVIDIA T4 GPUs. Four smaller machines (`g5.xlarge`) have one NVIDIA A10G GPU each.
- The three `stand-in` machines are small CPU machines (`t3.medium`) with no GPU at all. The demo
  setup made each one report eight H100 GPUs. The scheduler trusts that number, so it treats them
  like large GPU machines. This lets the demo show 8-GPU decisions that the real machines are too
  small for. Only do-nothing containers are ever placed on them.

The demo runs this command so viewers can see the cluster. The advisor does not run this exact
command. It reads the same machine information through its own read-only `kubectl` calls.

## Step 2: the GPUs other teams are already using

![Step 2 of the demo video: a table of the other teams' jobs and the GPUs they hold](explained/step-02.png)

The command lists the jobs that other teams are running, and shows how many GPUs each one holds.
It only reads information and changes nothing.

```console
$ kubectl get pods -n other-teams -o custom-columns='POD:.metadata.name,NODE:.spec.nodeName,GPUS-HELD:.spec.containers[0].resources.requests.nvidia\.com/gpu'
```

Piece by piece:

- **`kubectl get pods`** asks Kubernetes for its pods. A pod is one running copy of a program,
  placed on one machine.
- **`-n other-teams`** looks only inside the `other-teams` namespace. A namespace is a named group
  that keeps one team's pods apart from another's. [`setup.sh`](setup.sh) created this one for the
  demo.
- **`-o custom-columns=...`** prints a table with three chosen columns, the same way as in step 1.

What each column shows:

- **POD** is the pod's name.
- **NODE** is the machine the pod is running on.
- **GPUS-HELD** is how many GPUs the pod asked for. Kubernetes reserves that many GPUs for it, so no
  other pod can use them while it runs.

The picture below puts steps 1 and 2 together. Each square is one GPU. Red squares are held by
another team, and green squares are free. Dashed squares are stand-in GPUs, which the machine
reports but does not have.

![Every GPU in the cluster, which team holds it, and which are free](explained/step-02-gpu-map.svg)

How to read the result:

- On the T4 machine (`gpu-node-1`), another team holds 3 of the 4 GPUs. Only 1 T4 GPU is free.
- Two of the four A10G machines (`gpu-node-2` and `gpu-node-3`) are fully used. The other two
  (`gpu-node-4` and `gpu-node-5`) each have their one A10G free.
- Each stand-in machine has 2 of its 8 GPUs held. That leaves 6 free on each, 18 in total, but no
  single machine has 8 free. The demo uses this later to show fragmentation: plenty of free GPUs
  in total, spread too thinly for a job that needs 8 on one machine.

These pods run a container that does nothing (`pause`). They exist only to hold GPUs, so the
cluster looks like a busy shared cluster. They have the same priority as the advisor's normal
workloads, so the advisor's jobs never push them off their machines.

## Step 3: what the advisor sees

![Step 3 of the demo video: the advisor's summary of the live cluster](explained/step-03.png)

This is the first command that runs the advisor itself. It reads the live cluster and prints a
short summary of what it found. It only reads information and changes nothing.

```console
$ python -m sched_advisor status
```

Behind this one command, the advisor makes four read-only `kubectl` calls:

- It reads every machine: its CPU, memory and GPUs, its labels, and its taints. A taint is a
  "keep out" mark on a machine. Only pods that say they accept the mark can run there.
- It reads every running pod and adds up what each one asked for. That tells it how much of each
  machine is already taken.
- It reads which extensions are installed, to see whether tools such as Kueue or Volcano are
  there. Kueue and Volcano are add-ons that queue batch jobs and start a group of pods together.
- It reads the Kubernetes version, and from that it can tell whether the cluster runs on Amazon
  EKS or Google GKE.

How to read the result, line by line:

- **Kubernetes 1.37 on EKS** is the version, and the cluster runs on Amazon EKS.
- **Installed add-ons: none** means no Kueue, Volcano or similar tools are installed yet. Scenario 5, near
  the end of the video, installs Kueue and shows the advice changing.
- **Network topology label: network.topology/block** is the name of the label that says which
  machines sit close together on the network. This output shows only the label's name. The block
  names come from [`setup.sh`](setup.sh): it labels stand-in machines 1 and 2 `block-a` and
  stand-in machine 3 `block-b`. The real GPU machines have no block label. The blocks show up
  again in step 21, where the advisor reports that the whole job fits in `block-a`.
- **Node pools** groups machines that have the same GPU model, the same zone and the same taints.
  A zone is one AWS data center area, such as `us-east-2a`. Each line gives the number of
  machines, GPUs per machine, free GPUs, fully free machines and free CPU.

The numbers match the picture in step 2:

- **H100 (stand-in)**: three pools, one machine each. Each has 6 of 8 GPUs free and no taint.
- **T4**: one machine with 1 of 4 GPUs free.
- **A10G**: the machines in `us-east-2a` and `us-east-2c` are fully used. The two in `us-east-2b`
  are both free, which gives 2 free A10G GPUs.
- The real GPU machines carry the `nvidia.com/gpu` taint. That keeps ordinary pods off them, so
  only pods that ask for a GPU land there.

### Why the network blocks matter

![The stand-in machines grouped into network blocks, before and after two of them are freed](explained/step-03-network-blocks.svg)

A training job that runs on several machines makes them swap results after every training step.
Machines in the same block are connected by a faster link, so the job runs best when all its
machines share one block. Kubernetes itself sees only how many GPUs each machine has. It does not
know which machines are close together.

So when an ask needs a fast link between machines (for example, it says "NVLink") and has more than
one worker, the advisor checks the blocks itself. It works out how many workers fit in each block,
and it warns when no single block can hold the whole job. It also warns when the default
scheduler would spread the workers over more than one block.

The picture shows this with the big job from scenario 3, which asks for 2 machines with 8 H100
GPUs each:

- **Step 18:** another team holds 2 GPUs on every stand-in machine, so no machine has 8 free and
  no block can hold the job. The advisor says the job cannot start.
- **Step 21:** the jobs on stand-in machines 1 and 2 have finished. Both are in `block-a`, so both
  workers fit inside one block, and the advisor says so.

In this demo the blocks are only labels on the stand-in machines, so there is no real fast link
between them. The labels let the demo show the advisor's decision.

This summary is also what the advisor uses for its decisions. When it reads a plain-English ask,
it gets this same summary, so its answer depends on the cluster as it is right now.

## Step 4: the first plain-English ask

![Step 4 of the demo video: the advisor's advice for a 3-worker training job](explained/step-04.png)

This is scenario 1. The ask is a training job with 3 workers, each needing 1 A10G GPU, and the
job only works if all 3 run at the same time. That last part is what "all-or-nothing" means.
The advisor reads the cluster, works out what would happen, and writes the files you would need.
It still changes nothing in the cluster.

```console
$ python -m sched_advisor suggest --brief --name gang-train --image nvidia/cuda:12.4.1-base-ubuntu22.04 --command "nvidia-smi -L" "train on 3 workers, 1 A10G GPU each, all-or-nothing, 1 cpu and 1 GiB per pod"
```

Piece by piece:

- **`suggest`** asks the advisor for a plan.
- **`--brief`** prints a short summary on screen. The full report is still written to a file.
- **`--name gang-train`** names the job, and the folder where its files are written.
- **`--image ...`** and **`--command "nvidia-smi -L"`** set what each worker runs. Here it is a
  small NVIDIA image whose command just lists the GPUs it can see. That is enough to prove that a
  worker really got a GPU, without running real training.
- **The text in quotes** is the ask in plain English. "1 cpu and 1 GiB per pod" keeps each worker
  small enough to fit on the small A10G machines.

How to read the result:

- **Recommended** is the advisor's choice: run a second scheduler called `gang-scheduler`. A
  scheduler is the part of Kubernetes that decides which machine each pod runs on. This second one
  can start a group of pods together, which is called gang scheduling.
- **Why** gives the reasons:
  - Pin the workers to A10G machines, so they never land on another GPU model.
  - Accept the "keep out" mark (the taint) on the GPU machines. Accepting it only allows a worker
    onto a GPU machine. The GPU request is what actually sends it there.
  - No queueing tool such as Kueue or Volcano is installed, so the lightest way to get gang
    scheduling is a small add-on scheduler from the Kubernetes project (the Coscheduling plugin).
  - It runs next to the normal scheduler and leaves it untouched. On EKS you cannot change the
    normal scheduler's settings, so this is the only way.
- **Findings** are the problems it found:
  - **BLOCKER: Not enough free GPUs right now.** The job needs 3 A10G GPUs and only 2 are free
    (see the picture in step 2).
  - **WARNING: The gang cannot start right now under any scoring strategy.** The advisor tried both
    ways the scheduler can rank machines (spread out, or pack tightly), and neither fits all 3
    workers. With gang scheduling, the job then simply waits and holds no GPUs.
  - **WARNING: Partial placement would deadlock the job.** The normal scheduler places pods one at
    a time. It would start 2 workers, which then hold 2 GPUs while they wait for a third that
    cannot fit. A deadlock is when work is stuck waiting for something that never comes.
  - **NOTE: Coscheduling does not wake up when GPUs free up.** The add-on scheduler retries a
    waiting gang only when a pod or its group changes, or every 5 minutes. The demo shows this
    later.
  - **NOTE: EKS: default scheduler config is not editable.** This is why the advice uses a second
    scheduler.
- **Simulation** is the advisor's own dry run of the normal scheduler: it would place 2 of the 3
  workers. 2 GPUs are free, on 2 completely free machines.
- **Manifests and the full report** says where the files were written. A manifest is a file that
  describes something for Kubernetes to create. This plan has four of them: a priority setting, the
  second scheduler, the group that ties the 3 workers together, and the job itself.

The next step runs the same job on the normal scheduler for real, to show that the warning is true.

## Step 5: the same job on the normal scheduler gets stuck

![Step 5 of the demo video: two workers running and one waiting](explained/step-05.png)

This step runs the job from step 4 the usual way, without the advisor's plan, to show that the
warning is true. This one does change the cluster: it creates a real job.

```console
$ kubectl apply -f demo/plain-job.yaml && sleep 15 && kubectl get pods -l job-name=plain-train -o custom-columns='POD:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName'
```

Piece by piece:

- **`kubectl apply -f demo/plain-job.yaml`** creates the job described in
  [`plain-job.yaml`](plain-job.yaml). It asks for 3 workers with 1 A10G GPU each, handled by the
  normal scheduler. Each worker runs a container that does nothing, so no real training runs.
- **`sleep 15`** waits 15 seconds to give the scheduler time to place the workers.
- **`kubectl get pods -l job-name=plain-train ...`** lists the job's workers with their state and
  the machine each one landed on.

How to read the result:

- Two workers are `Running`, on `gpu-node-4` and `gpu-node-5`. Those were the two free A10G GPUs.
- The third worker is `Pending` with no machine. There is no third free A10G GPU.
- The two running workers now hold 2 GPUs while they wait for a third worker that cannot start.
  This is the deadlock the advisor warned about in step 4.

## Step 6: delete the stuck job

![Step 6 of the demo video: the stuck job is deleted](explained/step-06.png)

```console
$ kubectl delete job plain-train --wait=true
```

This removes the job and its workers. `--wait=true` waits until they are really gone. The two GPUs
it held were wasted, because the job could never finish.

Before the next step, and off screen, the demo installs the PodGroup type from the Kubernetes
scheduler-plugins project (v0.34.7). A PodGroup is a Kubernetes object that says "these pods
belong together". The second scheduler needs it.

## Step 7: install what the advisor generated

![Step 7 of the demo video: the second scheduler and the PodGroup are created](explained/step-07.png)

This step applies three of the four files the advisor wrote in step 4. It changes the cluster.

```console
$ kubectl create namespace research && kubectl apply -f out/gang-train/00-priorityclass.yaml -f out/gang-train/10-scheduler.yaml -f out/gang-train/20-podgroup.yaml && kubectl rollout status -n kube-system deploy/gang-scheduler --timeout=180s
```

Piece by piece:

- **`kubectl create namespace research`** creates a namespace for the advisor's jobs. A namespace
  is a named group that keeps one team's pods apart from another's.
- **`00-priorityclass.yaml`** creates `research-normal`, the priority the advisor's jobs run at.
  It has the same value as the other teams' jobs, so neither can push the other off a machine.
- **`10-scheduler.yaml`** creates the second scheduler, `gang-scheduler`. Most of the lines in the
  output are its permissions: the "rolebinding" and "clusterrolebinding" lines give it the right
  to read pods, PodGroups and its settings. The "configmap" holds its settings, and the
  "deployment" runs it as 2 copies.
- **`20-podgroup.yaml`** creates the PodGroup `gang-train`. It says the job needs at least 3
  workers placed at once (`minMember: 3`), or none at all.
- **`kubectl rollout status ...`** waits until the second scheduler is up and running.

How to read the result: every object says `created`, and the last line says the second scheduler
rolled out. The demo README notes that three of these permissions were missing in an earlier
version of the advisor. This run on a real cluster is how that was found and fixed.

## Step 8: submit the job, and nothing gets stuck

![Step 8 of the demo video: all three workers waiting, none holding a GPU](explained/step-08.png)

```console
$ kubectl apply -f out/gang-train/30-workload.yaml && sleep 25 && kubectl get pods -n research -o custom-columns='POD:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName'
```

Piece by piece:

- **`30-workload.yaml`** is the fourth file from step 4. It creates the job itself, plus a service,
  which gives the workers a fixed address so they can find each other. The job's workers say two
  things: use `gang-scheduler`, and belong to the PodGroup `gang-train`.
- **`sleep 25`** waits 25 seconds, then the pods are listed.

How to read the result: all three workers are `Pending` and none is on a machine. That means none
of them holds a GPU. Only 2 A10G GPUs are free and the job needs 3, so the second scheduler starts
nothing. Compare this with step 5, where 2 workers started and blocked 2 GPUs.

## Step 9: a GPU is freed

![Step 9 of the demo video: another team's job is deleted](explained/step-09.png)

```console
$ kubectl delete pod -n other-teams other-team-b
```

This removes the other team's job on `gpu-node-2`. It stands in for that team's job finishing.
Now 3 A10G GPUs are free, which is enough for the whole job.

## Step 10: the second scheduler has not noticed yet

![Step 10 of the demo video: all three workers still waiting](explained/step-10.png)

```console
$ sleep 20 && kubectl get pods -n research -o custom-columns='POD:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName'
```

Twenty seconds later, all three workers are still `Pending`. The second scheduler does not retry a
waiting group just because a GPU became free. It retries when a pod or its PodGroup is added or
changed, or on a timer every 5 minutes. The advisor warned about this in step 4 ("Coscheduling
does not wake up when GPUs free up").

## Step 11: nudge the scheduler

![Step 11 of the demo video: the PodGroup is annotated](explained/step-11.png)

```console
$ kubectl annotate podgroup -n research gang-train retry=$(date +%s) --overwrite
```

An annotation is a free-form note attached to an object. This command writes a note called
`retry` on the PodGroup, set to the current time. The note means nothing by itself. Changing it
counts as a change to the PodGroup, so the second scheduler tries the group again right away.
This is the fix the advisor suggests in its full report.

## Step 12: all three workers start together

![Step 12 of the demo video: each worker reports its own A10G GPU](explained/step-12.png)

```console
$ kubectl wait --for=condition=complete job/gang-train -n research --timeout=300s && kubectl logs -n research -l job-name=gang-train --prefix
```

Piece by piece:

- **`kubectl wait --for=condition=complete ...`** waits up to 5 minutes for the job to finish.
- **`kubectl logs ... --prefix`** prints what each worker printed, with the worker's name in front.

How to read the result: the job finished. Each worker ran `nvidia-smi -L`, which lists the GPUs a
program can see, and each one saw one real NVIDIA A10G. The three workers started together, so
none of them sat holding a GPU while waiting for the others.

The picture below sums up scenario 1. It shows the four A10G machines at step 5, at step 8, and
after step 12. The T4 machine is left out because this job only uses A10G GPUs.

![The A10G machines with the normal scheduler, with the gang-scheduler, and after all three workers start](explained/scenario-1-gang.svg)

## Step 13: an ask for 4 GPUs on one machine

![Step 13 of the demo video: the advisor says no machine can run the pod](explained/step-13.png)

This is scenario 2. The ask is to serve a large model: 1 copy that needs 4 T4 GPUs on the same
machine. Only the T4 machine has 4 GPUs, and another team holds 3 of them.

```console
$ python -m sched_advisor suggest --brief --name llm-t4 --image nvidia/cuda:12.4.1-base-ubuntu22.04 --command "sleep infinity" "serve a large model, 1 replica with 4 T4 GPUs, 1 cpu and 1 GiB per pod"
```

The command has the same shape as step 4. This time the command inside the pod is
`sleep infinity`, which just keeps the pod running.

How to read the result:

- **Recommended** is the normal scheduler with spreading, using a Deployment, topology spread and a
  PDB. A Deployment keeps a set number of copies of a program running. Topology spread asks the
  scheduler to put copies in different zones where it can. A PDB (pod disruption budget) limits
  how many copies can be taken down at once during maintenance.
- **Why:** serving a model needs to stay up. Spreading copies out means one broken machine costs
  only one copy. This is the opposite of training, where the advisor packs GPUs tightly.
- **BLOCKER: No node can run even one pod.** The pod needs 4 T4 GPUs on one machine, and the T4
  machine has only 1 free.
- **Simulation:** the normal scheduler would place 0 of 1 pods. 1 T4 GPU is free and no T4 machine
  is completely free.

## Step 14: the T4 machine is freed

![Step 14 of the demo video: the other team's job on the T4 machine is deleted](explained/step-14.png)

```console
$ kubectl delete pod -n other-teams other-team-a
```

This removes the other team's job that held 3 of the 4 T4 GPUs. It stands in for that job
finishing. Now all 4 T4 GPUs are free.

## Step 15: the same ask now fits

![Step 15 of the demo video: the advisor's plan now fits](explained/step-15.png)

The command is exactly the same as step 13. Only the cluster changed. The blocker is gone, and
the simulation now places 1 of 1 pods, with 4 GPUs free on 1 completely free machine. This shows
that the advice depends on the cluster as it is right now.

## Step 16: run the plan for real

![Step 16 of the demo video: the generated Deployment rolls out](explained/step-16.png)

```console
$ kubectl apply -f out/llm-t4/00-priorityclass.yaml -f out/llm-t4/30-workload.yaml && kubectl rollout status -n research deploy/llm-t4 --timeout=300s
```

This applies the two files the advisor wrote: the priority setting and the Deployment. It
changes the cluster. The priority setting says `configured` because it already existed from
step 7. `kubectl rollout status` waits until the copy is running. The only edits to the advisor's
files are the image and command given in step 13.

## Step 17: look inside the running pod

![Step 17 of the demo video: the pod lists four T4 GPUs](explained/step-17.png)

```console
$ kubectl exec -n research deploy/llm-t4 -- nvidia-smi -L
```

`kubectl exec` runs a command inside a running pod. Here it runs `nvidia-smi -L`, which lists the
GPUs the pod can see. It lists four real Tesla T4 GPUs, which is everything the ask needed.

The picture below sums up scenario 2.

![The T4 machine before and after the other team's job finishes](explained/scenario-2-t4.svg)

## Step 18: a big job that does not fit

![Step 18 of the demo video: the advisor reports fragmentation and no network block with room](explained/step-18.png)

This is scenario 3. It uses only the stand-in machines, so it shows the scheduling decision and no
real GPU work. The ask is 2 machines with 8 H100 GPUs each, a fast link between them ("NVLink"),
and all-or-nothing.

```console
$ python -m sched_advisor suggest --brief --name gang-big "2 nodes x 8 H100 GPUs per node, NVLink, all-or-nothing fine-tune, 1 cpu and 1 GiB per pod"
```

How to read the result:

- **Recommended** is the second scheduler again, for the same reasons as step 4. This time the
  workers are pinned to H100 machines.
- **BLOCKER: No node can run even one pod.** Each worker needs 8 GPUs on one machine. Every
  stand-in machine has only 6 free.
- **WARNING: Enough GPUs in total, but they are fragmented.** 18 GPUs are free and the job needs
  16, but they are spread over three machines in pieces of 6. This is called fragmentation.
- **WARNING: The gang cannot start right now under any scoring strategy.** Neither way of ranking
  machines helps.
- **WARNING: No single network domain can host the whole job.** No network block has room for
  both workers. The picture in step 3 shows this.
- **Simulation:** the normal scheduler would place 0 of 2 pods. No block has room, 18 GPUs are
  free, and no machine is completely free.

## Step 19: the real scheduler agrees

![Step 19 of the demo video: a test pod stays Pending](explained/step-19.png)

This step checks the advisor against the real Kubernetes scheduler. It creates a test pod that
asks for 8 GPUs on one machine.

```console
$ kubectl apply -f demo/probe-pod.yaml && sleep 8 && kubectl get pod train-probe && kubectl get events --field-selector involvedObject.name=train-probe,reason=FailedScheduling -o custom-columns=MESSAGE:.message --no-headers
```

Piece by piece:

- **`kubectl apply -f demo/probe-pod.yaml`** creates the test pod described in
  [`probe-pod.yaml`](probe-pod.yaml). It runs a container that does nothing.
- **`sleep 8`** waits 8 seconds.
- **`kubectl get pod train-probe`** shows the pod's state.
- **`kubectl get events ...`** prints the reason the scheduler gave for not placing it. An event is
  a short message Kubernetes records when something happens to an object.

How to read the result:

- The pod is `Pending`.
- "0/8 nodes are available: 8 Insufficient nvidia.com/gpu" means none of the 8 machines has 8
  free GPUs. This is the same verdict the advisor gave in step 18.
- The "preemption" part says the scheduler also checked whether removing other pods would help.
  On 3 machines there were no pods it was allowed to remove, and on the other 5 it would not help.
  The 5 real machines have at most 4 GPUs each, so even an empty one could not hold this pod.

## Step 20: two stand-in machines are freed

![Step 20 of the demo video: the test pod and two other teams' jobs are deleted](explained/step-20.png)

```console
$ kubectl delete pod train-probe && kubectl delete pod -n other-teams standin-team-job-0 standin-team-job-1
```

This removes the test pod and the other teams' jobs on `standin-node-1` and `standin-node-2`.
Both of those machines are in `block-a`, and now each has all 8 GPUs free.

## Step 21: the same ask now fits inside one block

![Step 21 of the demo video: the whole job fits in block-a](explained/step-21.png)

The command is exactly the same as step 18. Only the cluster changed.

- All the blockers and warnings are gone. Only the two notes remain.
- **Simulation:** the normal scheduler would place 2 of 2 pods. The whole job fits in `block-a`.
  22 H100 GPUs are free (8 + 8 + 6), and 2 machines are completely free.

The picture in step 3 shows the before and after side by side.

## Step 22: check the files without creating anything

![Step 22 of the demo video: a server-side dry run of the generated files](explained/step-22.png)

```console
$ kubectl apply --dry-run=server -f out/gang-big/00-priorityclass.yaml -f out/gang-big/20-podgroup.yaml -f out/gang-big/30-workload.yaml
```

`--dry-run=server` sends the files to the real Kubernetes API server. The API server is the part of
Kubernetes that accepts and checks every change. It checks each file as if it were going to
create it, then creates nothing. Every line ends with "(server dry run)", so all the files are
valid, including the PodGroup. The job is not run, because the stand-in machines have no real
GPUs.

## Step 23: an ask for GPUs the cluster does not have

![Step 23 of the demo video: the advisor reports that no B200 machines exist](explained/step-23.png)

This is scenario 4. The ask is for 2 machines with 8 B200 GPUs each. The cluster has T4, A10G and
stand-in H100 GPUs, and no B200 at all.

```console
$ python -m sched_advisor suggest --brief --name train-b200 "train on 2 nodes with 8 B200 GPUs per node, all-or-nothing"
```

How to read the result:

- **BLOCKER: No B200 nodes found.** This is the main answer. Adding more workers or waiting will
  not help. The cluster needs B200 machines first.
- The "Why" list has no "Pin to ..." line this time, because there is no B200 label to pin to.
- **Simulation:** 0 of 2 pods placed. The free-GPU numbers cover every GPU machine, because none
  of them has B200 GPUs. 25 GPUs are free: 22 on the stand-in machines and 3 A10G GPUs. The T4
  machine is busy with the model from step 16.

The advisor still writes the files, and the blockers say clearly that they would never start.

Before the next step, and off screen, the demo installs Kueue v0.20.7. Kueue is an add-on that
queues batch jobs and lets a job start only when there is room for all of it.

## Step 24: Kueue is now installed

![Step 24 of the demo video: the Kueue controller is running](explained/step-24.png)

This is scenario 5. It shows that the advisor changes its advice when the cluster changes.

```console
$ kubectl get pods -n kueue-system && kubectl get crd clusterqueues.kueue.x-k8s.io
```

Piece by piece:

- **`kubectl get pods -n kueue-system`** lists the pods in Kueue's namespace. Kueue's controller,
  the program that does its work, is `Running`.
- **`kubectl get crd clusterqueues.kueue.x-k8s.io`** checks for one of Kueue's object types. A CRD
  (custom resource definition) adds a new type of object to Kubernetes. Kueue adds types such as
  ClusterQueue.

The advisor notices Kueue the same way. In step 3 it reads the list of CRDs and looks for Kueue's
name in it.

## Step 25: the advice changes to use Kueue

![Step 25 of the demo video: the advisor now recommends Kueue](explained/step-25.png)

The ask is the same 3-worker A10G job as step 4, plus "shared pool with other teams".

```console
$ python -m sched_advisor suggest --brief --name gang-kueue "train on 3 workers, 1 A10G GPU each, all-or-nothing, shared pool with other teams, 1 cpu and 1 GiB per pod"
```

How to read the result:

- **Recommended** is Kueue plus a GPU packing profile, in place of the second scheduler from
  step 4.
- **Why:**
  - Kueue keeps the job paused until there is quota for all 3 workers, then lets them all in
    together. Quota is the amount of GPUs, CPU and memory a team is allowed to use. This gives
    all-or-nothing behaviour, the same as the second scheduler did.
  - Each team gets its own queue inside a shared group, called a cohort. A team can borrow quota
    that another team is not using, and the owner can take it back when it needs it.
  - `gpu-binpack` is a scheduler setting that fills GPU machines that are already partly used
    before it touches empty ones. That keeps whole machines free for big jobs, and lets empty
    machines be shut down.

The picture below shows how Kueue and the schedulers fit together. Kueue is not a scheduler. It
decides when a job may start, and a scheduler then decides which machine each pod runs on. The
demo installs one extra scheduler, the gang-scheduler from step 7. The gpu-binpack scheduler in
this plan is written to a file but never installed.

![Kueue decides when a job starts, and a scheduler decides where each pod runs](explained/schedulers-and-kueue.svg)
- **Findings:** only the EKS note. There is room for this job.
- **Simulation:** the normal scheduler would place 3 of 3 pods. 3 A10G GPUs are free, on 3
  completely free machines.

## Step 26: check the Kueue files without creating anything

![Step 26 of the demo video: a server-side dry run of the Kueue files](explained/step-26.png)

```console
$ kubectl apply --dry-run=server -f out/gang-kueue/20-kueue.yaml -f out/gang-kueue/30-workload.yaml
```

This is a server-side dry run, like step 22. The real API server checks the files and creates
nothing. Kueue is really installed, so the API server knows Kueue's object types and can check
them too.

The files hold:

- **`resourceflavor a10g`** describes one kind of machine for Kueue, here the A10G machines.
- **`clusterqueue research-cq`** is the research team's quota.
- **`localqueue research-queue`** is the queue the team submits its jobs to.
- **`service gang-kueue`** gives the workers a fixed address so they can find each other.
- **`job gang-kueue`** is the job itself. It starts paused, with a label that names the queue, so
  Kueue decides when it may run.

All lines end with "(server dry run)", so every file is valid. The demo checks the Kueue plan but
does not run it.
