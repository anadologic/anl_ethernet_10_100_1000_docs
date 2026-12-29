# Native integration

The full-duplex MAC has independent packet memories for transmit and receive. Both application streams use one clock. The GMII/MII interface has separate transmit and receive clocks. The RGMII adapter is a separate media option.

![Transmit and receive buffers, frame processing, wake detector and PHY management](images/architecture.svg)

## Link and clocks

| Signal | Integration rule |
| --- | --- |
| `clk` | Free-running application clock for both streams and all register access. The AX7101 example uses 100 MHz. |
| `rstn` | Active-low reset. Assert through at least one application edge. Synchronizers release reset separately in each clock domain. |
| `link_up_i` | Registered full-duplex link indication. Keep it low until clocks and configuration are stable. |
| `speed_i[1:0]` | 00 selects 10 Mb/s, 01 selects 100 Mb/s, 10 selects 1 Gb/s, 11 disables activation. |
| `stream_rstn_o` | Low during reset or link transitions. Discard any in-progress packet and reset the stream endpoints. |
| `tx_clk_i` | 125 MHz local clock for GMII, or the PHY's TX clock for MII. Use a glitchless mux. |
| `rx_clk_i` | Recovered PHY clock. Constrain the input delay and use suitable I/O registers for every data and control pin. |

| Rate | GMII / MII data | TX and RX clocks | RGMII adapter |
| --- | --- | --- | --- |
| 10 Mb/s | 4 bits, low nibble first | 2.5 MHz | Duplicate a nibble on both edges |
| 100 Mb/s | 4 bits, low nibble first | 25 MHz | Duplicate a nibble on both edges |
| 1,000 Mb/s | 8 bits | 125 MHz | Low then high nibble on successive edges |

Deassert the link before changing speed. A link change flushes both packet buffers. Source logic must restart a discarded frame from the beginning. Use the board-specific DDR registers and clock alignment required by the PHY. The [AXKU3 native RGMII example](../reports/validation.md) passed at all three rates. Its PHY manager waits for both the resolved speed and a matching receive clock before it enables traffic.

## Packet transfers

![The last two bytes stay stable while the receiver holds TREADY low for one cycle](images/timing.svg)

A transfer occurs only on a rising application-clock edge with both TVALID and TREADY asserted. Keep TDATA, TKEEP and TLAST stable until acceptance. The figure shows the final ten bytes of a longer packet. The first byte in time occupies bits 7 through 0. Every non-final word has TKEEP 1111. Final masks 0001, 0011, 0111 and 1111 identify one through four bytes.

| Direction | Application data | Wire processing |
| --- | --- | --- |
| TX | Destination, source, length or EtherType, payload. Supply 14 through 1,514 bytes. | The MAC pads to 60 bytes, prepends the preamble and delimiter, appends FCS and observes the interframe gap. |
| RX | Receive 60 through 1,514 bytes including any padding. | A complete frame must pass delimiter, length, PHY, FCS and destination checks before publication. |
| Extended profile | A single 0x8100 tag permits up to 1,518 application bytes. | The four tag bytes remain in the packet. RX also reports the TCI on the last beat. |

A malformed TX transfer cancels the whole packet. End the rejected packet with TLAST so the following packet can begin. RX cannot backpressure the wire. An RX packet that exceeds the free space is discarded as a unit. Previously committed packets stay intact.

## Buffering and filters

The two address-width parameters each select 512 through 16,384 words. Each default is 2,048 words of four bytes, or 8 KiB per direction. Each packet uses a whole number of words. Size the queues for the longest expected application stall.

Hold the 48-bit station address, promiscuous, broadcast and multicast inputs constant while the native link is active. For address 02:00:00:00:00:01, the first wire octet is 02. The eight wrapping counters report TX completed, TX rejected, RX accepted, PHY or framing errors, length errors, FCS errors, filtered destinations and RX overflow. The counts return to zero on link loss. Allow time for clock-domain synchronization before comparing counts.

## Integration options

Choose the native interface when external logic already manages the PHY. The compact control plane includes autonomous RTL8211EG management. The extended profile can use external link management or a host-accessible MDIO bus. Only one controller may drive a given bus. See the [register reference](axil.md) and [AX7101 timing assumptions](../reports/timing.md).
