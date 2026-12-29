# Clock-domain crossing review

**29 December 2026 · Vivado 2023.2 · Accepted for the three routed reference designs under the operating conditions below.** This engineering review covers the AX7101 Ethernet4 managed example and the AXKU3 native echo and traffic-generator examples. It does not certify a customer integration, estimate system MTBF or represent independent third-party approval. Vivado's critical classifications remain visible. No CDC waiver was applied.

## What was checked

Each routed checkpoint was reopened for timing, bus skew, clock and reset connectivity, and detailed CDC reports. A second CDC pass disabled waivers and requested all checks per endpoint. [AMD describes how rule precedence affects the default report](https://docs.amd.com/r/2026.1-English/ug906-vivado-design-analysis/CDC-Rules-Precedence?contentId=mtxPqLCykMb_VDNMr3BB1A).

| Routed example | CDC-3 | CDC-6 | CDC-9 | CDC-11 | CDC-13 | CDC-15 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AX7101 Ethernet4 | 28 | 26 | 11 | 6 | 2 | 258 |
| AXKU3 echo | 13 | 18 | 7 | 0 | 5 | 4 |
| AXKU3 load | 13 | 21 | 10 | 0 | 5 | 4 |

The table counts report entries with all checks enabled. Several entries describe the same endpoint under different clocks. On Ethernet4 the default report lists five CDC-9 entries. The expanded report adds six reset synchronizer checks at the same destinations as CDC-11. The AXKU3 counts agree in both reports.

| Worst routed slack in ns | Setup | Hold | Pulse width | Bus skew | Clock select |
| --- | ---: | ---: | ---: | ---: | ---: |
| AX7101 Ethernet4 | +0.624 | +0.048 | +0.264 | +2.913 | +9.819 |
| AXKU3 echo | +0.108 | +0.005 | +0.333 | +3.194 | +13.467 |
| AXKU3 load | +0.108 | +0.003 | +0.333 | +3.246 | +13.663 |

There were no unconstrained internal endpoints or missing clock definitions. The forwarded TX clock has a clock definition, the MDIO input has a maximum delay for a slow management interface, and the AXKU3 final clock selector sees the two mutually exclusive low-speed clocks on one input. These account for the remaining timing checklist entries. The small AXKU3 hold margins make a new timing run essential after placement or tool changes.

## Disposition by structure

**Clock selection · CDC-13, critical.** Each BUFGCTRL uses complementary S inputs from one registered speed bit. Both CE pins are tied high and both IGNORE pins low. The review checked each launch point and the 15 ns select-path bound. AXKU3 has four select pins, with one reported under two clock relationships. The primitive handles clock switching. The 15 ns limit only bounds routing. See [AMD UG572](https://docs.amd.com/r/en-US/ug572-ultrascale-clocking/BUFGCTRL) and [UG472, page 38](https://docs.amd.com/api/khub/documents/1kFbRqzm2fhwGy~cLQG2yA/content#page=38).

AXKU3 uses continuously running clock sources. The echo manager drops link before switching and waits for consistent PHY status and a matching RX clock. The load example selects speed under reset. On Ethernet4 the manager drops link when it updates speed and waits for a second consistent poll before resuming. Its slow clock comes from the PHY. Switching requires clock edges. Keep the source available through handover and reset the interface if clock availability cannot be guaranteed. No in-flight frame is guaranteed across link loss or renegotiation.

**Reset distribution · CDC-11, critical, and CDC-9.** The two Ethernet4 receive and two transmit reset synchronizers share a reset source. Each chain asserts asynchronously and releases through four local stages marked ASYNC_REG. Tracing the last stage found 138 RX and 64 TX diagnostic destinations, plus 79 RX and 94 TX configuration destinations. The diagnostic paths terminate in monitoring logic. They cannot release the configuration state or enable traffic. No functional decision depends on simultaneous release of these separate chains. The packet FIFOs share a common reset assertion and release separately on the three local clocks. Keep this reset relationship in any integration. See [AMD's reset synchronizer guidance](https://docs.amd.com/r/2026.1-English/ug906-vivado-design-analysis/Asynchronous-Reset-Synchronizer).

**Held configuration · CDC-15, warning.** Ethernet4 transfers an entire configuration snapshot with a request toggle. The source holds the snapshot until both channels acknowledge through two-stage synchronizers. Each destination waits for the synchronized request and an idle frame boundary. Earliest capture is two local periods after the first possible request sample, at least 16 ns at 125 MHz. All 258 reported paths met the 6 ns bound with at least 4.099 ns slack. The managed simulations include a stopped clock and a change during a frame. All four AXKU3 entries are inside the generated debug hub.

**Counters and FIFO pointers · CDC-6, warning.** A registered Gray value advances by one count per event. FIFO publication follows the RAM write, and rollback of a partial frame stays local. Two receiver stages precede decoding. The design bounds each crossing to 6 ns and constrains inter-bit skew to 4 or 5 ns by group. The extra Ethernet4 diagnostic bus carries independent sticky activity flags. Its bits are never interpreted as a coherent word for control.

**Single-bit levels · CDC-3, informational.** Speed, pause state and request/acknowledgement levels use marked synchronizers. Static native address and filter settings must stay stable while the link is enabled. Use the managed interface for live multi-bit updates. Vendor debug crossings remain in the reviewed report.

## When to repeat the review

Repeat the structural and timing checks after any change to clock sources, reset connectivity, register placement, target part, constraints, debug IP or implementation tools. Recheck the PHY clock contract and both DDR edges when adapting RGMII. [Board timing](timing.md) and [traffic measurements](line_rate.md) cover different aspects of these examples.
