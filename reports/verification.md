# Simulation verification

Version 1.0.1 completed **18 of 18** positive cases on 30 December 2026, in QuestaSim-64 10.7c and in Vivado XSim 2023.2. Synthesizable code used VHDL-93, testbenches used VHDL-2008 and simulation resolution was 1 ps.

| Group | Cases | Checks |
| --- | ---: | --- |
| Basic traffic | 3 | Concurrent transmit and receive at each rate, short packets, stalls, malformed streams and damaged wire frames |
| Length sweep | 3 | Every TX application length 14 through 1,514 and every RX length 60 through 1,514 at all three rates |
| Minimum lengths | 3 | 4,096 frames each way at gigabit, 2,048 at 100 Mb/s and 512 at 10 Mb/s |
| Management and recovery | 3 | PHY discovery and settling time, Clause 22, missing acknowledgments, FIFO rollback, exact buffer fill, stopped clocks, speed transitions, compact AXI channel ordering, strobes and IRQ |
| Extended profile | 3 | MDIO, configuration commit while a clock is stopped, sleep with congested RX, bad FCS, unicast and magic cause flags, wake IRQ, tagged receive with stalls, XOFF, XON and queue thresholds |
| Extended registers | 1 | Reset values and access rules of every register, host MDIO with clear-on-read flags stepped across the end of a transfer, address filters, exact event and error counts, PAUSE timing, VLAN length limits and wake rules |
| Reduced profile | 1 | Removal of optional feature blocks and inactive wake output |
| Magic sequence reference | 1 | 3,000 reproducible randomized frames at gigabit, five station addresses, false starts, differing destinations, bit mutations and damaged FCS. All 1,363 expected hits and 1,637 negatives agreed. |

The wire reference computes the checksum independently and checks every octet on transmit. The receive scoreboard checks byte order, last beat and byte enables. A separate negative control corrupted one expected FCS bit. The test exited with failure at byte 60 as intended. This negative control is separate from the 18 passing cases.

Questa reported **90.29% merged code coverage by file** for the instrumented RTL and responder. The long size sweeps ran without coverage recording. The percentage measures code coverage, including branch, expression, condition, FSM and toggle bins. It does not quantify protocol compliance.

## Separate AXKU3 RGMII simulation

All six additional tests passed using the Vivado 2023.2 VHDL primitive models at 1 ps resolution. These cases are separate from the 17 portable cases and the coverage percentage above.

| Tests | Checks |
| --- | --- |
| JL21xx manager | Clause 22 scan and recovery, unsupported IDs, page restore, full-duplex advertisements, missing acknowledgments and link transitions |
| RX clock monitor | Missing clock, 125 / 25 / 2.5 MHz, mismatched speed, clock interruption, restart and reset |
| RGMII adapter, three rates | Six valid lengths per rate, DDR edge ordering, slow-rate nibble duplication, independent FCS, receive errors and response suppression |
| Full board model | MDIO negotiation from 1,000 to 100 to 10 Mb/s, forwarded TX clock periods of 8, 40 and 400 ns and three checked frames at each speed. RXC lagged data by 1.1, 2.0 and 2.9 ns for 60, 61 and 1,514 bytes respectively. |

The board model uses a passive debug monitor and shortened management timers. See [physical measurements](validation.md) for the direct PC tests.

## Traffic generator and checker

Nine additional Questa cases exercised the two frame sizes and a negative control at all three speeds. In each negative case the checker detected eight damaged frames and 15 spacing or width events. The final run had no simulator errors or warnings. These tests are separate from the portable coverage totals. See [hardware results](line_rate.md).

## Vivado XSim

The same eighteen cases, the six RGMII cases with Vivado primitive models and the nine load cases also passed in Vivado XSim 2023.2. XSim supplies no coverage figure here.

## Injected RTL faults

For v1.0.1, 170 isolated copies of the RTL each received one fault. The benches rejected 168 of them.

| Source | Faults | Examples |
| --- | ---: | --- |
| Packet buffer | 15 | Early publication, missing rollback, state kept after reset, a fetch past the end of a frame |
| Synchronizers and counters | 3 | Binary in place of Gray code, reset released without synchronization |
| Transmitter | 19 | Preamble, padding, FCS, gap length, PAUSE timer, XON and refresh |
| Receiver | 35 | Preamble and delimiter, size limits, FCS, address filters, overflow, PAUSE decoding, wake conditions |
| Frame engine | 19 | Settings changed during a frame, tag limits, stream masks, queue thresholds, commit acknowledgment |
| Compact registers | 12 | Byte strobes, live configuration protection, filter bits, interrupt mask and priority |
| Extended registers and host MDIO | 42 | Access rules, exact events and counts, commit, wake flags, stale results, write data |
| PHY managers | 21 | Identifiers, settling time, turnaround, duplex, page restore, two matching polls |
| RGMII adapter | 4 | Nibble order, MII duplication, receive and transmit error codes |

The two that passed each remove one of two safeguards against writing to a full packet buffer. The logic that feeds the buffer already withholds such writes, so the function of the MAC does not change. The v1.0.0 benches rejected 85 of the 170. The new checks also exposed the [MDIO flag defect](../CHANGELOG.md#corrected-mdio-result-flags) corrected in this release. They found no other defect in the RTL.
