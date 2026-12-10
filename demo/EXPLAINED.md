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
