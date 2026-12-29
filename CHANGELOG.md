# AnadoLogic 10/100/1000 Ethernet MAC release notes

## 1.0.0 · 29 December 2026

The first commercial release includes the VHDL-93 full-duplex MAC, a native frame interface, compact and extended AXI4-Lite profiles, PHY management and the RGMII adapter. Packet data uses 32-bit AXI4-Stream.

### Validation scope

* AX7101 Ethernet4 passed the GMII/MII sweeps and extended wake, VLAN, IRQ and PAUSE checks. AXKU3 passed the RGMII sweeps and physical cable recovery. The [board report](reports/validation.md) records 87,300 checked sweep replies per board.
* [Simulation](reports/verification.md) covers the portable MAC, board-specific RGMII logic and load generator. The [CDC review](reports/cdc.md) covers the three named routed designs under their stated clock assumptions.
* AXKU3 checked 498,688,591 frames in local PHY loopback. Five of seven direct-PC trials recorded receive shortfalls. See the [traffic report](reports/line_rate.md) for individual results.

### Limitations

* No guarantee of lossless sustained throughput over copper. The reported line-rate loopback runs cover the native AXKU3 configuration. Extended services and Ethernet4 have separate functional coverage.
* Only Ethernet4 has passing AX7101 cable results. Match the tested AXKU3 carrier, PHY delays, supply and RX clock pin before programming. Recheck timing and clock crossings on each new target.
* Half duplex, jumbo frames, DMA, a software network stack and UDP/TCP offload are outside this release.

[Datasheet](docs/anl_ethernet_10_100_1000_datasheet.pdf) · [Bench photographs](README.md#validation-hardware) · [Reproduction](reports/reproduction.md) · [Documentation notice](NOTICE.md)
