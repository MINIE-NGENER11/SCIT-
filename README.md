# SCIT v3.0 — Chiplet-Cache Architecture, MIV M3D LPDDR IGZO & Modular Packaging

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

**SCIT v3.0** is an open-source 3D chiplet packaging, memory hierarchy, and interconnect architecture suite (**EMIB + X3D + M3D + Fan-Out RDL + IGZO + MIV**). Designed as modular *"Silicon LEGO"* for laptops, desktop CPUs, consoles, discrete GPUs, workstations, and AI servers, it aims to deliver a *Monolithic Die Effect* while keeping costs and thermal hotspots in check.

> Note: This repository documents an architectural concept and design exploration (including conceptual bandwidth/bus targets). See [Mems](Mems) for intentional hardware humor and memes.

---

## What's New in SCIT v3.0

- **SCIT-C (Universal Low-Cost Chiplet-Cache Variant):** Splits the substrate-level cache into small, standardized chiplets/tiles instead of a single monolithic block—built to scale across budget/mainstream devices and servers alike while improving yield.
- **Substrate-Mounted M3D LPDDR IGZO:** Monolithic 3D **M3D LPDDR IGZO** memory stacks placed directly on the substrate/interposer alongside **SCIT-C** cache tiles to shorten routing paths.
- **Wider Bus via MIV:** Re-evaluated interconnect density using **MIV (Monolithic Inter-tier Vias)** for shorter contact pitch, targeting **2048–3072-bit bus width per stack** (architectural target; subject to PHY area, power integrity, and IGZO signaling limits).
- **Thermal TSVs & Dedicated Connection Zone:** Thermal TSVs placed near MIV regions help channel heat vertically toward the substrate/cooling solution, paired with a compact substrate connection zone / connector chiplets for clean attachment.
- **Brocken Control Loop:** *Brocken Curve* (V/F guardrail), *Brocken Boost* (dynamic per-zone scaling via *LCD* and *PowerTSV*), and *Brocken Optimizer* (autonomous undervolting, silicon-lottery balancing, and stability fallback).
  ## What's New in SCIT v3.1

- **Hybrid Si-Base M3D LPDDR IGZO Stacks:** Uses a high-speed monocrystalline silicon **Base Die** at the bottom of the *M3D LPDDR IGZO* stack for multiplexing (MUX), timing/ECC, buffering, and high-frequency PHY signaling, overcoming IGZO mobility limits while upper IGZO tiers preserve ultra-low leakage and wide parallel throughput via *MIV*.
- **Bottom-Side Thermal Coupling:** Anchors high-switching multiplexer and PHY logic directly above the substrate and *Thermal TSVs* to keep heat away from upper IGZO storage tiers.
- **MCD / MIV Bus Re-Alignment:** Pairs *MIV* fan-out into the Si Base Die with *MCD* channel aggregation so internal IGZO tiers can run at comfortable clock rates without starving external bus bandwidth.
--- 
## 1. Core Architectural Pillars

### 1.1. Coaxially Shielded TSV Islands & Backside Power Delivery
- **TSV Islands:** Vertical interconnects grouped in isolated zones with guard rings to reduce mechanical/thermal stress on active logic.
- **Coaxial Faraday Cage Shielding:** Central Power TSVs and **Thermal TSVs** (especially near **MIV** regions) enclosed by grounded Ground TSVs to limit switching noise and crosstalk.
- **Hardware Redundancy:** Spare TSV lanes remapped by the local **LCD** over time.

### 1.2. Unified MCD (Memory Control Die)
- **50/50 Split:** Controller logic and PHY transceivers balanced across a dedicated die with Full-Die TSVs.
- **Zero-Skew Boundary Clock & 1:1 Lock:** Master clock/PLL aligned to reduce resynchronization overhead; supports **Dual MCD** scaling on high-end boards.

### 1.3. Autonomous LCD & SCIT-C Segmented Cache
- **Local Substrate Supervisor:** The **Logic Core Die (LCD)** coordinates coherence, routing, fault isolation, refresh cycles, and the *Brocken* V/F loop.
- **SCIT-C Tile Pool:** Modular cache chiplets connected across the interposer / Fan-Out RDL so capacity can scale per tier without redesigning the entire package.

### 1.4. M3D LPDDR IGZO Stacks & Substrate Attachment
- **Direct Substrate Placement:** **M3D LPDDR IGZO** stacks sit directly on the substrate/interposer with a **2048–3072-bit per-stack** MIV-enabled bus concept.
- **Compact Connection Zone / Chiplets:** Dedicated small area or connector/bridge chiplets handle attachment to the substrate while balancing routing density and hop overhead.
- **Dual-Profile Signaling:** Supports eco/base and higher-throughput operating profiles within hard thermal limits (e.g., 80 °C logic / 85 °C memory reference guardrails).
 - *Si CMOS Base Die (MUX Tier):* Bottom-layer silicon logic die bridging *2048–3072-bit* MIV-fed IGZO tiers to high-speed *MCD* / substrate links.
### 1.5. Modular Shoreline I/O & Interconnects
- **75% Active / 25% Perimeter:** Keeps stiffeners, decoupling, and shoreline I/O (PCIe, xGMI / NVLink / UALink / SCIT-Link) organized around the edge.
   ## 2. Package Floorplan (v3.0 Concept)

```text
+===================================================================================+
|               SUBSTRATE PERIMETER (25% Area: Stiffener Ring & Decaps)             |
|  +-----------------------------------------------------------------------------+  |
|  | [Shoreline I/O]                 [Dedicated IOD: xGMI / NVLink / UALink]     |  |
|  +-----------------------------------------------------------------------------+  |
|  |   +-----------------------+   +-----------------------+   +---------------+   |  |
|  |   |   LEFT MCD + M3D IGZO |   |    TOP-TIER LOGIC     |   |  RIGHT MCD    |   |  |
|  |   |   LPDDR (2048-3072b/  |   |  [Compute / GCDs]     |   |  (Optional)   |   |  |
|  |   |   stack target) + MIV |   |  [SCIT-C Cache Tiles] |   |  + Thermal    |   |  |
|  |   |   + Thermal TSVs      |   |  [Autonomous LCD]     |   |    TSVs       |   |  |
|  |   +-----------------------+   +-----------------------+   +---------------+   |  |
|  |        [Compact Substrate Connection Zone / Bridge Chiplets]                |  |
|  +-----------------------------------------------------------------------------+  |
+===================================================================================+
``` 
### 3. Product Tiers & Reference Configurations

| Tier | Layout & Cache | Target Role |
| :--- | :--- | :--- |
| **SCIT-C Client / Laptop** | Compute + LCD + compact SCIT-C tiles | Low-cost, power-aware scaling |
| **SCIT Desktop / Console** | Multi-core/GCD + LCD + tiled cache | High-clock gaming & low latency |
| **SCIT Workstation / GPU** | Dual MCD + expanded SCIT-C pool | Heavy rendering & local AI |
| **SCIT-C AI Server** | Multi-chiplet cluster + LCD mesh | Large-context inference & KV-cache |

### 4. Hardware Command Set (SCIT-Link)

| Command | Priority | Role |
| :--- | :--- | :--- |
| `HI_IAM_LCD_Nx` | High | Hot-plug handshake & self-test |
| `WELCOME_ACK` | High | Cluster admission & map sync |
| `HEARTBEAT_FREE` | Normal | Free capacity reporting |
| `TEMP_XX_MEMORY_TEMP_YY` | Normal | Logic & M3D memory telemetry |
| `CRITICAL_THERMAL_WARN` | Critical | Pre-throttle rollback trigger |
| `PUSH_BACKUP` / `DROP_BACKUP` | Background | Replication & cleanup |
| `COMMIT_ACK` | High | Compute block verification |
