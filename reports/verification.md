# Simulation verification

QuestaSim-64 10.7c completed **17 of 17** positive cases on 29 December 2026. Synthesizable code used VHDL-93, testbenches used VHDL-2008 and simulation resolution was 1 ps.

| Group | Cases | Checks |
| --- | ---: | --- |
| Basic traffic | 3 | Concurrent transmit and receive at each rate, short packets, stalls, malformed streams and damaged wire frames |
| Length sweep | 3 | Every TX application length 14 through 1,514 and every RX length 60 through 1,514 at all three rates |
| Minimum lengths | 3 | 4,096 frames each way at gigabit, 2,048 at 100 Mb/s and 512 at 10 Mb/s |
| Management and recovery | 3 | PHY discovery, Clause 22, missing acknowledgments, FIFO rollback, stopped clocks, speed transitions, compact AXI channel ordering, strobes and IRQ |
| Extended profile | 3 | MDIO, configuration commit while a clock is stopped, sleep with congested RX, bad FCS, unicast and magic cause flags, wake IRQ, tagged receive with stalls, XOFF, XON and queue thresholds |
| Reduced profile | 1 | Removal of optional feature blocks and inactive wake output |
| Magic sequence reference | 1 | 3,000 reproducible randomized frames at gigabit, five station addresses, false starts, differing destinations, bit mutations and damaged FCS. All 1,363 expected hits and 1,637 negatives agreed. |

The wire reference computes the checksum independently and checks every octet on transmit. The receive scoreboard checks byte order, last beat and byte enables. A separate negative control corrupted one expected FCS bit. The test exited with failure at byte 60 as intended. This negative control is separate from the 17 passing cases.

Questa reported **83.22% merged code coverage by file** for the instrumented RTL and responder. The long size sweeps ran without coverage recording. The percentage measures code coverage, including branch, expression, condition, FSM and toggle bins. It does not quantify protocol compliance.

[Measured GMII and MII results](validation.md) are reported separately. The AXKU3 RGMII hardware run remains pending.
