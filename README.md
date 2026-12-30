# AnadoLogic 10/100/1000 Ethernet MAC

**Full-duplex Ethernet with 32-bit AXI4-Stream frame ports, GMII/MII, an RGMII adapter and optional AXI4-Lite control**

`anl_ethernet_10_100_1000` · **Version 1.0.1** · 30 December 2026 · [Commercial license](LICENSE)

[**Open the datasheet (PDF)**](docs/anl_ethernet_10_100_1000_datasheet.pdf) · [Native interface](docs/native.md) · [AXI registers and interrupts](docs/axil.md) · [Board results](reports/validation.md) · [Release notes](CHANGELOG.md)

Connect packet processing logic to a 10, 100 or 1,000 Mb/s Ethernet PHY. The VHDL-93 MAC buffers whole frames, adds padding and FCS on transmit, and checks incoming frames before delivery. The extended profile detects magic packets even when the application stops draining its receive queue.

![Independent transmit and receive buffers connect FPGA logic to an external PHY. Wake detection precedes the receive FIFO.](docs/images/architecture.svg)

## Choose an interface

| | Native | Compact AXI4-Lite | Extended AXI4-Lite |
| --- | --- | --- | --- |
| Control | Direct signals | Register bank | Register bank with atomic configuration updates |
| Link management | External | Autonomous RTL8211EG | External link state with optional host MDIO and polling |
| Application packets | 32-bit TX and RX | Same streams | Same streams with RX VLAN metadata |
| Monitoring | Eight counters | Counters and IRQ | Saturating statistics, masked IRQ and wake output |
| Additional functions | Address filtering | Software filter settings | Magic and unicast wake, sleep gating, 802.3x PAUSE, 802.1Q tag detection |
| Vivado IP Catalog | No | Yes | Yes |
| Synthesized LUTs | 851 | 1,278 | 3,345 |
| Board tests | AXKU3 | Simulation only | AX7101 |

All three configurations use 8 KiB per direction by default. The core handles Ethernet frames at layer 2. IP, UDP and TCP processing can be added above its packet streams. Half-duplex collision handling, jumbo frames, DMA and transport offload are outside this build.

## What was tested?

The board tests ran on 29 December 2026 with v1.0.0. The corrected logic is not part of any board image. A rebuild of the AX7101 Ethernet4 image from the v1.0.1 sources produced the same FPGA configuration data, and the VHDL of the AXKU3 images is unchanged. The measurements therefore apply to this release.

| Board and interface | Status | Scope |
| --- | --- | --- |
| AX7101 Ethernet4 · GMII / MII | **Passed** | 87,300 compared replies across 1,000, 100 and 10 Mb/s, followed by 11 automatic-recovery replies. Zero recorded errors or drops in this run. |
| AX7101 Ethernet4 · Extended | **Passed** | Magic and unicast wake, IRQ and sleep, VLAN tag readback and PAUSE counter checks at all three speeds. |
| AXKU3 · Native RGMII | **Passed** | 87,300 replies at 1,000, 100 and 10 Mb/s, with zero recorded packet errors or capture drops. Verified 11 replies after automatic renegotiation and 11 after a physical reconnect. |
| AXKU3 · Sustained rate | **PHY loopback passed** | 498,688,591 frames checked in six 30-second trials and a five-minute gigabit run. The separate direct-PC test had receive shortfalls. See [results by size](reports/line_rate.md). |

## Validation hardware

| [AX7101 Ethernet4 · GMII/MII](reports/validation.md#ax7101-ethernet4-managed-image-20-passes) | [AXKU3 · RGMII](reports/validation.md#axku3-rgmii-at-three-speeds) |
| :---: | :---: |
| <a href="docs/images/ax7101-ethernet4.png"><img src="docs/images/ax7101-ethernet4.png" width="180" alt="AX7101 with a black cable in Ethernet4, the rightmost RJ45 jack next to the power connector."></a> | <a href="docs/images/axku3.png"><img src="docs/images/axku3.png" width="241" alt="AXKU3 carrier with the black RJ45 cable, JTAG ribbon, red UART cable and power lead connected."></a> |

Select a photograph for the full-resolution view or a board name for the measured results.

## Inspect the evidence

| Report | Contents |
| --- | --- |
| [Utilization](reports/utilization.md) | Artix-7 core synthesis and routed examples on Artix-7 and Kintex UltraScale+ |
| [CDC review](reports/cdc.md) | Disposition of critical findings and clock and reset assumptions on three routed examples |
| [Timing](reports/timing.md) | Input and output margins, clock assumptions and CDC review |
| [Verification](reports/verification.md) | 18 portable, six RGMII and nine load cases in Questa and Vivado XSim, 170 injected faults, randomized wake checks and a negative control |
| [Vivado IP Catalog](reports/ip_catalog.md) | Both packaged wrappers placed and routed in nine AMD families, dialog checks and a block design simulation |
| [Hardware validation](reports/validation.md) | Board photographs and per-speed results with CSV files for [AX7101 Ethernet4](reports/ax7101_e4_20261229.csv) and [AXKU3](reports/axku3_20261229.csv) |
| [Reproduction](reports/reproduction.md) | Physical setup, frame format, procedure and artifact fingerprints |

## Commercial package

The licensed package includes the VHDL-93 source, two Vivado IP Catalog packages, self-checking tests, build scripts, the AX7101 and AXKU3 examples and the PC test programs. Individuals and organizations can purchase the IP. The purchaser may use and modify it indefinitely, with no limit on projects, products, units, sites or locations, and may sell finished products that contain it.

The IP itself may not be redistributed, resold or shared with any other party. Read the complete [commercial license](LICENSE) before purchase. It disclaims warranties and limits liability to the extent permitted by law. This public repository contains documentation and test results. See the [documentation notice](NOTICE.md).

[AnadoLogic](https://www.anadologic.com/) · [Contact the engineering team](mailto:info@anadologic.com)
