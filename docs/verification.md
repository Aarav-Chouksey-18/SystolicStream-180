# Verification and implementation results

The results summarized here come from the completed laboratory run of SystolicLink-180. They describe an educational core implementation, not a fabricated or qualified product.

## Measured functional and logical evidence

| Check | Observed outcome |
|---|---|
| Main RTL regression | 522 matrices, 8,352 checked output bytes; independent arithmetic and original-core comparison matched |
| Boundary regression | 22 completed matrices; 20 reset-abort cases; 640 sleep/backpressure hold cycles |
| Initial logic equivalence | Two stages passed with no reported non-equivalent, aborted or uncompared points |
| Final routed logic equivalence | 1,004 and 1,036 equivalent comparison points across the two reported stages; zero non-equivalent, aborted or uncompared points |

These results establish the reported tested behaviors and the configured formal comparison chain. They do not independently certify every possible environment or the silicon implementation.

## Physical implementation

| Metric | Final reported value |
|---|---:|
| Nominal clock target | 50 MHz |
| Setup worst negative slack | +7.537 ns |
| Hold worst negative slack | +0.001 ns |
| Total negative slack | 0.000 ns in both views |
| Violating timing paths | 0 in both views |
| Reported capacitance, transition, fanout, length violations | 0 |
| Core connectivity violations | 0 |
| Innovus geometry-rule violations | 0 |
| Innovus process-antenna violations | 0 |

The final routed core was exported to GDSII and its routed netlist passed the reported formal checks. The main overview is a cropped actual Innovus screenshot; an alternative footprint was rendered from the final Innovus GDS export. Neither is a physical density-rule or congestion report, and neither provides editable geometry.

## Important limitations

- Timing uses the configured laboratory-level parasitic model and analysis views rather than foundry-qualified extracted signoff data. The final +0.001 ns hold slack is a narrow margin, not a signoff guardband.
- The physical-rule and antenna checks are the implementation tool's core checks; they are not independent foundry-qualified DRC, antenna or LVS.
- Full-chip I/O and package integration, foundry density/fill, independent extraction and final signoff remain open. No fabricated hardware, measured silicon performance or manufacturing readiness is claimed.
- The 170-to-29 comparison is for logical external signal bits. It is not a claim of fewer physical pads or smaller die area. The original compute architecture is preserved; the improvement is at the host interface.

This overview omits raw implementation data, proprietary process material and reproduction instructions.
