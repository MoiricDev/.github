<p align="center">
  <img src="https://raw.githubusercontent.com/MoiricDev/.github/main/profile/assets/moiricdev-logo.jpg" alt="MoiricDev — The Moiric Loom" width="160" />
</p>

# MoiricDev — *The Moiric Loom*

**MoiricDev** builds sovereign, hardware-sympathetic intelligence, storage, and host-convergence systems in pure `#![no_std]`-first Rust.

Rather than forcing intelligence runtimes into a linear seven-layer stack or wrapping opaque third-party inference/training frameworks, **The Moiric Loom** weaves three physical **Strata (the *Warp*)** with cross-cutting binary, telemetry, vault, and epistemic **Wefts**:

```mermaid
flowchart TD
    subgraph CROWN["Epistemic & Constitutional Crown"]
        RL["MoiricDev/Realms — The Epistemic Canon (Split-Custody Public/Private Monographs & Lean4/Z3 Proofs)"]
        NM["MoiricDev/Nomos — The Sovereign Warden (Host Convergence, Silicon Leases & Mesh Governance)"]
        HP["MoiricDev/Hephaestus — The Vault & Foundry (BLAKE3 CAS, LTX1 SQLite WAL Vaults, MMR Logs & Nix Infra)"]
    end

    subgraph GYRE["The Plastic Gyre (Closed-Loop Intelligence Cycle)"]
        HX["MoiricDev/HexCore — The Deliberative Helm (3-Zone Context, Warrant & Universal Fenwick UI/TUI)"]
        AC["MoiricDev/Acumen — The 3-Pipe Conduit (Heterogeneous VRAM + RAM + NVMe Inference & MoE E_ext)"]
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
    RL --> HP
    NM --> AC
    NM --> HP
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
- **[`MoiricDev/Hephaestus`](https://github.com/MoiricDev/Hephaestus)** — *The Vault & Foundry*: Authoritative Jujutsu (`jj-lib`) FastCDC + BLAKE3 CAS storage backend, Litestream `"LTX1"` SQLite WAL vault replication, BLAKE3 MMR decision/observation logs, and declarative Nix infrastructure.

*(Paired with private substrate & plasticity crates inside `MoiricDev`: **Signet**, **Anvil**, **Imprint**, **Acumen**, and **moiric-canon-vault**.)*
