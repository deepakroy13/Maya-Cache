# Maya Cache Analysis (gem5 + SPEC CPU2017)

Trace-driven analysis of the **Maya** secure last-level cache (ISCA 2024) against a baseline LLC and a Mirage-style cache, plus a security analysis of its conflict-based-attack resistance.

> Items marked **[TODO]** are placeholders. Fill them in from your own results/code before submitting.

## Overview

Maya is a secure, fully-associative-style LLC design. This project has two deliverables:

1. **Trace-driven behaviour analysis.** gem5 records LLC access traces from SPEC CPU2017 benchmarks. Python models of three LLC designs replay the traces and report hit/miss behaviour.
2. **Security analysis.** A bucket-and-balls model with a double-exponential extrapolation of set-associative evictions (SAE) estimates how resistant the design is to conflict-based attacks.

An attack demonstration is **out of scope**.

## Repository layout

```
gem5/
├── configs/maya/llc_trace.py     # gem5 config that dumps LLC access traces
├── maya_project/
│   ├── caches.py                 # Baseline, Mirage and Maya cache models
│   ├── trace_reader.py           # Reads the gem5 trace files
│   ├── analyze_traces.py         # Deliverable 1: trace-driven analysis
│   ├── security.py               # Deliverable 2: bucket-and-balls + SAE extrapolation
│   ├── report.py                 # Builds the final tables/figures
│   └── README.md
├── scripts/
│   ├── maya_traces.txt           # Queue of benchmarks to trace
│   └── launch.request            # Watched by the Docker launcher
├── run_in_docker.command         # Launcher that runs gem5 inside Docker
├── x86_libs/                     # x86 guest libraries for SE mode
└── results/                      # Output (results.txt, traces, plots)
```

## Requirements

- gem5 (X86, SE mode) built in a Docker image (`gem5:latest`). The setup runs on Apple Silicon through Docker.
- SPEC CPU2017, mounted in the container at `/cpu2017`.
- Python 3 with **[TODO: list packages, e.g. numpy, matplotlib]**.

## How to run

### 1. Generate LLC traces with gem5

Add the benchmarks you want to `scripts/maya_traces.txt`, then start the launcher:

```bash
./run_in_docker.command
```

The launcher watches `scripts/launch.request` and runs `configs/maya/llc_trace.py` inside the container. Traces and gem5 output go to `results/`.

Manual equivalent (inside the container):

```bash
build/X86/gem5.opt -d /gem5/results/<benchmark> configs/maya/llc_trace.py \
    --bench=<benchmark> --cpu-type=X86O3CPU   # [TODO: confirm your exact options]
```

### 2. Run the trace-driven analysis (deliverable 1)

```bash
cd maya_project
python3 analyze_traces.py   # [TODO: add arguments]
```

It replays each trace through the Baseline, Mirage and Maya models in `caches.py`.

### 3. Run the security analysis (deliverable 2)

```bash
python3 security.py   # [TODO: add arguments]
```

### 4. Build the report

```bash
python3 report.py
```

## Methodology

| Step | Tool | Output |
|---|---|---|
| Collect LLC access traces | gem5 (`llc_trace.py`) on SPEC CPU2017 | trace files in `results/` |
| Model the cache designs | `caches.py` | Baseline, Mirage, Maya behaviour |
| Replay traces | `analyze_traces.py` + `trace_reader.py` | hit/miss statistics per design |
| Security estimate | `security.py` | SAE probability by bucket-and-balls model, extrapolated with a double-exponential fit |
| Summarise | `report.py` | tables and figures |

## Results

**[TODO: add a summary table of hit rate / miss rate per benchmark and design, and the SAE estimate.]**

## Notes and known issues

- `cpu2017.py` and `se.py` paths were fixed for the Docker setup.
- SPEC runs in SE mode can fail silently. Always check that each gem5 run ended with the expected exit cause.
- Absolute results depend on the benchmark window and on the trace length.

## References

- Maya cache, ISCA 2024 (**[TODO: add full citation]**).
- SPEC CPU2017, Standard Performance Evaluation Corporation.
- gem5 simulator, https://www.gem5.org
