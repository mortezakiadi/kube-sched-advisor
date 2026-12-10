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
