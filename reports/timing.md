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

The numbers apply to the E4 GMII/MII fixture. RGMII requires separate DDR, clock-skew and I/O timing checks on AXKU3.
