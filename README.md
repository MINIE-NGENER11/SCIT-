## SCIT v2.9 — Brocken Curve, Optimizer, Tiled M3D 1T-SRAM & AI eXtreme Server

- *Brocken Curve (Guardrail):* Defines the hard voltage/frequency envelope so *Brocken Boost* stays strictly within safe silicon limits during transient peaks.
- *Brocken Boost:* Dynamic per-zone frequency and voltage scaling managed by the *LCD* ( *64–128 LC* ) via *PowerTSV* , pushing capable cores (such as a 6-core setup under a *360 mm* AIO) up to *5.7 GHz* when thermal and power headroom allow—bounded by *Brocken Curve* .
- *Brocken Optimizer (Autonomous LCD Undervolting & Stability):* Continuously validates compute and memory stability (ECC/telemetry), applies per-zone undervolting to both chiplets and memory stacks, and balances workloads across silicon-lottery boundaries with automatic fallback to the last verified V/F curve.
- *M3D IGZO LPDDR & Tiled M3D 1T-SRAM / eDRAM:* Monolithic 3D stacked *LPDDR* memory on low-leakage *IGZO* transistors paired with modular multi-stack *L4* clusters ( *1T-SRAM / eDRAM* ) linked via *Fan-Out RDL* , delivering high bus width, strong frequencies, low latency, higher yield, and lower heat across CPUs, GPUs, and hybrid designs.
- *AI eXtreme Server (SCIT-C Reference):* Dual *R102* compute chiplets ( *800 mm²* and *202 SM* each = *404 SM* ) over *128 GB M3D 1T-SRAM L4* via *InFO-oS* , paired with *16× M3D LPDDR5X* stacks on the substrate ( *2 TB* , *16,384-bit* bus, *PAM3 + QDR* ).
- *Frametime & 1% / 0.1% Lows:* Sustaining boost under liquid cooling and feeding cores with low-latency memory helps smooth out *1% low* and *0.1% low* frame dips in heavy scenes.
- *Hard Safety Limits:* Automatically throttles/backs off boost if die temperature reaches *80 °C* , hotspot delta exceeds *20 °C* , or *M3D IGZO LPDDR* hits *85 °C* 
 - **Cache coherence via LCD:** Logic Core Die (LCD) coordinates cache coherence, state tracking, and invalidation across chiplets instead of relying on a monolithic shared buffer.
- **Interconnect latency target:** Chiplet-to-chiplet transfers over the cache-connected interposer remain bounded around 15–30 ns under LCD-managed routing. 
![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)
 ### SCIT-C (Universal Low-Cost Chiplet-Cache Variant)

**SCIT-C** is a universal, cost-effective variant of the **SCIT** architecture where the substrate-level cache is split into small, standardized cache chiplets (tiles) instead of a large monolithic cache block.

- **Universal Across All Tiers:** The same modular cache chiplets scale seamlessly across laptops, desktop CPUs, discrete GPUs, gaming consoles, and hyperscale servers simply by adjusting tile count.
- **Significantly Lower Cost:** Small cache chiplets achieve much higher wafer yield and lower defect penalties than a single large monolithic cache die, making high-capacity L4/substrate cache affordable even for mainstream and budget hardware.
- **Modular "Silicon LEGO" Scaling:** Eliminates custom mask redesigns for each product tier—manufacturers assemble the target cache capacity from standard, low-cost cache tiles linked via Fan-Out RDL / interposer.
- **LCD-Coordinated Pooling:** Managed by the Logic Core Die (LCD) to unify all cache tiles into a coherent, low-latency pool with automatic fault isolation. 
*SCIT* is an open-source, next-generation 3D packaging, memory hierarchy, and chiplet interconnect architecture suite (**EMIB + X3D + M3D + Fan-Out RDL + LPDDR/GDDR + IGZO**).
Designed as modular *"Silicon LEGO"* for processors, discrete GPUs, consoles, and hyperscale server racks, SCIT delivers the *Monolithic Die Effect* inside a fully modular chiplet package. By utilizing only *75% of the substrate footprint* for core compute and memory stacks—leaving *25% of the perimeter* for structural stiffeners, decoupling capacitors, and modular shoreline I/O—SCIT shatters the *Memory Wall* and eliminates exorbitant HBM costs across every market tier.
 
## 1. Core Architectural Pillars

### 1.1. Coaxially Shielded TSV Islands & Backside Power Delivery
- **TSV Islands (Keep-Out Zone Isolation):** Rather than scattering Through-Silicon Vias across active logic areas—which induces thermal-mechanical stress—all vertical interconnects are grouped into dedicated TSV Islands surrounded by protective guard rings.
- **Coaxial Faraday Cage Shielding:** Inside every TSV island, central Power TSVs (delivering clean current from the bottom substrate) and Thermal TSVs (vertical copper heat pipes) are enclosed by a dense perimeter ring of grounded Ground TSVs (Faraday Cage). This completely isolates outer high-frequency Signal TSVs from power switching noise (`di/dt`) and electromagnetic crosstalk.
- **5–10% Hardware Redundancy:** Each island incorporates spare TSV lanes dynamically remapped by the local LCD upon long-term degradation.

### 1.2. Unified MCD (Memory Control Die — 50/50 Split & Monolithic Die Effect)
- **50% Controller / 50% PHY Architecture:** A single dedicated silicon die split symmetrically: 50% Memory Controller Logic (command queues, ECC, layer rotation, address mapping) and 50% Physical Layer (PHY) transceivers, connected across its entire footprint to the substrate via Full-Die TSVs.
- **Boundary Clock Generator (Zero Clock Skew):** The master Clock Generator / PLL sits precisely on the 50/50 geometric boundary between the Controller and PHY halves, ensuring identical physical trace lengths to both sides with zero clock skew.
- **Boot-Time 1:1 Native Clock Lock (No Intermediate Bus Clock):** SCIT eliminates separate memory bus clock domains and asynchronous FIFO resynchronization buffers. Upon cold boot, the MCD locks 1:1 to the native frequency of the attached memory, recreating the Monolithic Die Effect (ultra-low latency and linear throughput) inside a chiplet design.
- **Adaptive 4-DIMM Clock Boost & Dual-Stage CUDIMM Conditioning:** When four external memory modules (2DPC) are detected at boot, the boundary clock generator automatically boosts drive strength and clock headroom. Paired with CUDIMM modules, this creates a Dual-Stage Clocking pipeline (`MCD Boundary Clock → On-DIMM CKD`), sustaining extreme frequencies across all four slots.
- **Symmetrical Dual MCD Scaling:** Flagship GPUs, workstations, and AI accelerators utilize Left + Right MCDs, supporting up to 32 optional multi-layer memory stacks (16 per wing) without requiring external VRAM chips on the PCB.

### 1.3. Autonomous LCD (Logic Core Die), Brocken Control Loop & Tiled M3D L4 Cache
- **Autonomous Substrate Control:** Each LCD acts as the dedicated local supervisor for its own host substrate—independently managing thermal telemetry, **Brocken Curve** guardrails, **Brocken Boost** limits, **Brocken Optimizer** per-zone undervolting, silicon-lottery balancing, L4 refresh cycles, TSV redundancy remapping, and local memory allocation—while coordinating globally with neighboring substrates over SCIT-Link.
- **Brocken Curve → Brocken Boost → Brocken Optimizer:**
  - *Brocken Curve* sets the hard V/F boundary envelope.
  - *Brocken Boost* dynamically scales frequency and voltage within that envelope.
  - *Brocken Optimizer* continuously verifies stability (ECC/error counters and telemetry), undervolts chiplets and memory stacks independently, shifts work away from weaker silicon zones, and rolls back to a verified V/F step upon any instability.
- **Top-Tier Placement for Direct Cooling:** Positioned on the upper tier directly alongside the compute chiplets under the primary heatsink/coldplate, the LCD maintains ultra-low routing latency (*15–30 ns*) while keeping heat away from lower memory stacks.
- **Tiled Universal L4 Cache (Chiplet Memory Approach — 4 or 16 Layers at 10 nm):** Instead of a single monolithic cache layer, *M3D IGZO 1T-SRAM / eDRAM* is split into modular **multi-stack clusters** interconnected horizontally via **Fan-Out RDL** (4 layers for consumer/console builds, up to 16 layers for workstation/server builds). This improves yield, enables flexible capacity scaling, and lets the LCD run localized *Hidden Bank Refresh* and *Temperature-Adaptive Refresh* with zero stall overhead.

### 1.4. M3D IGZO Memory & 6xDRPAM3 Signaling (Cost-Effective HBM Alternative)
- **Vertical M3D IGZO LPDDR5T / M3D GDDR Stacks:** Mass-produced memory dies are stacked optionally from *8 to 16 layers high* (128-bit to 256-bit per layer = *1024-bit to 4096-bit per stack*) and bonded directly to the MCD TSV islands, eliminating expensive PCB VRAM traces.
- **6xDRPAM3 Vertical Signaling (9 bits/clock):** Leveraging the ultra-short vertical path (tens of micrometers) and Faraday-shielded isolation of M3D TSV islands, the MCD PHY transmits *6 time-interleaved PAM3 symbols per base clock cycle* (`6 × 1.5 bits = 9 bits/clock`).
- **Dual-Frequency Operating Profiles (Cool & Fast):**
  - *Base / Eco Mode (1.6 GHz):* Delivers *14.4 Gbps per pin* with minimal switching power (`di/dt`) and ultra-low thermal output.
  - *Turbo / OC Mode (2.4 GHz):* Scales pin rate to *21.6 Gbps per pin* while remaining well within the thermal envelope of vertical Thermal TSVs.
- **Modular Scaling from Entry GPU to Hyperscale AI:** Even a single 8-layer M3D stack (1024-bit bus) on an entry-level GPU outperforms traditional 512-bit GDDR7 flagships (1.79 TB/s), while 16 full stacks across Dual MCDs (65,536-bit aggregate bus) reach *117.96 TB/s (Base)* to *176.95 TB/s (Turbo)*.

### 1.5. Modular Shoreline I/O & Dedicated CPU-to-GPU IOD
- **25% Substrate Perimeter Allocation:** The outer 25% of the substrate provides mechanical rigidity (stiffener rings), power decoupling, and clean routing for edge-mounted interface chiplets.
- **Dedicated CPU-to-GPU Interconnect IOD:** Edge-mounted I/O Die providing direct high-bandwidth *xGMI, NVLink, or UALink* lanes between the CPU and discrete GPU (as well as multi-GPU bridges), eliminating PCIe bottlenecks and enabling low-latency coherent memory sharing over SCIT-Link.
- **Standard Desktop/Console I/O:** Consumer packages swap in compact *PCIe 5.0/6.0* shoreline chiplets using the exact same base substrate topology.

## 2. Detailed Package Topology & Floorplan (v2.9)

### 2.1. Full SCIT Substrate Floorplan (75% Active Core / 25% Perimeter)
+===================================================================================+
|               SUBSTRATE PERIMETER (25% Area: Stiffener Ring & Decaps)             |
|  +-----------------------------------------------------------------------------+  |
|  | [Shoreline I/O: PCIe 6.0]        [Dedicated IOD: xGMI / NVLink / UALink]    |  |
|  +-----------------------------------------------------------------------------+  |
|  |                                                                             |  |
|  |   +-------------------------+   +-------------------+   +---------------+   |  |
|  |   |     LEFT MCD (50/50)    |   |  TOP-TIER LOGIC   |   |  RIGHT MCD    |   |  |
|  |   |  +-------------------+  |   |                   |   |   (50/50)     |   |  |
|  |   |  | Up to 16× M3D IGZO|  |   | [Compute / GCDs]  |   | +-----------+ |   |  |
|  |   |  | Memory Stacks     |  |   |  (Over Tiled L4:  |   | | Up to 16× | |   |  |
|  |   |  | (6xDRPAM3)        |  |   |  M3D 1T-SRAM/eDRAM|   | | M3D Stacks| |   |  |
|  |   |  |                   |  |   |  + Fan-Out RDL)   |   | | (Optional)| |   |  |
|  |   |  | [Faraday TSV      |  |   |                   |   | |           | |   |  |
|  |   |  |  Islands +        |  |   | [Autonomous LCD]  |   | | [Faraday  | |   |  |
|  |   |  |  Thermal Pipes]   |  |   | (Brocken Curve +  |   | |  TSVs]    | |   |  |
|  |   |  +-------------------+  |   | Optimizer + Link) |   | +-----------+ |   |  |
|  |   +-------------------------+   +-------------------+   +---------------+   |  |
|  |                                                                             |  |
|  |                    <--- 75% Active Silicon & M3D Zone --->                  |  |
|  +-----------------------------------------------------------------------------+  |
+===================================================================================+

### 2.2. Unified MCD Internal Floorplan (50/50 Split)
+-------------------------------------------------------------------+
|               MCD (Memory Control Die) — Single Die               |
+---------------------------------+---------------------------------+
|   50% Memory Controller Logic   |        50% PHY Interface        |
| (Queues, ECC, Address Mapping)  | (Full-Die TSVs / 6xDRPAM3 PHY)  |
+---------------------------------O---------------------------------+
        ^                         ^                        |
        | (To LCD & Cores)        |                        v (To TSV Islands)
                        [Boundary Clock Gen]
                (1.6 GHz Base / 2.4 GHz Turbo Lock)

## 3. SCIT Suite Product Configurations (v2.9)
*Bandwidth calculations below reflect **6xDRPAM3** vertical signaling (9 bits/clock) at **1.6 GHz Base (14.4 Gbps/pin)** and **2.4 GHz Turbo (21.6 Gbps/pin)**.*

| System Class | Compute & Top-Tier Layout | MCD & Optional Tiled L4 Cache | Main Memory & Bus Width | Peak Bandwidth (Base / Turbo) & Use Case |
| --- | --- | --- | --- | --- |
| SCIT Desktop | Compute Chiplets + Autonomous LCD + PCIe 5.0/6.0 | Single MCD (50/50) + Tiled 4-Layer 10nm 1T-SRAM / eDRAM (Fan-Out RDL) | M3D LPDDR5T or 4× CUDIMM DDR5 (1:1 Lock + 4-DIMM Boost) | 15–30 ns latency, Monolithic Die Effect, high-clock gaming |
| SCIT Console APU (Gen 6 Ref) | 2× CCD (8-Core Zen 6) + 2× GCD (96 CU RDNA) + AI Frame-Gen + LCD | Single MCD (50/50) + Tiled 4-Layer 10nm 1T-SRAM (CPU Cache) | Dual-Pool: 2048-bit M3D GDDR (GPU) + External 256-bit GDDR (CPU) | 3.69 TB/s (Base) / 5.53 TB/s (Turbo); isolated CPU/GPU buses for 4K/8K Path Tracing |
| SCIT Entry GPU (xx60 Class) | Graphic/SM Chiplet + AI Frame-Gen + LCD + PCIe 5.0/6.0 | Single MCD + Tiled 4-Layer 10nm L4 Cache | 1× M3D Stack (8-Hi × 128-bit × 1.5 GB = 12 GB, 1024-bit bus) | 1.84 TB/s (Base) / 2.76 TB/s (Turbo) — surpasses 512-bit GDDR7 flagships with zero PCB VRAM |
| SCIT Flagship GPU (xx90 Class) | Multi-GCD / SM Chiplets + AI Frame-Gen + LCD + Dedicated IOD | Dual MCD (Left & Right) + Tiled 8-to-16 Layer 10nm L4 Cache | 2× M3D Stacks (16-Hi × 256-bit = 48–64 GB, 4096-bit bus) | 7.37 TB/s (Base) / 11.06 TB/s (Turbo) — 4×–6× faster than traditional 512-bit flagships |
| SCIT Workstation | Compute + GCD/SM Chiplets + LCD + Dedicated CPU↔GPU IOD | Dual MCD (16 × 4096-bit) + Tiled 16-Layer 10nm 1T-SRAM / eDRAM | 1–2 TB VRAM (16 stacks × 16 layers × 4–8 GB LPDDR5T, 65,536-bit) | 117.96 TB/s (Base) / 176.95 TB/s (Turbo); Dual-SCIT bridge runs 1T+ models in native FP16 locally |
| SCIT AI / Server | 9 Chiplets × 128 SM (1,152 SM) + LCD + IOD (xGMI / NVLink / UALink) | Dual MCD (16 × 4096-bit) + Tiled 16-Layer 10nm 1T-SRAM / eDRAM | 1–4 TB VRAM (16 stacks × 16 layers × 256-bit, 65,536-bit) | 117.96–176.95 TB/s per chip; 8×SCIT rack node reaches 943.7–1,415.6 TB/s (1.41 PB/s) |
| AI eXtreme Server (SCIT-C) | 2× R102 (800 mm², 202 SM each = 404 SM) + LCD | Dual MCD (50/50) + 128 GB M3D 1T-SRAM L4 (InFO-oS) | 16× M3D LPDDR5X stacks (16×8 GB = 2 TB, 16,384-bit) | PAM3 + QDR (~52–58 TB/s peak); 100B LLM inference & KV-cache |
## 4.1. Hardware Command Set

| Command / Packet | Priority | Trigger & Hardware Behavior |
| --- | --- | --- |
| `HI_IAM_LCD_Nx` | High | Hot-Plug Initialization Handshake: Broadcast by a newly inserted/booted substrate's LCD (e.g., `HI_IAM_LCD_N5`) after passing self-test. Neighboring nodes lift port fences, return `WELCOME_ACK`, and sync the global memory map. |
| `WELCOME_ACK` | High | Cluster Admission & Map Sync: Sent by active LCD nodes in response to `HI_IAM_LCD_Nx`, transferring active address tables, thermal baselines, and free-pool coordinates. |
| `HEARTBEAT_FREE` | Normal | Periodic Liveness & Capacity Beacon: Reports active substrate status alongside real-time free memory capacity in `1T-SRAM` and `M3D LPDDR5T` to guide dynamic backup allocation. |
| `TEMP_XX_MEMORY_TEMP_YY` | Normal | 1,000-Cycle Hardware Telemetry: Broadcast every 1,000 clock cycles (e.g., `TEMP_57_MEMORY_TEMP_75`), reporting logic die and M3D memory stack temperatures separately to adjust LCD refresh rates, *Brocken Optimizer* UV steps, and schedule tasks on cooler nodes. |
| `CRITICAL_THERMAL_WARN` | Critical | Pre-Throttle Evacuation Trigger: Issued when die temp exceeds 85°C or M3D stack temp exceeds 90°C (e.g., `TEMP_88_MEMORY_TEMP_95`), halting new task dispatch to the hot substrate, rolling back *Brocken Optimizer/Boost*, and triggering immediate state migration. |
| `PUSH_BACKUP` | Background | Dynamic Free-Pool Replication: Mirrors critical compute state blocks into the free memory of the coolest, least-loaded neighbor(s) identified via `HEARTBEAT_FREE`. |
| `DROP_BACKUP` | Normal | Zero-Overhead Garbage Collection: Issued immediately upon task commit (`COMMIT_ACK`), instructing backup nodes to invalidate mirrored state blocks and reclaim free pool capacity. |
| `COMMIT_ACK` | High | Execution Verification Signal: Confirms successful completion and write-back of a distributed compute block across the coherent SCIT-Link mesh. |

## Repository Contents
- `README.md` — Full SCIT Architecture Specification (v2.9).
- `LICENSE` — Creative Commons Attribution 4.0 International (CC BY 4.0).
- `Mems/` — Hardware & silicon memes (Ukrainian community edition).

## Author & License
Designed and maintained by **MINIE-NGENER11** (Ukraine).
Copyright © 2026 **MINIE-NGENER11**. Licensed under **CC BY 4.0** — Attribution required.
