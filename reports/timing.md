# Timing and clocking

Vivado 2023.2 implemented the AX7101 Ethernet4 managed fixture for the XC7A100T-2FGG484. The design has no unconstrained internal endpoints, no failing setup or hold endpoints and +0.264 ns worst pulse-width slack.

| Path | Setup slack | Hold slack |
| --- | ---: | ---: |
| All routed paths | +0.624 ns | +0.048 ns |
| RXD, RX_DV, RX_ER | +0.669 ns | +0.537 ns |
| GMII TXD and TX_EN | +1.167 ns | +3.332 ns |
| MII TXD and TX_EN | +14.140 ns | +3.538 ns |

## Board assumptions

A differential 200 MHz source feeds the clock generator. The application runs at 100 MHz. A 125 MHz output supplies gigabit TX, and a 200 MHz reference calibrates fixed delays. E4 uses Y18 for RXC, U16 for MII TXC and P20 for forwarded GTX. All E4 receive signals are in bank 14. A regional clock buffer and 20 fixed delay taps per receive data or control pin support edge-aligned capture.

The external receive window is 0.400 through 5.600 ns relative to RXC, including a 0.1 ns trace-skew allowance. The GMII TX check includes 0.2 ns assumed skew relative to the forwarded clock. MII output timing uses the faster 25 MHz case. These values depend on the PHY, board routing, I/O placement and clock network. Recalculate them for a new carrier.

## Findings to review when integrating

* The board routes the slow MII TX clock to a general-purpose pin. Only that input uses a non-dedicated route. Vivado reports PLCK-12. Its delay stays in the MII timing analysis.
* Six CDC-11 findings identify reset fan-out to separate monitoring and configuration reset synchronizers. Two CDC-13 findings identify the complementary clock-select inputs of the global mux. The link manager holds the datapath inactive across a speed change. Review these structures when changing reset or clock logic.
* Gray transfers have point-to-point delay and skew constraints. Configuration uses a held snapshot and separate acknowledgments from the media domains. The forwarded clock itself is an output reference. MDIO has explicit input and output path bounds.
* The debug implementation also reports LUT equation and unused-route warnings. Static timing closure does not replace an integration-specific CDC review or a board-level timing characterization.

## AXKU3 RGMII timing

Vivado 2023.2 implemented the native RGMII fixture on an XCKU3P-FFVB676-2-E. All 7,701 routable nets were fully routed with zero routing errors. Worst setup, hold and pulse-width slacks were **+0.108 ns, +0.005 ns and +0.333 ns** respectively. The minimum reported bus-skew slack was +3.194 ns. The limiting hold path runs between bits 1 and 31 of the internal TX CRC register. The limiting setup path launches TXD[0] at 1 Gb/s. Each entry below is the worst slack in ns across four data pins and one control pin.

| Path | Rising setup | Falling setup | Rising hold | Falling hold |
| --- | ---: | ---: | ---: | ---: |
| RX capture at 125 MHz | 0.192 | 0.191 | 0.700 | 0.690 |
| TX launch at 125 MHz | 0.108 | 0.128 | 0.198 | 0.183 |
| TX launch at 25 MHz | 0.137 | 0.157 | 0.198 | 0.183 |
| TX launch at 2.5 MHz | 0.137 | 0.157 | 0.198 | 0.183 |

The RX model uses an 8 ns period, a 1.1–2.9 ns transition window at each clock edge and 850 ps of calibrated delay on each data and control input. TXC is forwarded in phase. The TX budget assumes 2 ns of internal PHY delay and allows ±0.8 ns of FPGA data-to-clock skew. These are implementation assumptions. The physical packet test does not measure analog margins.

There were no unclocked registers or unconstrained internal endpoints. Three timing checks need interpretation. TXC is a forwarded clock reference. The input of the final TX mux carries both slow clock choices. MDIO uses explicit 18 ns datapath bounds in both directions and appears as a partial input delay. These are separate from the DDR data and control checks.

Five critical CDC-13 entries refer to the select pins of two BUFGCTRL clock muxes. One path appears under two clocks. All source clocks run continuously. The manager disables the datapath during the change and waits for a consistent PHY report and matching RX clock. No waiver was applied. Review the clock switches and PHY delay assumptions for each integration.

## Post-route review

The [CDC report](cdc.md) covers the routed Ethernet4 and both AXKU3 examples. It lists each finding by rule, the rationale for accepting it in this fixture and the conditions for repeating the review. No CDC waiver was applied.
