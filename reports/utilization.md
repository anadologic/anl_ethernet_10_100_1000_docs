# FPGA utilization

Vivado 2023.2 targeted XC7A100T-2FGG484. The first three entries are separate out-of-context syntheses. The last entry is a placed and routed example on the AX7101.

| Configuration | Buffer per direction | LUTs | Registers | RAMB36 | DSP |
| --- | ---: | ---: | ---: | ---: | ---: |
| Native | 8 KiB | 851 | 1,970 | 4 | 0 |
| Compact AXI4-Lite with RTL8211EG manager | 8 KiB | 1,278 | 2,503 | 4 | 0 |
| Extended AXI4-Lite, default options | 8 KiB | 3,345 | 4,793 | 4 | 0 |
| Ethernet4 managed validation fixture | 16 KiB | 6,221 | 10,027 | 8 | 0 |

The extended profile includes software MDIO and polling, destination policy, saturating statistics, PAUSE and Wake-on-LAN. The E4 fixture uses the autonomous PHY manager in place of the software MDIO master. It also contains echo logic, the board clock tree, I/O registers, activity probes, an AXI4-Lite test master and JTAG debug.

The fixture occupies 9.81% of the part's LUTs and 7.91% of its registers. Each RAM word stores four bytes plus end-of-frame information. Different buffer depths, optional functions, FPGA families and synthesis strategies can change the counts. See the [timing report](timing.md) for routed margin.

The [IP Catalog report](ip_catalog.md) lists routed counts of both packaged wrappers in nine AMD families.

## AXKU3 native RGMII fixture

Vivado 2023.2 placed and routed a separate design on the XCKU3P-FFVB676-2-E. The complete fixture used 3,126 CLB LUTs, 5,866 CLB registers, 8 RAMB36E2 blocks, 0 DSPs and 17 bonded I/Os. The counts include a native MAC with 16 KiB per direction, the RGMII DDR interface and delays, clock selection, PHY manager, echo responder, clock counter and JTAG debug. They describe the whole board example.
