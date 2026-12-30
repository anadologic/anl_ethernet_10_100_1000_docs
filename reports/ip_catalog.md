# Vivado IP Catalog packages

The customer package contains two catalog entries in its `ip/` folder.

| Catalog name | Identifier | Profile |
| --- | --- | --- |
| AnadoLogic 10/100/1000 Ethernet MAC | `anadologic.com:ip:anl_ethernet_10_100_1000_axil:1.0` | Compact registers with the RTL8211EG manager |
| AnadoLogic 10/100/1000 Ethernet MAC, extended | `anadologic.com:ip:anl_ethernet_10_100_1000_managed:1.0` | Extended registers with host MDIO, wake, PAUSE, VLAN reporting and statistics |

Both carry byte copies of the VHDL in `rtl/`. The release packager stops if they differ. The native MAC and the RGMII adapter are supplied as VHDL source.

## Placed and routed in nine families

On 30 December 2026, Vivado 2023.2 placed and routed one design per family out of context. Each design contained both entries with default parameters. The two media clocks ran at 125 MHz and the application clock at the rate in the table. LUT and register counts are routed. All designs had zero routing errors, zero failing endpoints and positive bus-skew slack.

| Family | Part | Application clock | Compact LUTs / registers | Extended LUTs / registers | Setup slack (ns) | Hold slack (ns) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Artix-7 | `xc7a100tcsg324-1` | 90 MHz | 1,268 / 2,503 | 3,323 / 4,530 | +0.197 | +0.015 |
| Zynq-7000 | `xc7z020clg484-1` | 90 MHz | 1,265 / 2,503 | 3,323 / 4,530 | +0.239 | +0.033 |
| Spartan-7 | `xc7s50csga324-1` | 90 MHz | 1,263 / 2,503 | 3,321 / 4,530 | +0.076 | +0.030 |
| Kintex-7 | `xc7k70tfbv676-1` | 100 MHz | 1,264 / 2,503 | 3,323 / 4,530 | +1.017 | +0.074 |
| Virtex-7 | `xc7vx485tffg1157-1` | 100 MHz | 1,263 / 2,503 | 3,323 / 4,530 | +0.954 | +0.055 |
| Kintex UltraScale | `xcku025-ffva1156-1-c` | 100 MHz | 1,305 / 2,481 | 3,342 / 4,508 | +2.377 | +0.053 |
| Kintex UltraScale+ | `xcku3p-ffvb676-2-e` | 100 MHz | 1,310 / 2,481 | 3,337 / 4,508 | +4.479 | +0.034 |
| Artix UltraScale+ | `xcau20p-ffvb676-1-e` | 100 MHz | 1,310 / 2,481 | 3,340 / 4,508 | +4.228 | +0.042 |
| Zynq UltraScale+ | `xczu3eg-sbva484-1-e` | 100 MHz | 1,311 / 2,481 | 3,341 / 4,508 | +4.248 | +0.042 |

The extended entry limits the application clock on Artix-7 fabric at speed grade -1. Spartan-7 and the smaller Zynq-7000 devices use the same fabric. In a separate Artix-7 run at 100 MHz with timing-driven Vivado directives, four endpoints of its receive error counter missed setup by up to 0.132 ns. Use 90 MHz or less there, or a faster speed grade. The AX7101 board uses a -2 device and runs this entry at 100 MHz.

Each entry uses four RAMB36 blocks and no DSPs with the default 8 KiB per direction.

These figures cover paths between registers. Paths through the ports are excluded, so slack in a complete design will differ. The runs make no claim about hardware behavior. Artix-7 and Kintex UltraScale+ have run on a board, with the [board examples](validation.md). Those examples use the extended profile and the native MAC. The compact wrapper was tested in simulation only.

## Clock crossings

Each entry has three clock domains, `clk`, `tx_clk_i` and `rx_clk_i`. The package includes constraints that Vivado applies during implementation after the clocks of the design exist.

* Gray-coded counts and pointers have a 6 ns delay limit and a 4 ns skew limit.
* Settings that are held stable across a handshake or a reset have a delay limit of 6 or 7 ns.
* Reset assertion is asynchronous. Its release passes through four local registers in each domain and stays timed after the first.

Vivado's crossing report for the routed Artix-7 design has no critical finding. It lists 28 Gray-coded buses, 31 single-bit synchronizers and 6 reset synchronizers, all with the `ASYNC_REG` property. Another 167 warnings mark the settings of the extended entry, such as the station address. They are held stable and loaded under a clock enable after a synchronized request. This structure is intended.

The package does not constrain the PHY pins, the MDIO pad or the clock mux. Those depend on the board. The routed examples show complete constraints for [GMII, MII and RGMII](cdc.md).

## Configuration dialog

The dialog accepted buffer depths of 9 and 14 address bits, a clock of 5 and 250 MHz, PHY addresses 0 and 31, filter values 0 and 15 and a poll interval of one clock. It rejected 8 and 15 address bits, 4 and 251 MHz, PHY addresses -1 and 32, a filter value of 16, a poll interval of zero and text. Each optional function of the extended entry could be switched off.

## Block design simulation

One Vivado block design contained both entries behind an AMD SmartConnect. Their GMII ports were connected to each other, with a 125 MHz media clock. An AMD AXI4-Stream Data FIFO returned the frames received by the extended entry. Vivado validated the design and recognized the interrupts, the stream masks and the VLAN metadata.

In XSim, a bench configured both entries through the SmartConnect while the compact entry managed a model of the PHY. All 13 frames from 14 to 1,514 bytes returned byte for byte. The frame and error counters matched, both interrupts were raised and cleared, and a frame received in sleep mode asserted the wake output. This is a behavioral simulation, and the block design is not part of the delivery.
