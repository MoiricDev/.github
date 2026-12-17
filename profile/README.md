# MoiricDev — *The Moiric Loom*

**MoiricDev** builds sovereign, hardware-sympathetic intelligence and host-convergence systems in pure `#![no_std]`-first Rust.

Rather than forcing intelligence runtimes into a linear seven-layer stack or wrapping opaque third-party inference/training frameworks, **The Moiric Loom** weaves three physical **Strata (the *Warp*)** with cross-cutting binary, telemetry, and epistemic **Wefts**:

```mermaid
flowchart TD
    subgraph CROWN["Epistemic & Constitutional Crown"]
        RL["MoiricDev/Realms — The Epistemic Canon (Living Monographs, Provenance & Formal Publication)"]
        NM["MoiricDev/Nomos — The Sovereign Warden (Host Convergence, Silicon Leases & Mesh Governance)"]
    end

    subgraph GYRE["The Plastic Gyre (Closed-Loop Intelligence Cycle)"]
        HX["MoiricDev/HexCore — The Deliberative Helm (3-Zone Context, Warrant & Universal Fenwick UI/TUI)"]
        AC["MoiricDev/Acumen — The 3-Pipe Conduit (Heterogeneous VRAM + RAM + NVMe Inference Engine)"]
        IM["MoiricDev/Imprint — The Crucible (Weight-Space Plasticity, Student Co-Distillation & MoE Routing)"]
    end

    subgraph FLOOR["Cross-Cutting Wefts & Silicon Floor"]
        SG["MoiricDev/Signet — The Binary Covenant (Zero-Copy 4 KiB SHA-256 Wire Frames)"]
        AN["MoiricDev/Anvil — The Silicon Die (ISA Micro-Ops, Non-Temporal SIMD & GPU Kernels)"]
        FB["MoiricDev/FabricO11y — The Moiré Gauge (Additive ns/tok, Dual-Rail Silicon Joules & Interference)"]
    end

    RL --> HX
    RL --> IM
    RL --> NM
    NM --> AC
    HX --> AC
    AC --> HX
    HX --> IM
    IM --> AC
    FB --> RL
    FB --> NM
    SG --> AN
    SG --> IM
    SG --> AC
    SG --> HX
    SG --> RL
    AN --> AC
    AN --> IM
```

## Public Constellation Repositories

- **[`MoiricDev/Nomos`](https://github.com/MoiricDev/Nomos)** — *The Sovereign Warden*: Host-state convergence, fleet governance, silicon clock/power leases, authenticated private-mesh admission, and two-room Frozen-Proof verification for Linux.
- **[`MoiricDev/HexCore`](https://github.com/MoiricDev/HexCore)** — *The Deliberative Helm*: Sans-I/O hexagonal deliberative runtime, 3-zone prefix-invariant context engine, epistemic warrant gating, and universal `FenwickViewport` terminal/web workspace.
- **[`MoiricDev/FabricO11y`](https://github.com/MoiricDev/FabricO11y)** — *The Moiré Gauge*: Single-authority observability, additive nanosecond and dual-rail silicon microjoule accounting, and $2^k$ hardware interference analysis.
- **[`MoiricDev/Realms`](https://github.com/MoiricDev/Realms)** — *The Epistemic Canon*: Programmable knowledge platform with split-custody public/private visibility, Lean 4 & Z3 publication invariants, immutable SHA-256 evidence, and living Monographs.

*(Paired with private substrate & plasticity crates inside `MoiricDev`: **Signet**, **Anvil**, **Imprint**, **Acumen**, and **moiric-canon-vault**.)*
