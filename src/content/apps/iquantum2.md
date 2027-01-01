---
title: iQuantum2
summary: An integrated toolkit for simulating next-generation quantum computing. Classical clouds, multi-architecture quantum processors, quantum networks, QKD links and fault-tolerant execution all run on one discrete-event clock, built on CloudSim 7.
seoDescription: iQuantum2, an open-source quantum cloud simulator on CloudSim 7 with QPUTwin digital twins, quantum networks, QKD and fault tolerance in one discrete-event toolkit.
url: https://koustavmondal.com/iquantum2-docs/
kind: software
linkLabel: Read the docs
os: Windows, macOS and Linux (installers, or Java 21+ from source)
license: Apache-2.0
download: https://github.com/Cloudslab/iQuantum/releases/latest
category: Research
status: Live
date: 2026-12-19
tags: [Quantum computing, Quantum cloud, Quantum networks, QKD, Fault tolerance, Discrete-event simulation]
stack: [Java, CloudSim 7, Maven, YAML, QPUTwin]
repo: https://github.com/Cloudslab/iQuantum
paper: mondal2026iquantum2
art: cluster
screenshot: /images/apps/iquantum2.webp
screenshotAlt: The iQuantum2 architecture, with the Studio, scenario and Java API interfaces above a co-simulation core of classical, quantum, network and QKD models on one CloudSim 7 clock
featured: true
---

## What it does

iQuantum2 is the second major release of iQuantum, the open-source **discrete-event toolkit** for quantum computing environments. It moves iQuantum to CloudSim 7 and simulates every side of a hybrid quantum system on **one clock**:

- **Classical cloud.** The complete CloudSim 7 engine: VMs, containers, network topologies and power-aware hosts.
- **Quantum cloud.** Quantum datacenters, QNodes, QTasks and brokers. QTasks run on the calibration-faithful [QPUTwin](/apps/qputwin/) digital twins of seven commercial QPUs, which return counts, fidelity and the hardware time.
- **Quantum networks.** Heralded entanglement, repeaters with swapping, purification, memory decoherence and routing.
- **Quantum communication and QKD.** BB84 with decoy states, E91, teleportation and superdense coding, on an exact density-matrix engine.
- **Fault tolerance.** Repetition, Steane, Shor and surface codes with decoders, plus QPU failures, retries and checkpoints.

Because the simulator knows what an eavesdropper really learned, it also **audits every accepted QKD key** against that ground truth, which no physical experiment can do.

## How to use it

1. Download the installer for Windows, macOS or Linux from the latest release. It includes its own Java runtime, **iQuantum2 Studio**, all 114 examples and QPUTwin.
2. Describe an environment in a YAML scenario: datacenters, QPUs, network links, QKD links and faults. You can also build it in the forms in Studio.
3. Run it with `iquantum2 simulate my-env.yaml` or from Studio, and read the vector PDF report, the figures and the raw results.

Everything iQuantum 1.0 offers keeps working, and it can also be used as a Java library.

## How it works

Every model schedules its events on the same CloudSim event queue, so a QTask's wait, a network's entanglement and a QKD link's key are all measured in the same simulated time. Against iQuantum, NetSquid, SeQUeNCe, QuNetSim, Stim, PyMatching 2, Qiskit Aer and analytic theory, iQuantum2 reproduces iQuantum's results, runs up to 95 times faster, and computes swapped fidelities exactly.

The design and the full evaluation are in the paper, [iQuantum2: An Integrated Toolkit with Multi-Architecture, Networking and Fault-Tolerance for Next-Generation Quantum Computing](/publications/iquantum2-an-integrated-toolkit-with-multi-architecture/) (arXiv:2612.49403). The [documentation](https://koustavmondal.com/iquantum2-docs/) covers installation, every feature, the physics and the research results.

## Why I built it

I work on fault-tolerant distributed quantum computing at the qCLOUDS Lab, University of Melbourne. Studying how quantum clouds should place and protect work needs the cloud, the processors, the network and the failures in one experiment, with processors that behave like real ones. iQuantum2 brings those together.
