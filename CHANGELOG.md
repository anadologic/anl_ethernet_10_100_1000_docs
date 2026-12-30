# AnadoLogic 10/100/1000 Ethernet MAC release notes

## 1.0.1 · 30 December 2026

This release corrects two status flags in the extended profile, adds two Vivado IP Catalog packages and strengthens the tests. Register maps, defaults and packet handling are unchanged.

### Corrected MDIO result flags

The read-valid flag at 48 and the error flag at 4C in the [extended profile](docs/axil.md#extended-profile) clear when software reads them. In v1.0.0, a read that landed in the same clock cycle as the end of an MDIO transfer returned the old value and cleared the new flag. Software that polls either register could therefore miss a result or an error. The flag now stays set until a read has returned it.

The correction affects designs that use the extended profile with `C_MDIO` enabled, which is the default. Rebuild them with this release. The native MAC, the compact profile and the board examples were not affected.

### Added

* **Vivado IP Catalog.** The compact and extended wrappers are supplied as packaged IP with a configuration dialog, bus interfaces and their own clock-crossing constraints. Both were placed and routed in nine AMD families. See the [package checks](reports/ip_catalog.md).
* **Simulation in Vivado.** A new script runs the full regression, the AXKU3 benches and the load bench in Vivado XSim 2023.2. The results match QuestaSim.
* **Stronger tests.** 170 copies of the RTL each received one deliberate fault. The v1.0.0 regression rejected 85 of them. The new checks reject 168, and the other two cannot change the function of the MAC. The MDIO flags were the only defect these checks found. See the [verification report](reports/verification.md#injected-rtl-faults).
* **Paths.** The Vivado scripts now accept folder names that contain spaces.
* **License.** Individuals can now purchase the IP as well as organizations. The text states that projects, products, units, sites and locations are unlimited and that redistribution, resale and sharing are prohibited. It adds a limitation of liability and governing law. The [license](LICENSE) is published with the public documentation so it can be read before purchase.

### Compatibility

Nine ports of the compact wrapper are now declared as `std_logic_vector` in place of an equivalent subtype. Existing instantiations compile unchanged. The corrected logic is not part of any board image. A rebuild of the AX7101 Ethernet4 image from the v1.0.1 sources produced the same FPGA configuration data, and the VHDL of the AXKU3 images is unchanged. The measurements therefore apply to this release.

On Artix-7 fabric at speed grade -1, run the extended profile with an application clock of 90 MHz or less. This limit also applies to v1.0.0. It was measured for the first time with the [IP Catalog checks](reports/ip_catalog.md).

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
