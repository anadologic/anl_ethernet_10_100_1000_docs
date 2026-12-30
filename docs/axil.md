# AXI4-Lite programming guide

The compact and extended profiles have different software interfaces. Read the ID at byte offset 0x00 before writing anything. Each supports independent AW and W channels, one pending write and one pending read, 32-bit little-endian register words and byte enables. Unaligned addresses, unmapped words and writes to read-only registers return SLVERR. W1C means write one to clear. A coincident event takes priority over clearing a sticky bit.

## Vivado IP Catalog

The customer package includes both profiles in its `ip/` folder. Add that folder as an IP repository in Vivado. They appear in the catalog and in block designs as **AnadoLogic 10/100/1000 Ethernet MAC** and **AnadoLogic 10/100/1000 Ethernet MAC, extended**.

* `s_axi`, `s_axis_tx` and `m_axis_rx` share the clock `clk` and the active-low reset `rstn`. The interrupt is active high and level sensitive.
* `clk`, `tx_clk_i` and `rx_clk_i` each need a clock definition. The packages constrain the crossings between them during implementation. They do not constrain the PHY pins.
* The dialogs set the buffer depths and the frequency of `clk`, which determines the MDIO timing. The extended dialog also selects the optional functions.

The [package report](../reports/ip_catalog.md) lists the nine AMD families and the checks.

## Compact profile

The compact profile includes the RTL8211EG manager. Its PHY reset stays asserted while the run bit is clear. At power-up, write 0x35 to control to run with broadcast reception and all three full-duplex modes enabled. To change configuration, clear only bit 0 first.

| Offset | Register | Fields |
| --- | --- | --- |
| 00 | ID | 0x414E4701 |
| 04 | Control | Run bit 0, promiscuous 1, broadcast 2, multicast 3. Advertisement bits 5 through 4 select 10, 100, 1,000 or all rates. Reset 0x34. |
| 08, 0C | Station low, high | Lower 32 and upper 16 bits of 02:00:00:00:00:01. Writable when stopped. |
| 10, 14 | Status, PHY status | Active bit 0, PHY found 1, fault 2, speed 4 through 3 and address 12 through 8. The next word holds the PHYSR sample. |
| 18, 1C | Pending, mask | W1C flags and active-high mask. Bits 0 through 3 signal link change, TX completion, RX acceptance and error. |
| 20 through 3C | Eight counters | TX complete, TX reject, RX good, PHY error, length error, FCS error, destination filtered and RX overflow. Wrap at 32 bits and clear on link loss. |

## Extended profile

Register offsets below are hexadecimal. Use the actual register clock frequency for the MDIO divider limit.

The integration supplies the actual link and speed to the datapath. Optional Clause 22 polling reports link status to software. A separate board manager may own MDIO instead. Never connect both masters to the same pin. The AX7101 E4 example uses the separate manager.

| Offset | Register | Fields and behavior |
| --- | --- | --- |
| 00 | ID | 0x474D4143 |
| 04 | Control | TX enable bit 0, RX enable 1, external echo gate output 2, clear error counters pulse 3. Reset 7. The gate is available to application logic. |
| 08 | IFG | Byte times. Reset 12. Values below 12 produce a 12-byte gap. |
| 0C, 10 | Station | Low 32 and high 16 bits. Reset address 02:00:00:00:00:01. |
| 14 | Status | Speed bits 1 through 0, link 2, IRQ 3, stale MDIO 4. With host MDIO, link is the last polled BMSR link bit. Without it, link follows the external input. Bits 8 through 11 indicate transmitted XOFF, received pause, FIFO request and effective request. |
| 18, 1C | Error counters | Saturating bytes. TX rejection is in byte 2. RX bytes count aggregate errors, FCS errors, overflow and aggregate errors. |
| 20 | Destination filter | Promiscuous bit 0, station unicast 1, broadcast 2, multicast 3. Default 1. The E4 fixture starts with 2. |
| 24, 28, 2C | IRQ | Pending W1C, enable mask and live event vector. Bits 0 through 8 cover RX good, TX good, RX error, FCS, RX overflow, TX error, TX overflow, link edge and wake. |
| 30 | Link control | Enable periodic BMSR reads with bit 0. Bits 12 through 8 select the PHY address. |
| 34 | Configuration | HOLD bit 0, COMMIT pulse bit 1, BUSY bit 8, DIRTY bit 9. |
| 38 | PAUSE control | Enable generator bit 0, honor received PAUSE 1, request XOFF 2, forward control frames subject to the DA filter 3, automatic request 4. Upper 16 bits set the queue threshold in bytes. |
| 3C | PAUSE timing | Low 16 bits select XOFF quanta, high 16 select refresh. One quantum is 512 bit times. Zero refresh suppresses repeats. |
| 40, 44 | MDIO command and write data | Address bits 4 through 0, register 9 through 5, opcode 11 through 10 (1 write, 2 read), start bit 16. Write data is the low halfword of 44. |
| 48, 4C, 50 | MDIO reads | Read data plus clear-on-read valid bit 16. Status has busy 0, clear-on-read error 8 and divider 23 through 16. Divider is programmable at 50. MDC frequency is `f_clk / (2 * (divider + 1))`. |

Poll BUSY until clear before an atomic change. Set HOLD, write the station address and policy, and write 3 to configuration. Wait for BUSY and DIRTY to clear, then clear HOLD. The two clocks apply their snapshots between frames. A stopped media clock can delay the acknowledgment indefinitely. Use a software timeout. A COMMIT issued while BUSY returns SLVERR.

The valid flag at 48 and the error flag at 4C stay set until a read returns them, also when the read coincides with the end of a transfer. In v1.0.0 such a read could lose the flag.

## Wake-on-LAN

| Offset | Register | Fields |
| --- | --- | --- |
| 60 | WOL_CTRL | Enable magic bit 0, enable station unicast 1, allow any destination for magic 4, sleep 8, clear counters pulse 31. Reset 0. |
| 64 | WOL_STATUS | Sticky magic and unicast causes in bits 0 and 1, W1C. Wake output bit 8, configuration busy bit 9. |
| 70 | WOL_COUNT | Saturating 16-bit counts. Enabled magic matches occupy the low half. Frames suppressed in sleep occupy the high half. |
| 7C | WOL_CAP | 0x574C0301 when present. Zero when removed. |

A magic packet contains six consecutive FF bytes followed immediately by sixteen repetitions of the station address in wire order. The receiver searches the frame body independently of EtherType and excludes the FCS. The destination must be the station address or a group address unless bit 4 permits any destination. Unicast wake is a separate option for any valid frame to the station.

1. Keep the PHY, MAC, receive clock and control clock powered. Confirm the capability register and program the station address.
2. Clear old causes at 64 and IRQ bit 8 at 24. To request an interrupt, enable bit 8 at 28.
3. Write 0x101 at 60 for magic wake, or 0x102 for station-unicast wake. Wait for bit 9 at 64 to clear.
4. The detector remains active before the packet FIFO. Sleep drops complete incoming frames. The separate wake output stays asserted while either cause is latched, independent of the IRQ mask.
5. On wake, record the cause. Clear sleep and wait for acknowledgment. Clear the cause and IRQ separately. Restore the previous mask.

A wake indication is an input to the system power controller. Board-level power sequencing is outside the MAC. A magic sequence does not authenticate its sender.

## Extended statistics

The aligned words at 80 through A4 count RX good, RX error, RX FCS, TX good, TX rejected, PAUSE RX, PAUSE TX, RX overflow, TX overflow and delivered tagged RX frames. These 32-bit counters saturate and persist across link changes. Backpressure prevents TX overflow in this design. A8 gives the most recent delivered TCI. Writing bit 1 at C0 clears statistics and preserves the last TCI. The tag remains in the payload. The final RX transfer carries TUSER bit 1 for tag presence and bits 17 through 2 for TCI.

## PAUSE operation

Set the transmit-enable bit in PAUSE control before using a software XOFF request. Clearing the request emits XON. With automatic control, the receive queue occupancy is estimated in four-byte words, including speculative writes. XOFF starts at the threshold and releases below half. Leave room for in-flight packets. Control frames can leave during a received pause. A received XOFF blocks subsequent data frames without truncating the current frame.
