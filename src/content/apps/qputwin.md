---
title: QPUTwin
summary: Calibration-faithful digital twins of seven real quantum processors (Quantinuum Helios, IonQ Forte, Rigetti Ankaa-3, IQM Emerald, IBM Heron r3, IBM Nighthawk, Google Willow) behind one OpenQASM API.
seoDescription: QPUTwin, an open-source quantum digital twin and QPU emulator with calibrated noise for IBM, Google, IonQ, Quantinuum, Rigetti and IQM processors.
url: https://koustavmondal.com/qputwin-docs/
kind: software
linkLabel: Read the docs
os: Linux, macOS and Windows (Docker Compose or Python)
license: Apache-2.0
category: Research
status: Live
date: 2026-11-20
tags: [Quantum computing, Digital twin, QPU emulator, OpenQASM, Noise modelling]
stack: [Python, NumPy, SciPy, FastAPI, Docker]
repo: https://github.com/Cloudslab/QPUTwin
paper: mondal2026qputwin
art: qubit
screenshot: /images/apps/qputwin.webp
screenshotAlt: Qubit connectivity of the seven quantum processors QPUTwin reproduces, from all-to-all trapped-ion devices to heavy-hex and square-lattice superconducting chips
featured: true
---

## What it does

QPUTwin is an open-source **quantum digital twin** and **QPU emulator**. It reproduces seven real quantum processors, two trapped-ion and five superconducting, with their native gates, qubit connectivity, calibrated noise and gate timing:

- **Calibration-faithful noise.** Every gate matches its published fidelity, together with T1/T2, crosstalk, leakage, quasi-static drift and readout error.
- **Three simulation engines.** Statevector, density matrix and quantum trajectories, chosen per job.
- **Real compilation.** OpenQASM 2 and 3 input, native-gate compilation and SABRE routing onto each chip's coupling map.
- **Telemetry.** Every job reports where its latency went, for benchmarking and research.

Nothing below the HTTP API uses a vendor SDK: the physics is written from scratch in NumPy and SciPy.

## How to use it

1. Start the stack with Docker Compose (`docker compose up -d --wait`), or install the Python library with `uv`.
2. Send an OpenQASM circuit to the orchestrator on `localhost:8000` and pick a device.
3. Compare the same circuit across trapped-ion and superconducting twins.

The [documentation](https://koustavmondal.com/qputwin-docs/) has the installation guide, a quick start, a tutorial, the API reference and the benchmark results.

The design and the evaluation are described in the paper, [QPUTwin: Calibration-Faithful, Service-Oriented Digital Twins of Trapped-Ion and Superconducting Quantum Processors](/publications/qputwin-calibration-faithful-service-oriented-digital-twins/) (arXiv:2612.00700). It is also the backend that runs quantum tasks in [iQuantum2](/apps/iquantum2/).

## Why I built it

I work on fault-tolerant distributed quantum computing at the qCLOUDS Lab, University of Melbourne. Testing schedulers and distributed protocols needs many quantum processors that behave like the real ones, on demand and without queue time. QPUTwin provides them.
