# SystolicStream-180
### A compact host interface for an existing 2 × 2 systolic accelerator

![Conceptual architecture](docs/assets/architecture.svg)

*Fig. 1. The wrapper changes the host interface while preserving the original 2 × 2 arithmetic core.*

**SystolicStream-180** (original lab project: SystolicLink-180) is an academic digital VLSI project that wraps a previously verified systolic compute core with a compact host interface. The underlying arithmetic core is preserved; the project focuses on reducing external signal count, delivering a more manageable integration boundary, and validating the result through a 180 nm lab implementation.

![Signal interface comparison](docs/assets/interface-comparison.svg)

*Fig. 2. Logical signal widths at the core boundary, plotted on the same scale.*

The interface reduces **170 external signal bits to 29**, an **82.94% reduction**. This is a comparison of logical core signal widths, not packaged-chip pins or physical pad counts. A serialized interface trades off host-side transfer bandwidth for a smaller interface; it does not claim faster arithmetic.

## Physical implementation

![SystolicLink-180 final routed core in Cadence Innovus](docs/assets/innovus-core.png)

*Fig. 3. Final routed core in Cadence Innovus, cropped from the actual lab screenshot. The smaller logical interface is visible at the core boundary.*

[Alternative rendered footprint from the final GDSII export](docs/assets/placement-density.svg) (flattened overview, no editable layout geometry).

A core-level RTL-to-GDSII exercise was completed using the SCL180 laboratory environment at a nominal **50 MHz** target. It covered functional validation, synthesis, formal equivalence, floorplanning, placement, clock-tree synthesis, routing and core layout export.

| Reported result | Outcome |
|---|---:|
| RTL integration regression | **522 matrices / 8,352 checked output bytes** |
| Boundary-condition regression | **22 completed matrices / 20 reset aborts / 640 held cycles** |
| Routed logical equivalence | **Two comparisons passed** |
| Post-route setup slack | **+7.537 ns** |
| Post-route hold slack | **+0.001 ns** |
| Timing violations in final configured views | **0** |
| Innovus core connectivity, DRC and antenna checks | **0 reported violations** |

Explore the [verification and interpretation notes](docs/verification.md) for the scope of these results.

## Project status

The routed core and corresponding logic were verified at the educational lab milestone. The reported timing is based on the configured lab RC model and analysis views, and the hold margin is very small. Approved foundry extraction, independent foundry-rule checks, layout-versus-schematic verification, metal-density/fill closure, full-chip integration and final tapeout signoff remain outside this completed milestone.

This repository is a **project showcase**, not an implementation release. RTL, testbenches, process libraries, physical databases, raw GDSII, tool scripts and replication instructions are intentionally excluded. The preserved original compute project and this wrapper project remain separate.

## Project pictures

![Hold repair](docs/showcase/hold-repair.png)

Worst hold slack across four reported milestones: −258, +2, −384 and +1 ps. Source: Dec 25 SCL180 lab post-CTS/post-route timing and repair summaries; final value in public docs/verification.md. No new run.

![Matrix record](docs/showcase/matrix-record.png)

Sixteen checked output bytes per matrix across 522 completed matrices. Source: Published docs/verification.md; diagram denotes record size only. No internal protocol or payload is disclosed.
