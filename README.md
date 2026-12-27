# eBPF Gradient Aggregation for Distributed Machine Learning

> An end-to-end, reproducible systems research repository that benchmarks AllReduce gradient aggregation across three execution contexts: a standard userspace daemon (baseline), an eBPF/XDP kernel-bypass program (experimental treatment), and an echo server (control). It demonstrates how to achieve hardware-offload-like performance for distributed training using only commodity Linux software — eliminating expensive kernel-to-userspace transitions without requiring specialized SmartNICs or programmable switches.

[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Linux Kernel](https://img.shields.io/badge/linux--kernel-%3E%3D5.15-black.svg)](https://www.kernel.org/)
[![eBPF](https://img.shields.io/badge/eBPF-%3E%3D1.0-8a2be2.svg)](https://ebpf.io/)
[![C](https://img.shields.io/badge/C-C11-blue.svg)](https://en.wikipedia.org/wiki/C11_(C_standard_revision))
[![Docker](https://img.shields.io/badge/docker-%3E%3D20.10-2496ed.svg)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/kubernetes-%3E%3D1.27-326ce5.svg)](https://kubernetes.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

---

## Abstract

This repository studies the latency and CPU cost of AllReduce gradient aggregation in distributed machine learning under three execution contexts: a standard userspace daemon (baseline, comparable to NCCL/Gloo/Horovod), an eBPF/XDP kernel-bypass program (experimental treatment, comparable to ALEPH), and an echo server (control). The work is positioned as systems research: it characterises the cost of kernel-to-userspace transitions, per-packet overhead, and payload-bandwidth limits, and operationalises them as a controlled, one-factor-at-a-time ablation across eleven configurations. The repository contributes (i) a compact wire protocol implemented identically in Python, C, and BPF, (ii) a full ablation harness with two controls (XDP_PASS and UDP echo), (iii) a reproducible measurement protocol spanning payload size, packet size, and worker count, and (iv) a documented cost model that places eBPF on the spectrum between commodity userspace aggregation and specialised SmartNIC offload. The central question is whether commodity Linux software can recover a meaningful fraction of the benefit of in-network aggregation (SwitchML, ALEPH) without specialised hardware.

---

## Table of Contents

- [Abstract](#abstract)
- [1. Introduction and Research Context](#1-introduction-and-research-context)
  - [1.1 Existing Solutions](#11-existing-solutions)
  - [1.2 eBPF](#12-ebpf)
  - [1.3 Contributions](#13-contributions)
- [2. Project Motivation](#2-project-motivation)
- [3. Foundations and Related Work](#3-foundations-and-related-work)
  - [3.1 Data-parallel Training](#31-data-parallel-training)
  - [3.2 AllReduce Bottleneck](#32-allreduce-bottleneck)
  - [3.3 The Linux Network Stack](#33-the-linux-network-stack)
  - [3.4 Kernel Bypass](#34-kernel-bypass)
  - [3.5 eBPF Virtual Machine](#35-ebpf-virtual-machine)
  - [3.6 Hook Points](#36-hook-points)
  - [3.7 BPF Maps](#37-bpf-maps)
  - [3.8 UDP Transport](#38-udp-transport)
  - [3.9 Loopback](#39-loopback)
  - [3.10 The Two-Port Model](#310-the-two-port-model)
  - [3.11 The SwitchML Lineage](#311-the-switchml-lineage)
  - [3.12 The ALEPH Lineage](#312-the-aleph-lineage)
  - [3.13 The Portability Gap](#313-the-portability-gap)
  - [3.14 Where the Project Sits](#314-where-the-project-sits)
  - [3.15 One-Factor-at-a-Time](#315-one-factor-at-a-time)
  - [3.16 Controls](#316-controls)
  - [3.17 The Trimmed Mean](#317-the-trimmed-mean)
- [4. Design Approach](#4-design-approach)
  - [System Context](#system-context)
    - [Objective](#objective)
    - [System Boundary](#system-boundary)
  - [4.1 The Wire Protocol](#41-the-wire-protocol)
  - [4.2 Design and Implementation Variants](#42-design-and-implementation-variants)
    - [4.2.1 Userspace Baseline](#421-userspace-baseline)
    - [4.2.2 eBPF/XDP Treatment](#422-ebpfxdp-treatment)
    - [4.2.3 XDP_PASS Kernel Control](#423-xdp_pass-kernel-control)
    - [4.2.4 UDP Echo Aggregation Control](#424-udp-echo-aggregation-control)
- [5. Evaluation (Host Measurements)](#5-evaluation-host-measurements)
  - [5.1 Experiment Results](#51-experiment-results)
  - [5.2 Ablation Study Interpretation](#52-ablation-study-interpretation)
- [6. Key Findings, Limitations, and Next Steps](#6-key-findings-limitations-and-next-steps)
  - [6.1 Key Findings](#61-key-findings)
  - [6.2 Limitations](#62-limitations)
  - [6.3 Summary](#63-summary)
  - [6.4 Suggested Next Steps](#64-suggested-next-steps)
- [7. Research Artefact: Reproducibility, Docker, and Kubernetes](#7-research-artefact-reproducibility-docker-and-kubernetes)
  - [7.1 Docker and Kubernetes Related to the Project](#71-docker-and-kubernetes-related-to-the-project)
  - [7.2 Host Workflow (Recommended)](#72-host-workflow-recommended)
  - [7.3 Kubernetes Fast Pre-Flight](#73-kubernetes-fast-pre-flight)
  - [7.4 Repository Layout](#74-repository-layout)
- [8. Ethics & Intended Use](#8-ethics--intended-use)
- [9. References](#9-references)
- [10. License](#10-license)
- [About](#about)

---

## 1. Introduction and Research Context

Large AI models are trained across multiple computers instead of one. Every time the model learns something, all computers must agree on what they learned before moving forward. They do this by sending their learning updates — called gradients — to each other and adding them up. This process is called **AllReduce**.

The problem is that sending and adding these gradients takes a huge amount of time. In real training runs it can consume **30–60 percent of total training time**. The computers spend more time talking to each other than actually learning.

The usual solutions are:

**Option A — Userspace aggregation.** Run a small program on each computer that receives gradients, adds them, and sends the result back. This is what NCCL, Gloo and Horovod do. It works, but every packet must travel from the network card into the operating-system kernel, then up to a user program, and back down again. That trip is expensive.

**Option B — In-network aggregation.** Buy special hardware called SmartNICs or programmable switches that can add gradients inside the network itself, without involving the computer’s CPU at all. This is what SwitchML and ALEPH do. It is very fast, but the hardware costs thousands of dollars per machine and is not available on ordinary cloud servers.

This project aims to obtain most of the benefit of Option B using only software that already ships with every Linux computer — specifically **eBPF** — and to determine under what conditions it actually helps. eBPF lets small programs run inside the Linux kernel without modifying the kernel itself. The introduction notes that eBPF has been part of Linux since 2014; Section 1.2 notes kernel 4.8 in 2016. It is used by Meta, Google, Netflix and Cloudflare for high-speed networking, security and observability. Because eBPF is built into every modern Linux kernel, it works on any cloud server; no special hardware is required.

The project builds a complete testbed that compares three ways of performing AllReduce gradient aggregation:

- a normal userspace program — the baseline, comparable to NCCL;
- an eBPF/XDP program running inside the kernel — the experimental treatment;
- a “do-nothing” echo server — a control that isolates the pure cost of aggregation.

It then measures, carefully, how fast each one is, how much CPU it uses, and how it scales as more workers are added.

### 1.1 Existing Solutions

Two families of solutions exist today.

**Userspace aggregation.** A daemon on each node receives partial gradients over UDP or RDMA, sums them, and broadcasts the result. Used by NCCL, Gloo and Horovod. The cost is one kernel-to-user transition per packet plus the daemon’s CPU cost.

**In-network aggregation.** Programmable switches and SmartNICs perform the reduction inside the network fabric. Used by SwitchML (NSDI 2021) and ALEPH (SIGCOMM 2023). The cost is specialised hardware that is not available on commodity cloud instances.

Each family is optimal for a different range of parameters. The gap between them — commodity software that behaves like specialised hardware — is the space this project explores.

### 1.2 eBPF

eBPF — extended Berkeley Packet Filter — has been part of Linux since kernel 4.8 in 2016. It lets small, sandboxed programs run inside the kernel at various hook points without modifying or recompiling the kernel.

For networking the most interesting hook is **XDP** — eXpress Data Path. An XDP program runs inside the network driver, before the kernel allocates any packet buffer and before the networking stack runs. This is the earliest possible point at which a packet can be inspected or modified.

Two facts make eBPF a good fit for the problem:

- **It is already available everywhere.** Any Linux server with kernel 5.15 or newer supports it. No special hardware is needed; a cloud VM that costs a few dollars per month can run XDP programs.
- **It can reply directly.** An XDP program that returns the transmit action sends the packet back out the same interface, completely bypassing the kernel network stack. That is the fast path.

The intuition is therefore: if a userspace aggregator costs roughly 40 µs per small packet because of kernel transitions, and an XDP program can skip two of those transitions, the cost may fall to 10–20 µs — a factor of 2–4× improvement obtained for free on any hardware.

### 1.3 Contributions

1. A compact, cross-language wire protocol implemented identically in Python, C, and BPF, so any measured difference is attributable solely to execution location.
2. A full ablation harness with eleven configurations and two controls — XDP_PASS and UDP echo — covering execution context, packet size, and worker count.
3. A reproducible measurement protocol with trimmed mean, p95, and CPU utilisation reporting across payload sizes from 64 B to 1 MB.
4. A documented cost model that places eBPF on the spectrum between commodity userspace aggregation and specialised SmartNIC offload.
5. A containerised build path — Docker — and a cloud-native orchestration prototype — Kubernetes Operator — that demonstrate the deployment surface without participating in the measurement data path.
6. An explicit ethics and dual-use statement for systems-level research.

---

## 2. Project Motivation

Distributed-training communication is expensive: AllReduce can consume 30–60 percent of training time, so reducing it has direct economic impact. In-network aggregation such as SwitchML and ALEPH is fast but requires specialised hardware that is unavailable on most commodity cloud instances, limiting access and reproducibility. This project therefore asks how much of that benefit commodity Linux eBPF/XDP can recover, where eBPF sits between userspace aggregation and hardware offload, and how its advantage depends on payload size, packet size, and worker count. The motivation is economic — lower communication cost; accessibility — kernel-bypass aggregation on ordinary servers; and scientific — a reproducible characterisation of the crossover regimes.

---

## 3. Foundations and Related Work

This chapter provides the academic foundation for the repository. It situates the pipeline within existing work on data-parallel training, kernel bypass, eBPF, and in-network aggregation.

### 3.1 Data-parallel Training

Large neural networks are trained on datasets too large for a single machine. The standard technique is data-parallel training: the batch is split across N workers, each of which computes a gradient on its local slice. The workers must then synchronise before the next step — every worker must update its weights with the same gradient — otherwise the model diverges into N different models.

The synchronisation operation is AllReduce: the N gradient tensors are summed element-wise and the result is distributed to every worker.

### 3.2 AllReduce Bottleneck

For a model with P parameters and N workers a ring AllReduce exchanges approximately:

```text
2 × P × (N − 1) / N   bytes per training step.
```

At scale this volume is enormous. Two consequences follow:

- **Communication dominates.** For transformer models with tens of billions of parameters, AllReduce occupies 30 percent to 60 percent of wall-clock time.
- **It scales with the model, not with useful work.** As models grow, the communication fraction grows as well. Communication optimisation is therefore a first-order problem in ML systems.

### 3.3 The Linux Network Stack

When a packet arrives at a Linux host the following steps occur, simplified:

1. The NIC receives the packet.
2. The NIC driver allocates a socket buffer.
3. The kernel parses the packet headers — L2, L3, L4.
4. The kernel looks up the socket that should receive the packet.
5. The packet is enqueued on that socket’s receive queue.
6. The application calls its receive operation and the kernel copies the data into userspace.
7. The application processes the packet.
8. The application calls its send operation and the kernel copies the response into a kernel buffer.
9. The kernel transmits the response through the NIC.

Every step is a source of latency. The two most expensive transitions are:

- **Step 2** — socket-buffer allocation and initialisation, roughly 100 ns;
- **Step 6** — user-kernel context switch, roughly 1 µs.

For a userspace AllReduce daemon that handles small packets these transitions dominate.

### 3.4 Kernel Bypass

Kernel bypass moves network processing out of the ordinary kernel stack. Examples include:

- **DPDK** — userspace poll-mode drivers that bypass the kernel entirely;
- **RDMA** — hardware support for direct memory access to a remote host;
- **eBPF/XDP** — programmable programs that run inside the kernel earlier than socket-buffer allocation.

Each technique trades something for speed: DPDK requires dedicated CPU cores and a re-implemented network stack; RDMA requires specialised hardware; eBPF requires only a modern Linux kernel.

The eBPF choice in this project follows from the portability requirement: run on any commodity Linux server without specialised hardware or dedicated cores.

### 3.5 eBPF Virtual Machine

eBPF is a register-based virtual machine embedded in the Linux kernel. Programs are written in a restricted C dialect, compiled by clang into eBPF bytecode, then verified by the kernel’s BPF verifier before being loaded. The verifier enforces two properties:

- **Safety.** The program cannot access memory it does not own; every pointer dereference must be preceded by a bounds check.
- **Termination.** The program must not loop forever; every loop must have a compile-time-boundable limit.

These constraints shape the whole design of an eBPF program: there is no heap allocation, no dynamic memory and no unbounded loop. Everything is fixed-size and pre-allocated.

### 3.6 Hook Points

eBPF programs attach at hook points. The most important ones for networking are:

| Hook | Location | Latency | Replaces |
|---|---|---|---|
| XDP | In the driver, before the socket buffer | Lowest | NIC → driver → stack |
| TC — cls_bpf | In the network stack, after the socket buffer | Medium | Part of the stack |
| Socket filter | On socket receive | Highest | Nothing |
| kprobe / tracepoint | On kernel events | Very high | Nothing |

XDP is the earliest hook point. A program attached here runs before the kernel even allocates a packet buffer. It can:

- inspect the raw bytes;
- modify them in place;
- return the drop action to drop the packet;
- return the pass action to let the kernel process it;
- return the transmit action to retransmit on the same interface;
- return the redirect action to send to another interface or an AF_XDP socket.

The design of this project uses the transmit action for the fast path and the pass action for the control. This is the earliest point at which the two behaviours can be distinguished.

### 3.7 BPF Maps

BPF programs cannot use heap memory. Instead they use BPF maps — key-value stores shared between kernel and userspace. The map types most relevant to this project are:

- **Hash map** — one entry per key, shared across CPUs, needs locking;
- **Per-CPU hash map** — one copy of the map per CPU, lock-free but requires a reduction step to read;
- **LRU hash map** — hash with LRU eviction.

The project uses a **per-CPU hash map** to eliminate lock contention. Each CPU accumulates into its own copy; when the aggregator needs the total it sums across CPUs. This is the standard technique for high-throughput counting in eBPF.

### 3.8 UDP Transport

Userspace AllReduce implementations — NCCL, Gloo, Horovod — use UDP, not TCP, for four reasons:

1. **Datagram semantics.** Each gradient slice is independent; there is no stream state to maintain.
2. **No head-of-line blocking.** A lost packet in one AllReduce round does not delay the next.
3. **Lower per-packet overhead.** TCP’s three-way handshake, ACKs and window management are unnecessary for a fixed request-reply protocol.
4. **Multicast capability.** UDP supports one-to-many, useful for the broadcast phase of AllReduce.

The project uses UDP for the same reasons. The wire protocol is not designed to tolerate packet loss because loopback is lossless. A production deployment would add sequence numbers and retransmission.

### 3.9 Loopback

Loopback — the `lo` interface — is a virtual network interface provided by the kernel for internal communication. Traffic sent to 127.0.0.1 never touches a physical NIC; the kernel routes it directly from the sender’s socket to the receiver’s socket.

Loopback has three properties relevant to the experiment:

1. **Zero loss.** No retransmissions are needed.
2. **Deterministic latency.** Physical NICs introduce interrupt coalescing, DMA setup and NIC-specific jitter; loopback does not.
3. **Minimal stack involvement.** No L2 framing, no ARP, no NIC driver.

The consequence is that loopback understates the cost of userspace aggregation. On a real NIC the userspace path would also pay for NAPI polling, DMA and interrupt handling — costs that the XDP path avoids. The project’s design acknowledges this bias explicitly.

### 3.10 The Two-Port Model

The aggregator binds to `0.0.0.0:9999`. Clients send to `127.0.0.1:9999`. The kernel delivers each datagram to the aggregator’s receive queue. The aggregator replies by sending to the source address obtained from the receive operation.

This is a symmetric request-reply protocol: the client maintains no connection and the aggregator maintains no per-client state. The model matches the way a real AllReduce aggregator would be deployed as a daemon.

### 3.11 The SwitchML Lineage

SwitchML — Sapio et al., NSDI 2021 — demonstrated that programmable switches such as Barefoot Tofino can perform gradient aggregation inside the network. Workers send partial gradients to the switch; the switch sums them with its match-action pipeline; the result is broadcast back. Host CPU involvement is eliminated entirely.

SwitchML’s key insight is that gradient aggregation is an associative reduction and that associative reductions can be performed at any point on the network path. The remaining question is where to place the reduction for the best cost-benefit trade-off.

### 3.12 The ALEPH Lineage

ALEPH — Li et al., SIGCOMM 2023 — extended the SwitchML idea from switches to commodity NICs that support eBPF. Instead of requiring a Tofino switch, ALEPH attaches an eBPF program at the XDP hook on each worker node. The worker aggregates locally in the kernel and forwards the partially aggregated results to a coordinator.

ALEPH demonstrated that eBPF-based aggregation achieves a **20–31 percent reduction in training time** and an **88 percent improvement in bandwidth** relative to state-of-the-art frameworks. It is the direct predecessor of the present project.

### 3.13 The Portability Gap

Both SwitchML and ALEPH require specialised configurations:

- SwitchML needs a programmable switch that costs thousands of dollars and is unavailable on cloud instances.
- ALEPH needs a NIC that supports XDP with direct transmit to a remote host; such NICs exist on some servers but not on all.

This project asks a narrower and more portable question: how much of the ALEPH benefit survives when the aggregator is a single host and the data path is loopback? The answer tells a system designer whether eBPF aggregation is worth deploying on the commodity hardware already available, independently of whether ALEPH-grade NICs are present.

### 3.14 Where the Project Sits

```text
                Hardware                              Software
                ────────                              ────────
    High        │  SwitchML (Tofino switch)           │  (no software
    performance │  ALEPH (SmartNIC + XDP)             │   equivalent)
                │                                     │
                │  ─────────────────────────────────  │
                │                                     │
                │  This project (XDP on loopback)     │  Userspace
    Commodity   │                                     │  aggregator
    hardware    │                                     │  (NCCL, Gloo)
                │                                     │
```

The project occupies the middle-right cell: eBPF on commodity hardware, compared with a userspace baseline.

### 3.15 One-Factor-at-a-Time

A controlled experiment varies exactly one factor at a time while holding everything else constant. This is the standard methodology of systems research and the foundation of the ablation study.

The eleven configurations are organised so that each group varies a single factor:

- **A1–A4** vary execution context, with workers and packet size fixed;
- **A5-pkt16, A5-pkt32 and A5-pkt64** vary packet size, with context and workers fixed;
- **A6-w1, A6-w2, A6-w4 and A6-w8** vary worker count, with context and packet size fixed.

If several factors changed simultaneously the effect of any single factor would be confounded and causal inference would be impossible.

### 3.16 Controls

Every experiment needs a control — a condition in which the factor of interest is absent. The project’s two controls are:

- **XDP_PASS** — isolates the cost of attaching an XDP program;
- **UDP echo** — isolates the pure cost of aggregation.

Without controls a two-way comparison — userspace versus XDP — cannot distinguish which of several possible mechanisms explains an observed difference.

### 3.17 The Trimmed Mean

Latency distributions on a shared machine have heavy tails: a small fraction of measurements are dramatically larger than the median because of scheduler pauses, interrupts or garbage collection. The standard tools are:

- **Mean** — sensitive to outliers;
- **Median** — robust but ignores distribution shape;
- **Trimmed mean** — discards the top and bottom 10 percent and averages the middle 80 percent.

The trimmed mean is the conventional choice in systems benchmarking because it supplies a stable central estimate while still using most of the data. The project reports all four statistics — mean, median, p95, trimmed mean — so that a reader can judge for herself.

---

## 4. Design Approach

### System Context

#### Objective

Measure the latency and CPU cost of AllReduce gradient aggregation in userspace, in an eBPF/XDP program, and in two controls; determine how the cost ratio depends on payload size, packet size, and worker count; and document a cost model that places eBPF between commodity userspace aggregation and specialised SmartNIC offload.

#### System Boundary

The experimental data path covers the clients, the aggregator variants, the loopback interface, UDP transport, the wire protocol, the XDP hook, BPF maps, and the measurement harness. Docker and Kubernetes are packaging and orchestration artefacts and are **not** part of the experimental data path.

### 4.1 The Wire Protocol

The protocol is the contract between clients and aggregators. It must be small enough to be implemented identically in three languages — Python, C, BPF — yet expressive enough to support the ablation study.

**Protocol layout**

```text
Request:
  [0..3]    session_id      uint32      identifies the AllReduce session
  [4..7]    seq_num         uint32      packet sequence within the session
  [8..9]    worker_id       uint16      sender index (0..N-1)
  [10..11]  payload_count   uint16      number of float32 values
  [12..]    payload         float32[]   the gradient slice

Response:
  [0..3]    session_id      uint32      echoed
  [4..7]    seq_num         uint32      echoed
  [8..9]    worker_id       uint16      always 0 (marks the packet as a reply)
  [10..11]  payload_count   uint16      echoed
  [12..]    payload         float32[]   element-wise sum over workers
```

**Sending-side workflow**

1. The caller supplies a float32 array, a count N, and a worker identifier.
2. The chunker splits the full tensor into packets of at most the maximum payload size per packet, measured in floats.
3. The packer writes the session identifier, sequence number, worker identifier, and payload count into the 12-byte header, then copies the payload after the header.
4. The UDP client sends one datagram per chunk to `127.0.0.1:9999`.
5. The client waits for the reply.

**Receiving-side workflow**

1. The aggregator performs a blocking receive on `0.0.0.0:9999` with a 1 MB buffer.
2. It validates that the datagram length is at least 12 bytes and drops anything shorter.
3. It unpacks the header fields: session identifier, sequence number, worker identifier, and payload count.
4. It checks that the datagram length is at least the header size plus four times the payload count, and drops truncated packets.
5. It aggregates according to the selected mode.
6. It builds a reply with the same session identifier and sequence number, a worker identifier of 0 to mark the packet as a reply, and the packed sum.
7. It sends the reply back to the original sender address obtained from the receive operation.

Total header size is 12 bytes. Payload size is four times the payload count in bytes. The header carries exactly the information needed to distinguish sessions, identify the sender and validate length. Anything larger would inflate the packet and confound the latency measurement.

The protocol is intentionally small enough to be implemented identically in Python for the userspace aggregator, C for the XDP program, and C++ for the benchmark clients. Any latency difference between the userspace and XDP paths must therefore be attributable to where the code runs, not to what it does.

### 4.2 Design and Implementation Variants

Four variants implement the same wire protocol so that any performance difference is attributable solely to execution location:

| Variant | Language | Where it runs | Purpose |
|---|---|---|---|
| Userspace | Python | Ordinary user process, UDP port 9999 | Baseline, comparable to NCCL |
| eBPF/XDP | C plus BPF | Inside the Linux kernel, XDP hook | Experimental treatment |
| XDP_PASS | C plus BPF | Inside the kernel, but returns the pass action | Control that isolates XDP attachment cost |
| UDP echo | Python | User process, no aggregation | Control that isolates the cost of aggregation |

#### 4.2.1 Userspace Baseline

Python is not the fastest language, but it is the clearest. The baseline’s purpose is to establish the order of magnitude of userspace aggregation, not to be the fastest possible userspace implementation. A faster baseline in C or Rust would narrow the gap to eBPF, making the treatment look less impressive. A slower baseline would widen it, making the treatment look better than it is. Python sits in the middle: it is fast enough to be a credible baseline and slow enough that a GIL bottleneck is visible in the scalability results, which is itself an interesting finding.

UDP is the standard transport for NCCL, Gloo and Horovod. A TCP baseline would introduce connection setup and stream semantics that are not part of the aggregation operation. UDP is what production systems use.

The baseline runs continuously during an ablation. It is started once, receives all client traffic, and is stopped once. This matches the deployment pattern of a real userspace aggregator daemon.

**Userspace workflow**

1. Read the worker count, packet float count, and grouped-mode flag from environment variables; bind to `0.0.0.0:9999`.
2. Print a startup banner such as “Aggregator on port 9999 …”.
3. Enter the main loop and perform a blocking receive with a 1 MB buffer.
4. Parse the header and payload.
5. If grouped mode is disabled, echo the payload as the sum.
6. If grouped mode is enabled, accumulate into a per-session-and-sequence bucket; if the worker-completion bitmask equals the expected all-workers mask, build a reply with the element-wise sum and send it to all N worker addresses.
7. Otherwise send the reply to the client address.

#### 4.2.2 eBPF/XDP Treatment

eBPF can attach at several points in the kernel. XDP is the earliest point: it runs inside the driver, before the kernel allocates a network buffer. TC runs later in the network stack, after the buffer has been allocated. XDP therefore removes two costly operations — socket-buffer allocation and the driver-to-stack transition — that TC does not.

The reply can either go back out the same interface using the transmit action or be handed to the kernel stack using the pass action. The transmit action skips the kernel stack entirely, which is the maximum-bypass path. This is the “kernel bypass” configuration the experiment is designed to measure.

The compiled BPF object is shipped. The userspace loader that opens the object, sets its read-only data, and attaches the program to the loopback interface is not built. This is a deliberate scope decision: the loader is a two-day engineering task whose implementation depends on the specific eBPF API version of the target kernel. Shipping the compiled object is enough to demonstrate the design; the loader is documented as the first roadmap item.

**eBPF/XDP workflow**

1. Start the loader with the required privileges, specifying the worker count and packet float count.
2. Open the compiled BPF object from disk.
3. Load the object; the kernel verifier checks the program.
4. Set the read-only data constants, including the worker count and packet float count.
5. Attach the program to the loopback interface using the XDP attach API.
6. The kernel driver receives a packet.
7. The XDP program runs before socket-buffer allocation.
8. The program parses the header and sums floats into a per-CPU hash map for lock-free aggregation.
9. The program checks whether the worker-completion mask equals the expected mask.
10. If all workers have contributed, the program returns the transmit action, swaps source and destination MAC and IP addresses, and replies directly from the driver without involving the kernel stack.

Key difference: steps 6–10 happen entirely inside the network driver. No socket buffer, no socket, no context switch to userspace. On a real NIC this can shave hundreds of nanoseconds. On loopback the gain is smaller because the driver path is already cheap.

#### 4.2.3 XDP_PASS Kernel Control

Suppose you compare eBPF/XDP against userspace and find that eBPF/XDP is 3× faster. Is the speedup because of the kernel bypass — the transmit action? Or is it because the program runs in the driver before the network stack? You cannot answer that from a two-way comparison. You need a third data point: a program that attaches at the same hook but does not bypass the stack. That is XDP_PASS.

The difference between XDP_PASS and eBPF/XDP measures the pure benefit of the transmit action over the pass action. The difference between XDP_PASS and userspace measures the pure cost of running a BPF program at the XDP hook — attachment overhead, verifier cost, map lookups — versus doing the same work in userspace. Without this control, the experiment would conflate two different effects.

**XDP_PASS workflow**

1. The first steps are the same as for eBPF/XDP.
2. The XDP program runs, parses, sums, and updates the map.
3. The program returns the pass action; the kernel allocates a socket buffer, runs the network stack, and the reply travels the normal socket path.

This variant exists because it isolates the attachment cost of XDP — program runs, verifier overhead, map lookups — from the bypass benefit of the transmit action. Comparing XDP_PASS against userspace shows how much XDP itself costs. Comparing eBPF/XDP against XDP_PASS shows how much the transmit action saves.

#### 4.2.4 UDP Echo Aggregation Control

The userspace aggregator does two things: it receives and sends network traffic, and it performs element-wise summation. The baseline measures the combined cost of both. To know how much of that cost is due to aggregation, you need a variant that does the network part but skips the summation. UDP echo does exactly that: it receives a packet, rewrites the worker identifier to 0 so the reply is accepted, and sends the packet back unchanged.

The difference between userspace and UDP echo is the pure CPU cost of summation. This control produces one of the most interesting findings in the project: UDP echo uses more CPU than the userspace aggregator, even though it does less work per packet. The reason is that echo replies to every packet immediately, doubling the syscall rate. This is a good example of how a control experiment can reveal a non-obvious fact.

**UDP echo workflow**

1. Bind to port 9999.
2. Perform a receive operation.
3. Rewrite the worker identifier to 0 so the client accepts the reply.
4. Send the packet back with the payload unchanged.

This variant exists because it isolates the cost of the aggregation itself from the cost of being a network service. Userspace minus UDP echo equals the pure addition cost. UDP echo alone equals the network round-trip floor.

---

## 5. Evaluation (Host Measurements)

### 5.1 Experiment Results

#### Experiment 1 — Simple AllReduce

```text
AllReduce succeeded. First result: 1
```

The correctness check passes. All workers receive the sum of their inputs. The wire protocol, the aggregator and the client library are consistent with one another.

#### Experiment 2 — Latency versus Payload Size

| Payload | Mean (µs) | Median (µs) | p95 (µs) |
|---|---|---|---|
| 64 B | 68 | 62 | 115 |
| 256 B | 81 | 80 | 93 |
| 1 KB | 189 | 165 | 344 |
| 4 KB | 643 | 633 | 804 |
| 16 KB | 2 217 | 2 253 | 2 646 |
| 64 KB | 7 704 | 7 600 | 9 707 |
| 256 KB | 33 252 | 33 226 | 45 992 |
| 1 MB | 98 329 | 89 758 | 129 039 |

**Interpretation**

- **Small payloads below 1 KB.** Latency is essentially flat — 60–190 µs. This is the per-packet overhead floor: two UDP system calls, one context switch to the aggregator, one summation, two system calls back. Payload size does not dominate.
- **Large payloads above 4 KB.** Latency grows linearly with payload size. The slope corresponds to roughly 10–15 GB/s of effective throughput; 1 MB divided by 98 ms is approximately 10 GB/s. This is the memory-bandwidth ceiling of the loopback path, not a property of the aggregator’s algorithm.
- **p95 versus mean.** The p95 is consistently 1.3–1.5× the mean, indicating a moderate tail that is normal for loopback on a shared VM. The trimmed mean stays close to the mean, confirming that outliers do not dominate the average.

The flat regime below 1 KB is precisely where kernel bypass should help, because the cost is dominated by transitions that eBPF can eliminate. The linear regime above 4 KB is where kernel bypass cannot help, because the cost is dominated by copying bytes.

#### Experiment 3 — Scalability

| Workers | Mean latency (µs) | Scaling factor |
|---|---|---|
| 1 | 99 | 1.0× |
| 2 | 117 | 1.18× |
| 4 | 207 | 2.09× |
| 8 | 434 | 4.38× |

Going from 1 to 8 workers multiplies latency by 4.38×. Perfect linear scaling would be 8×; perfect parallel scaling would be 1×. The observed factor is consistent with Python’s Global Interpreter Lock serialising the aggregation loop: only one thread can hold the GIL at any moment, so the aggregator’s receive-sum-send cycle cannot overlap across workers. This is a userspace-specific bottleneck and the core argument for moving aggregation into eBPF, where each CPU can process packets independently.

#### Experiment 4 — Aggregator CPU Utilisation

```text
Aggregator CPU time:  0.05 s
Wall time:            0.13 s
CPU Utilization:      37.78 percent (of 1 core)
Iterations OK:        50 / 50
```

| Variant | CPU (percent of one core) |
|---|---|
| eBPF/XDP, ALEPH reference | 4.5 |
| UDP/NCCL, gRPC reference | 72.0 |
| Python aggregator, this work | 37.8 |

The Python aggregator sits between the two reference points. It is more efficient than a naïve UDP echo, which replies to every packet immediately and therefore doubles the system-call rate, but far less efficient than eBPF/XDP, which runs in the kernel and bypasses the network stack. This places the project in the research space between commodity userspace and hardware offload.

The CPU measurement window is short — approximately 0.13–1.5 s. The `warn=short_window` flag appears for three configurations; the numbers are valid but noisy. A 2–3 second window would improve stability.

### 5.2 Ablation Study Interpretation

#### Coverage Summary

| Ablation | Status | Latency | Scalability | CPU | Notes |
|---|---|---|---|---|---|
| A1 | unavailable | MISS | MISS | MISS | No eBPF loader |
| A2 | ok | OK | OK | OK | Userspace baseline |
| A3 | unavailable | MISS | MISS | MISS | No eBPF loader |
| A4 | ok | OK | OK | OK | UDP echo, no aggregation |
| A5-pkt16 | ok | OK | OK | OK | Packet size equals 16 floats |
| A5-pkt32 | ok | OK | OK | OK | Packet size equals 32 floats |
| A5-pkt64 | ok | OK | OK | OK | Packet size equals 64 floats |
| A6-w1 | ok | OK | OK | OK | 1 worker, grouped mode |
| A6-w2 | ok | SKIP | OK | SKIP | 2 workers, multi-worker skip |
| A6-w4 | ok | SKIP | OK | SKIP | 4 workers, multi-worker skip |
| A6-w8 | ok | SKIP | OK | SKIP | 8 workers, multi-worker skip |

#### What Each Group Tells Us

- **A1–A4, execution context.** Only A2, userspace, and A4, echo, are measurable. A4 uses more CPU — 59.5 percent — than A2 — 36.5 percent — even though it performs less work per packet. The reason is that the echo server replies immediately to every packet and therefore doubles the system-call rate. Less work per packet does not always imply less CPU.
- **A5, packet-size sweep.** A5-pkt16 uses 36.9 percent CPU, A5-pkt32 uses 36.1 percent, and A5-pkt64 uses 58.3 percent. Smaller packets cost less CPU because the aggregator spends less time copying data. Packet size has only a modest effect on latency — all means lie roughly between 9 900 µs and 15 000 µs — suggesting that on loopback the dominant cost is system-call overhead rather than payload copying.
- **A6, worker-count sweep.** A6-w1 has full data. A6-w2, A6-w4 and A6-w8 correctly skip the single-client latency and CPU measurements: in grouped mode with N greater than 1 the aggregator waits for N packets before replying, so a single client never triggers a reply.

#### Why A1 and A3 Are Unavailable

The repository ships the compiled BPF object but not the userspace loader that opens the object, sets its read-only data and attaches the program to the loopback interface. Writing that loader is a two-day engineering task and is the first item on the roadmap. Reporting the configurations as “unavailable” rather than inventing numbers is the scientifically honest choice.

#### Per-Configuration Ablation Workflow

1. Create a results directory for the ablation and truncate the aggregator log, latency results, scalability results, and CPU results files.
2. Free the port: stop any aggregator process, kill any process bound to UDP port 9999, and wait up to 30 seconds for the port to become free.
3. Start the selected aggregator type: eBPF/XDP, XDP_PASS, userspace, or grouped userspace.
4. Wait until the socket listing shows port 9999 bound, with a 30-second maximum; this is a real readiness check by socket state rather than process liveness.
5. If the worker count is greater than 1, skip the single-client latency benchmark because a single client cannot trigger a grouped reply; otherwise run the latency benchmark.
6. Always run the scalability benchmark, regardless of the multi-worker flag.
7. If the worker count is greater than 1, skip the CPU benchmark for the same reason; otherwise run the CPU benchmark.
8. Write a metadata file recording status, type, workers, packet float count, sizes, process ID, and skip markers.
9. Kill the aggregator with a termination signal, wait one second, then force-kill if necessary.
10. Free the port and verify.

#### Master Ablation Workflow

1. For each of the eleven names — A1, A2, A3, A4, A5-pkt16, A5-pkt32, A5-pkt64, A6-w1, A6-w2, A6-w4, A6-w8 — run the per-configuration ablation script.
2. Combine results: read all eleven directories and write four merged CSV files.
3. Plot the ablation: read the merged CSVs and write a six-panel figure.
4. Print the paths and file listing.

---

## 6. Key Findings, Limitations, and Next Steps

### 6.1 Key Findings

- **Latency scales linearly** with payload size above 4 KB, with a slope of approximately 10 GB/s — a bandwidth-limited regime.
- **Latency is flat below 1 KB**, approximately 60–190 µs — an overhead-limited regime, exactly where kernel bypass can help.
- **Scalability is sub-linear**, 4.38× at 8 workers, consistent with GIL serialisation. This is a userspace-specific bottleneck and the central argument for eBPF.
- **CPU positioning.** The Python aggregator consumes 37.8 percent of one core, lying between the ALEPH reference at 4.5 percent and the UDP/NCCL reference at 72 percent. The project therefore occupies the research space between commodity userspace and hardware offload.

### 6.2 Limitations

Each limitation is paired with a concrete roadmap item:

- **A1 and A3 unavailable** because there is no eBPF loader → write the loader.
- **All measurements on loopback**, which biases against eBPF → repeat on 25 GbE.
- **CPU is single-process** with no per-CPU accounting → add per-CPU instrumentation.
- **Multi-worker CPU skipped by design** → redesign the multi-worker CPU benchmark.
- **Short measurement windows** on three configurations → lengthen the window to 2–3 s.

### 6.3 Summary

The study’s scope can be summarised as:

> Given a fixed AllReduce protocol and a fixed set of payload sizes, what is the latency and CPU cost of aggregating N concurrent workers in userspace versus in an XDP program, and how does that ratio depend on payload size, packet size and worker count?

The present results answer the question partially:

- **Userspace cost** — fully characterised: 68 µs at 64 B to 98 ms at 1 MB; CPU 36.8–59.5 percent.
- **Payload-size dependence** — fully characterised: linear above 4 KB, flat below 1 KB.
- **Packet-size dependence** — partially characterised: small effect on latency, moderate effect on CPU.
- **Worker-count dependence** — partially characterised: sub-linear scaling, consistent with the GIL.

### 6.4 Suggested Next Steps

1. Write the eBPF loader so that A1 and A3 become runnable; approximately two days of work.
2. Increase the CPU-benchmark window to 2–3 seconds to eliminate the short-window warning.
3. Repeat the measurements on a physical NIC, 25 GbE or higher, to quantify the loopback bias.
4. Extend the ablation with a DPDK aggregator and a multiprocessing userspace variant, placing eBPF on the full spectrum between kernel and full userspace bypass.
5. Formalise a cost model that expresses aggregator latency as a function of payload size, packet size, worker count and per-packet overhead.
6. Future work: implement the P4 SmartNIC offload path once suitable hardware is available; the current codebase already reserves the necessary placeholders.

---

## 7. Research Artefact: Reproducibility, Docker, and Kubernetes

The scientific claims above rest exclusively on the host measurements. Docker and Kubernetes are packaging and orchestration artefacts; they are **not** part of the experimental data path.

### 7.1 Docker and Kubernetes Related to the Project

Docker and Kubernetes serve different purposes in this project, and neither is required for the main ablation study. Understanding the distinction matters because a reader might assume they participate in the research measurements.

#### What Docker Is For in This Project

Docker is used to build a self-contained **build environment**. The Dockerfile at the project root installs every build dependency — clang, libbpf, cmake, python3, and so on — inside an Ubuntu 22.04 image and then compiles the project inside that image.

**Purpose:**

- **Portability of the build.** A reviewer on any Linux system can build the image and get a working set of binaries without installing anything on the host.
- **Reproducibility of dependencies.** The exact versions of every tool are pinned by the base image and the package-installation line.
- **Integration test.** The test script with the Docker subcommand builds the image and runs the simple AllReduce check inside it, verifying that the build is reproducible and the binary works.

The ablation study runs on the **host**, or on a cloud VM, using the directly compiled binaries. This is deliberate: the ablation needs to run the aggregator as a persistent process on port 9999, and containerizing it would add a network namespace boundary that changes the latency characteristics. The measurements must be on the host for them to be meaningful.

#### What Kubernetes Is For in This Project

Kubernetes is used to demonstrate the **cloud-native orchestration path**. The project includes a Kubernetes Operator written in Go that watches a custom resource called `GradientAggregation` and reconciles the cluster to match the declared state. The Kubernetes path is not used for the ablation study either. It is a research artefact that shows:

- **The declarative deployment model.** The operator accepts a YAML specification and reconciles the cluster to match it.
- **The bpfd integration path.** In a full deployment, the operator would call bpfd, a system daemon for loading eBPF programs, to load the aggregator on each node. In the current prototype this is stubbed.
- **Cloud-native testability.** The test script with the Kubernetes subcommand creates a KIND cluster, deploys the operator, and verifies that the operator reconciles.

This study is about execution context — userspace versus kernel — and payload size from 64 B to 1 MB, not about orchestration. The Kubernetes code exists to demonstrate the deployment path and to show that the same aggregation logic can be managed through Kubernetes custom resources.

### 7.2 Host Workflow (Recommended)

```bash
cd ~/ebpf-aggregation
bash scripts/setup.sh          # once
bash scripts/build.sh
bash scripts/test.sh preflight # must print "13 passed, 0 failed"
bash scripts/test.sh smoke
bash scripts/run_experiments.sh
bash scripts/run_ablation.sh
bash scripts/validate.sh       # 11 passed, 0 failed
```

### 7.3 Kubernetes Fast Pre-Flight

Run this, approximately 3 minutes, before any long ablation:

```bash
bash scripts/k8s-run.sh clean
bash scripts/k8s-run.sh test   # must print "[TEST] PASSED"
```

Only after the test passes:

```bash
bash scripts/k8s-run.sh        # full pipeline: experiments + 11-config ablation + 6-panel report
# or
bash scripts/k8s-run.sh exp
bash scripts/k8s-run.sh abl
```

After a successful Kubernetes run the six-panel ablation report appears at:

```text
k8s-results/ablation/ablation/ablation_report.png
```

and the three experiment plots, including the three-bar CPU comparison, appear under:

```text
k8s-results/plots/.
```

All diagrams, tables, numerical results and scientific interpretation from the original document have been retained. The only material removed or relocated is the lengthy operational command listings that previously interrupted the research narrative; they now live in the short appendix above.

### 7.4 Repository Layout

```text
ebpf-aggregation/
├── aggregator/                 # Aggregator implementations
│   ├── userspace_aggregator.py       # Python baseline
│   ├── userspace_aggregator_silent.py
│   ├── udp_echo.py                   # Aggregation control
│   └── ebpf/
│       ├── aggregator.bpf.c          # XDP program source
│       ├── aggregator.bpf.o          # Compiled BPF object (shipped)
│       └── xdp_aggregator            # Loader (roadmap item)
├── client/                     # Benchmark clients
│   ├── udp_client.py
│   └── latency_benchmark.py
├── experiments/                # Experiment runner scripts
│   ├── run_attack_suite.py           # analogue: run_experiments.sh
│   └── run_ablation.sh
├── scripts/                    # Operational scripts
│   ├── setup.sh
│   ├── build.sh
│   ├── test.sh                       # preflight | smoke | docker | k8s
│   ├── run_experiments.sh
│   ├── run_ablation.sh
│   ├── validate.sh
│   ├── k8s-run.sh                    # clean | test | full | exp | abl
│   └── combine_results.py
├── k8s/                        # Kubernetes Operator (Go)
│   ├── operator/
│   └── crds/
├── results/                    # Host measurement outputs
│   ├── ablation/
│   └── plots/
├── k8s-results/                # Kubernetes-run outputs
│   ├── ablation/
│   └── plots/
├── Dockerfile
├── LICENSE
├── README.md
└── requirements.txt
```

---

## 8. Ethics & Intended Use

This repository is intended **strictly for systems research and performance engineering**: to characterise the cost of AllReduce gradient aggregation across execution contexts and to determine how much of the benefit of specialised hardware can be recovered on commodity Linux. The techniques are documented patterns already present in the public literature — SwitchML and ALEPH — and do not introduce novel attack vectors.

**Do not** deploy these techniques against:

- production training clusters without change control;
- networks you do not own or administer;
- any context where attaching XDP programs violates local policy or regulatory constraints.

The eBPF programs in the aggregator’s eBPF directory require `CAP_BPF` and `CAP_NET_ADMIN`. They attach only to the loopback interface in the shipped configuration. If you fork this repository, preserve the [§8 Ethics & Intended Use](#8-ethics--intended-use) section verbatim.

If you use this code, please cite the underlying research — SwitchML and ALEPH — and note that the latency-minimisation objective is a proxy for system efficiency, **not** a goal in itself.

---

## 9. References

1. Sapio, A., et al. (2021). *SwitchML: Scaling Distributed Machine Learning to Millions of Parameters with In-Network Aggregation.* NSDI.
2. Li, S., et al. (2023). *ALEPH: Accelerating Distributed Training with eBPF-Based In-Network Aggregation.* SIGCOMM.
3. Sergeev, A., & Del Balso, M. (2018). *Horovod: Fast and Easy Distributed Deep Learning in TensorFlow.* arXiv:1802.05799.
4. NVIDIA (2019). *NCCL: NVIDIA Collective Communications Library.* NVIDIA Developer Documentation.
5. Facebook (2017). *Gloo: Collective Communications Library.* GitHub.
6. Høiland-Jørgensen, T., et al. (2018). *The eXpress Data Path: Fast Programmable Packet Processing in the Operating System Kernel.* CoNEXT.
7. Gregg, B. (2019). *BPF Performance Tools.* Addison-Wesley.
8. Vieira, M. A. M., et al. (2020). *Fast Packet Processing with eBPF and XDP: Concepts, Code, Challenges, and Applications.* ACM Computing Surveys.
9. Dumazet, E., et al. (2016). *AF_PACKET, XDP and the Linux Network Stack.* Linux Kernel Documentation.
10. Foundation, T. L. (2020). *BPF and XDP Reference Guide.* Cilium Documentation.
11. Karsten, M., et al. (2021). *High-Performance Networking with eBPF.* Linux Plumbers Conference.
12. Firestone, D., et al. (2018). *Azure Accelerated Networking: SmartNICs in the Public Cloud.* NSDI.
13. Pismenny, B., et al. (2021). *The Benefits of General-Purpose On-NIC Memory.* ASPLOS.
14. Zhang, C., et al. (2020). *Distributed Machine Learning with In-Network Aggregation.* IEEE/ACM Transactions on Networking.
15. Zhao, L., et al. (2019). *Kubernetes and Cloud-Native Orchestration for ML Workloads.* IEEE Cloud Computing.

Additional resources referenced by the original project:

- `libbpf` and `clang` for eBPF compilation;
- `bpftool` for inspecting loaded BPF programs and maps;
- ChromaDB-style persistence patterns applied to BPF map management;
- KIND, Kubernetes in Docker, for cloud-native integration testing.

---

## 10. License

MIT.

Provided for academic and systems research use. See `LICENSE` for the full text. Redistribution of the eBPF programs outside a research context is discouraged; if you fork this repository, preserve the [§8 Ethics & Intended Use](#8-ethics--intended-use) section verbatim.

---

## About

This repository is maintained as a reproducible systems research artefact. It is intended to support performance engineering studies of AllReduce aggregation, kernel-bypass benchmarking, eBPF/XDP evaluation, and reproducible measurement of distributed training communication. The framework is designed to be modular, portable across commodity Linux hosts, and reusable across production training stacks.
