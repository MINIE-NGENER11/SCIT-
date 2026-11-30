
SCIT Architecture Specification (v2.4)



SCIT is an open-source, next-generation 3D packaging, memory hierarchy, and chiplet interconnect architecture suite (EMIB + X3D + HBM + LPDDR). Engineered to deliver the Monolithic Die Effect inside a fully modular chiplet package, SCIT eliminates the memory wall and exorbitant HBM costs across desktop processors, next-gen gaming consoles, discrete GPUs, workstations, and hyperscale AI data center clusters.

1. Core Architectural Pillars


1.1. Coaxially Shielded TSV Islands & Backside Power Delivery

• TSV Islands (Keep-Out Zone Isolation): Rather than scattering Through-Silicon Vias across active logic areas—which induces thermal-mechanical stress—all vertical interconnects are grouped into dedicated TSV Islands surrounded by protective guard rings.
• Coaxial Faraday Cage Shielding: Inside every TSV island, central Power TSVs (delivering clean current from the bottom substrate) and Thermal TSVs (vertical copper heat pipes) are enclosed by a dense perimeter ring of grounded Ground TSVs (Faraday Cage). This completely isolates outer high-frequency Signal TSVs from power switching noise (di/dt) and electromagnetic crosstalk.
• 5–10% Hardware Redundancy: Each island incorporates spare TSV lanes dynamically remapped by the LCD upon long-term degradation.

1.2. Unified MCD (Memory Control Die — 50/50 Split & Monolithic Die Effect)

• 50% Controller / 50% PHY Architecture: A single dedicated silicon die split symmetrically: 50% Memory Controller Logic (command queues, ECC, layer rotation, address mapping) and 50% Physical Layer (PHY) transceivers, connected across its entire footprint to the substrate via Full-Die TSVs.
• Boundary Clock Generator (Zero Clock Skew): The master Clock Generator / PLL sits precisely on the 50/50 geometric boundary between the Controller and PHY halves, ensuring identical physical trace lengths to both sides with zero clock skew.
• Boot-Time 1:1 Native Clock Lock (No Intermediate Bus Clock): SCIT eliminates separate memory bus clock domains and asynchronous FIFO resynchronization buffers. Upon cold boot, the MCD locks 1:1 to the native frequency of the attached memory, recreating the Monolithic Die Effect (ultra-low latency and linear throughput) inside a chiplet design.
• Adaptive 4-DIMM Clock Boost & Dual-Stage CUDIMM Conditioning: When four external memory modules (2DPC) are detected at boot, the boundary clock generator automatically boosts drive strength and clock headroom. Paired with CUDIMM modules, this creates a Dual-Stage Clocking pipeline (MCD Boundary Clock → On-DIMM CKD), sustaining extreme frequencies across all four slots.
• Symmetrical Dual MCD Scaling: Flagship GPUs, workstations, and AI accelerators utilize Left + Right MCDs, supporting up to 32 multi-layer memory stacks (16 per wing) without requiring external VRAM chips on the PCB.

1.3. LCD (Logic Core Die) & Universal Multi-Layer L4 Cache

• Top-Tier Placement for Direct Cooling: Positioned on the upper tier directly alongside the compute chiplets under the primary heatsink/coldplate, the LCD maintains ultra-low routing latency (15–30 ns) while keeping heat away from lower memory stacks.
• Universal L4 Cache (4 or 16 Layers at 10 nm): Stacked directly beneath the compute chiplets on a mature, low-leakage 10 nm node. Because the LCD handles Hidden Bank Refresh and Temperature-Adaptive Refresh (scaling refresh intervals based on real-time thermal telemetry), the package natively supports both 1T-SRAM and ultra-dense eDRAM with zero stall overhead.

1.4. M3D Memory (Cost-Effective HBM3E/HBM4 Alternative)

• Vertical M3D LPDDR5T / M3D GDDR Stacks: Mass-produced memory dies are stacked up to 16 layers high (256-bit per layer = 4096-bit per stack) and bonded directly to the MCD TSV islands.
• Dual-Layer Interleaving & Full-Stack Modes: Consumer/console builds use Dual-Layer PHY interleaving to minimize capacitive load and power draw, while AI/server builds unlock full 4096-bit per-stack access (16 stacks × 4096-bit = 65,536-bit across Dual MCDs) for 78.64 TB/s bandwidth at 9600 MT/s.

1.5. Modular Shoreline I/O

• Edge-mounted interface chiplets on the package perimeter adapt the same base architecture to any market: PCIe 5.0/6.0 for desktop/console or high-speed coherent fabrics (UALink, NVLink, xGMI) for multi-GPU bridges and server racks.

2. Detailed Package Topology & Floorplan (v2.4)


2.1. Vertical Cross-Section

Показати код
Завантажити діаграму у форматі SVG

2.2. Unified MCD Internal Floorplan (50/50 Split)

text
+-------------------------------------------------------------------+

|               MCD (Memory Control Die) — Single Die               |
+---------------------------------+---------------------------------+

|   50% Memory Controller Logic   |        50% PHY Interface        |
| (Queues, ECC, Address Mapping)  |  (Full-Die TSVs / 4-DIMM Boost) |
+---------------------------------O---------------------------------+
        ^                         ^                        |

        | (To LCD & Cores)        |                        v (To TSV Islands)
                        [Boundary Clock Gen]
                    (1:1 Native Memory Lock / CKD)
Будьте обачні, використовуючи код.

3. SCIT Suite Product Configurations (v2.4)


System Class	Compute & Top-Tier Layout	MCD & L4 Cache Spec	Main Memory & Bus Width	Peak Bandwidth & Target Use Case
SCIT Desktop	Compute Chiplets + LCD + PCIe 5.0/6.0	Single MCD (50/50) + 4-Layer 10nm 1T-SRAM / eDRAM	M3D LPDDR5T or 4× CUDIMM DDR5 (1:1 Clock Lock + 4-DIMM Boost)	15–30 ns latency, Monolithic Die Effect, high-clock gaming & productivity
SCIT Console APU (Gen 6 Reference)	2× CCD (8-Core Zen 6) + 2× GCD (48 CU RDNA 4 = 96 CU) + AI FSR/PSSR Frame-Gen Die + LCD	Single MCD (50/50) + 4-Layer 10nm 1T-SRAM (CPU Cache)	Dual-Pool: 2048-bit M3D GDDR (GCDs) + External 256-bit GDDR (CPU)	Complete CPU/GPU bus isolation, dedicated hardware upscaling/Frame-Gen for 4K/8K Path Tracing
SCIT Discrete GPU	Graphic/SM Chiplets + AI Frame-Gen + LCD + PCIe / NVLink	Dual MCD (Left & Right) + 16-Layer 10nm 1T-SRAM / eDRAM	Up to 32 M3D Memory Stacks (1–4 TB VRAM)	65,536-bit aggregate bus, zero external VRAM chips required on GPU PCB
SCIT Workstation	Compute + GCD/SM Chiplets + LCD + NVLink / UALink	Dual MCD (16 × 4096-bit) + 16-Layer (10 nm) 1T-SRAM / eDRAM	1–2 TB VRAM (16 stacks × 16 layers × 4–8 GB LPDDR5T)	78.64 TB/s; Dual-SCIT bridge (2–4 TB VRAM) runs 1T-parameter models in native FP16 locally
SCIT AI / Server	9 Chiplets × 128 SM (1,152 SM) + LCD + xGMI / NVLink / UALink	Dual MCD (16 × 4096-bit) + 16-Layer (10 nm) 1T-SRAM / eDRAM	1–4 TB VRAM (16 stacks × 16 layers × 256-bit)	78.64 TB/s per chip; 8×SCIT node (8–32 TB VRAM, 629 TB/s) for 4T FP16 inference & full fine-tuning


4. SCIT-Link Inter-Node Hardware Protocol (v2.4)

In multi-chip systems (such as an 8-node server cluster LCD_N1 — LCD_N8 or CPU+GPU coherent links), LCD controllers communicate directly over high-priority, preemptive lanes on xGMI / NVLink / UALink, creating a unified coherent memory pool and a self-healing hardware mesh:

4.1. Hardware Command Set


Command / Packet	Priority	Trigger & Hardware Behavior
HI_IAM_LCD_Nx	High	Hot-Plug Initialization Handshake: Broadcast by a newly inserted/booted chip (e.g., HI_IAM_LCD_N5) after passing self-test. Neighboring nodes lift port fences, return WELCOME_ACK, and sync the global memory map.
HEARTBEAT_FREE	Normal	Periodic Liveness & Capacity Beacon: Reports active node status alongside real-time free memory capacity in 1T-SRAM and M3D LPDDR5T to guide dynamic backup allocation.
TEMP_XX_MEMORY_TEMP_YY	Normal	1,000-Cycle Hardware Telemetry: Broadcast every 1,000 clock cycles (e.g., TEMP_57_MEMORY_TEMP_75), reporting die and memory stack temperatures separately to adjust LCD refresh rates and schedule tasks on cooler nodes.
PUSH_BACKUP	Background	Dynamic Free-Pool Replication: Mirrors critical compute state blocks into the free memory of the coolest, least-loaded neighbor(s) identified via HEARTBEAT_FREE.
DROP_BACKUP	Normal	Zero-Overhead Garbage Collection: Issued immediately upon task commit (COMMIT_ACK), instructing backup nodes to invalidate replica flags and release memory sectors in a single clock cycle.
I_MABYE_MERTVNM_BYDU_TEMP_88_MEMORY_TEMP_95	Critical (Preemptive)	Pre-Failure Thermal Evacuation Alert: Triggered when die temperature hits 88 °C or memory stacks hit 95 °C. The node halts new incoming tasks, dumps all active state blocks to cooler neighbors, and powers down compute cores into a safe thermal park state before hardware damage occurs.
LCD_Nx_DEAD	Emergency (Preemptive)	Instant Failover Broadcast: Fired directly across xGMI / NVLink / UALink (e.g., LCD_N1 → LCD_N8) if a node drops consecutive heartbeats. All surviving nodes immediately fence off the dead node's ports and promote its PUSH_BACKUP replicas to active status within nanoseconds.


4.2. Cluster Scaling & Data Center Impact (1 TB/Chip Baseline)

• Single AI / Workstation Card: 1 TB VRAM | 78.64 TB/s | 1,152 SM (~11.8 PFLOPS FP8 / 23.6 PFLOPS FP4) — runs 500B-parameter models in native FP16 on a single card.
• Dual-Card Workstation (NVLink / UALink): 2 TB VRAM | 157.28 TB/s — runs 1T-parameter models in native FP16 under a desk.
• 8-Node Server Chassis (8× SCIT): 8 TB VRAM | 629.12 TB/s | 9,216 SM — runs 4T-parameter models in native FP16 and performs full fine-tuning on 500B–600B models locally.
• Hyperscale Data Center (160 Racks / 10,240 Cards): 10.24 PB VRAM (up to 40.96 PB with 16 GB/layer dies) | 805 PB/s aggregate bandwidth | 120.8 EFLOPS FP8.

5. Changelog (v2.4)

• Added Unified MCD (50% Controller / 50% PHY): Integrated memory controller and PHY onto a single Full-Die TSV chiplet with a 50/50 Boundary Clock Generator, Boot-Time 1:1 Native Clock Lock (Monolithic Die Effect), Adaptive 4-DIMM Clock Boost, and Dual-Stage CUDIMM Conditioning.
• Added Symmetrical Dual MCD Architecture: Enabled support for up to 32 M3D memory stacks per package across discrete GPUs, workstations, and AI servers.
• Added Console Gen 6 Reference Spec: Documented the 2×CCD (Zen 6) + 2×GCD (RDNA 4, 96 CU) + Dedicated FSR/PSSR AI Frame-Gen Die configuration with dual-pool GDDR memory.
• Finalized SCIT-Link Protocol: Formalized 1,000-cycle telemetry (TEMP_XX_MEMORY_TEMP_YY), dynamic free-pool backup lifecycle (PUSH_BACKUP / DROP_BACKUP), pre-failure thermal evacuation (I_MABYE_MERTVNM_BYDU_TEMP_88_MEMORY_TEMP_95), hot-plug handshake (HI_IAM_LCD_Nx), and emergency failover (LCD_Nx_DEAD).

6. License & Attribution

This specification is open-source hardware documentation licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0).
• Permissions: You are free to share, copy, redistribute, adapt, and build upon the SCIT architecture for any purpose, including commercial silicon and system implementations.
• Attribution Requirement (BY): You must give appropriate credit to the original author, provide a link to this repository, and clearly indicate if any modifications were made to the specification.
