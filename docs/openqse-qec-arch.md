---
type: markdown
---

# openQSE QEC Reference Architecture

This architecture connects hybrid quantum applications and HPC orchestration
to an execution environment that coordinates quantum error correction (QEC).
The diagrams show a conceptual stack and possible integration points.

## Higher-level stack

```mermaid
flowchart TB
    subgraph APP["APPLICATIONS"]
        direction LR
        SQD["SQD Workflow"]
        VQE["VQE Workflow"]
        SQD ~~~ VQE
    end

    subgraph AO["APPLICATION ORCHESTRATION"]
        direction LR
        PREFECT["QCSC Prefect"]
        TIERKREIS["Tierkreis"]
        STREAMFLOW["StreamFlow"]
        PYCOMPS["pyCOMPS"]
        PREFECT ~~~ TIERKREIS ~~~ STREAMFLOW ~~~ PYCOMPS
    end

    subgraph MW["APPLICATION MIDDLEWARE"]
        PROCESSES["Application processes"]
        SDK["Qiskit SDK / PennyLane SDK"]
        COMPILERS["Qiskit / MQT-Core / Catalyst compilers"]
        PROCESSES --> SDK --> COMPILERS
    end

    subgraph SO["SYSTEM ORCHESTRATION"]
        SLURM["<span style='display:inline-block;width:110px'>Slurm</span>"]
        FLUX["<span style='display:inline-block;width:110px'>Flux</span>"]
        QRI["<span style='display:inline-block;width:300px'>Quantum Resource Interface (QRI)<br/>QRMI / QDMI</span>"]
        SLURM --> QRI
        FLUX --> QRI
    end

    subgraph COMPUTE["COMPUTE"]
        direction LR
        CLASSICAL["Classical compute resources"]
        QUANTUM["Quantum resources<br/>IBM System Two / IQM Radiance"]
        CLASSICAL <--> QUANTUM
    end

    APP --> AO --> MW --> SO --> COMPUTE
```

Applications use workflow managers and middleware to prepare hybrid workloads.
Compilers produce programs for quantum resources, while system orchestration
coordinates access to classical and quantum compute. QRI provides a common
resource interface, with QRMI and QDMI as alternative implementations. A
common workload interface between workflow managers and resource managers is
also a candidate for exploration.

The compiled quantum execution package enters the executor shown below. The
exact package format and the boundary between resource management and execution
need further definition.

## QEC execution and decoder composition

```mermaid
---
config:
  flowchart:
    curve: rounded
    wrappingWidth: 350
  themeCSS: '.node .label, .node .label p, .node .label span { color: #172033 !important; fill: #172033 !important; }'
---
flowchart TB
    PKG["Compiled Quantum Execution Package"]

    subgraph CP["CONTROL PLANE"]
        direction TB
        EX["Executor / Orchestrator<br/>e.g. Xanadu Backline <br />or<br />AMD's SpaceRT"]
        CFG["Configure decoders and QPU<br/>Negotiate capabilities<br/>Establish communication channels<br/>Start, stop, and monitor"]
        EX --> CFG
    end

    PKG --> EX

    subgraph DP["REAL-TIME DATA PLANE"]
        direction TB

        QPU["QPU + Quantum Control System"]

        D1["Tier 1 Decoder<br/>Deltaflow / IBM<br/>Low-latency decoding"]

        IF["Decoder-to-Decoder Interface<br/>Syndromes / residual events<br/>Code metadata / confidence<br/>Timing / deadlines"]

        D2["Tier 2 Decoder<br/>Riverlane / IBM / GPU decoder<br/>Refinement or outer-code decoding"]

        FRAME["Correction / Pauli-Frame Manager"]

        QPU -->|"Syndrome measurements<br/>QECi or compatible interface"| D1

        D1 -->|"Intermediate decoding data"| IF
        IF --> D2

        D2 -->|"Logical decisions / corrections"| FRAME

        D1 -->|"Optional fast-path corrections"| FRAME

        FRAME -->|"Correction instructions<br/>or frame updates"| QPU
    end

    CFG -.->|"1 Configure"| QPU
    CFG -.->|"2 Configure"| D1
    CFG -.->|"3 Establish interface"| IF
    CFG -.->|"4 Configure"| D2
    CFG -.->|"5 Configure"| FRAME

    classDef control fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef decoder fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef interface fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef hardware fill:#fef3c7,stroke:#d97706,color:#78350f

    class EX,CFG control
    class D1,D2 decoder
    class IF,FRAME interface
    class QPU hardware
    style PKG fill:#e2e8f0,stroke:#64748b,color:#172033
```

The executor manages configuration and lifecycle through a control plane.
Syndrome data and decoding results flow directly through the data plane. The
numbered lines identify candidate openQSE orchestration interfaces.

1. **QPU and quantum control.** Configure the execution and QEC settings,
   including the measurement stream and the endpoints used for decoder data and
   control feedback. The QPU's control system executes the physical operations.
2. **Tier 1 decoder.** Discover and configure a compatible decoder and its
   execution context. Configuration may include the code, measurement ordering,
   timing requirements, and a decoding model or schedule derived from the
   compiled circuit. It also identifies where input and output are delivered.
3. **Decoder-to-decoder interface.** Establish the communication channel and
   negotiate the data format, code context, timing, and meaning of intermediate
   results. Compatible transport alone does not ensure that Tier 2 can interpret
   the data.
4. **Tier 2 decoder.** Configure a compatible decoder for its role, input from
   Tier 1, output destination, and applicable code and execution context. A
   decoder serving multiple executions needs a way to keep their streams and
   state distinct.
5. **Correction and Pauli-frame handling.** Configure how decoding results are
   associated with the execution and made available for frame updates, logical
   measurements, and conditional control. Frame tracking may be implemented by
   a decoder or the quantum control system instead of a separate component.

The compiled package and runtime must supply enough context to align decoder
configuration with the physical circuit. The executor also starts, stops, and
monitors the configured components. Tier 1 may provide a fast correction or pass
intermediate data to Tier 2. A correction may be tracked in a Pauli frame;
feedback to quantum control is needed when the computation requires an action.

The orchestration interfaces and the meaning of intermediate decoder data are
proposed areas for openQSE. The named components illustrate possible roles;
their programmatic configuration and interoperability require validation.

## References

- [NVIDIA Ising decoding](https://developer.nvidia.com/blog/nvidia-ising-introduces-ai-powered-workflows-to-build-fault-tolerant-quantum-systems/)
  describes neural-network pre-decoders used with global decoders such as
  PyMatching. It presents a real-time workflow using GPU and CPU resources.
- [Zero-G: A Pre-Decoder-Aware Decoder for Quantum Error Correction](https://arxiv.org/abs/2608.02030)
  describes a pre-decoder that passes a residual syndrome to a second decoder.
  The research reports CPU and FPGA benchmarks.
- [Hierarchical Quantum Error Correction with Hypergraph Product Code and Rotated Surface Code](https://academic.oup.com/ptep/article/2025/10/103A03/8262265)
  studies an inner surface code and an outer quantum LDPC code, with decoding
  at both levels.
- [Hierarchical Decoding for Quantum Error Correction](https://arxiv.org/abs/2611.16271)
  surveys multiple decoder stages for a single code and decoding across levels
  of hierarchical codes.

These examples illustrate approaches to composition. They do not establish
interoperability between independently developed decoder products.
