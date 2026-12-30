# Reproducing the measurements

Use the implementation and bench tools supplied with the commercial IP. This public repository distributes measurement summaries and interface documentation.

## AX7101 Ethernet4 setup

1. Use an AX7101 with factory GMII straps, XC7A100T-2FGG484 and RTL8211EG. Connect **[Ethernet4](../docs/images/ax7101-ethernet4.png)** directly to a dedicated gigabit-capable PC adapter with a four-pair cable. Connect JTAG and power.
2. Keep the PC port on automatic negotiation. Use a WinPcap-compatible driver and Python 3.9 or later. The test uses raw Ethernet frames and needs no IP address.
3. Generate the Ethernet4 project with Vivado 2023.2. Check setup, hold, skew, DRC and the matched 23-bus VIO probe file before loading the image into FPGA RAM.
4. Advertise each full-duplex rate separately. Verify PHY resolution, receive and transmit edge counts and the PC link speed before traffic.
5. Send 20 shuffled passes per speed. Address station 02:00:00:00:00:01 with EtherType 0x88B5 and payload prefix A7 01. The responder exchanges addresses, returns A7 02 and preserves all remaining bytes. Reject missing, duplicate, corrupt or out-of-order replies.
6. Send a reply marker, an alternate EtherType and a foreign destination as negative probes. Reconcile the MAC, responder, capture and NIC counts. Restore all speeds and check 11 recovery packets.
7. Separately arm magic and unicast wake, issue a near miss, check the wake and interrupt outputs and clear them. Resume traffic, send a tagged frame, request XOFF and XON and send a received PAUSE probe.

## Recorded artifact fingerprints

| E4 export | SHA-256 |
| --- | --- |
| BIT | `0f7219fdec8e7504105424b9c689cd0135a04e8e6f71c54f1f7ef0b70ba14c09` |
| LTX | `b0d5d121f1b32852a4fdec89bbb728e75af9fefce86d72350ffb94f5fe148db1` |

These hashes identify the tested export. A new implementation may produce a different bitstream, including different header timestamps. Repeat the timing checks and board tests for each delivered build.

## AXKU3 RGMII setup

1. Use the ACKU3 module with an XCKU3P-FFVB676-2-E on the AXKU3 carrier. Confirm 1.8 V at bank 65 and the PHY interface, factory PHY clock delays and the board variant with RXC on V23. Leave the FMC connector empty. Connect power, JTAG and the dedicated gigabit PC adapter directly to the [RJ45 port beside the UART connector](../docs/images/axku3.png).
2. Build the native RGMII fixture with Vivado 2023.2. Check the DDR constraints on both edges, the five calibrated input delays, clock selections and the matching 15-bus debug probe file. Load the volatile image through JTAG.
3. Read the PHY ID and resolved status over MDIO. The measured unit returned `0x937C4032` at address 1. Advertise 1,000, 100 and 10 Mb/s full duplex in turn. Require a matching NIC speed and an RX clock count within 2% of 125,000, 25,000 or 2,500 rising edges per millisecond respectively.
4. Follow the frame, comparison and negative-probe procedures in steps 5 and 6 above. Compare NIC and FPGA counters at each speed. Restore all three advertisements, confirm the 1 Gb/s link and verify 11 replies.
5. For the separate cable test, start with an active 1 Gb/s link. Unplug only the Ethernet cable for five seconds. Verify that link goes down and packet counters clear. Reconnect to the same port, confirm link recovery and check 11 further replies. The last row of the [AXKU3 CSV](axku3_20261229.csv) records this test.

| AXKU3 export | SHA-256 |
| --- | --- |
| BIT | `cdaaceb164380da7bc728da223cd94c7dfdbb651252b6c503c55c19073d4c290` |
| LTX | `8615b5ea04d5d6c2c217c24903602e25365f62b8c6486eab9cd0bde9ba31d0c8` |

The AXKU3 example uses the native profile. The AX7101 extended feature sequence applies only to Ethernet4.

## AXKU3 traffic-generator image

Use the same direct PC port and board. The separate image runs bounded, FPGA-generated traffic. Verify the fitted PHY ID and RXC, then run each size at each rate with local loopback enabled. Reset the PHY, negotiate each rate with the PC and repeat the TX measurements using that port's unicast address. Compare all PC deltas and restore the normal responder. The [test report](line_rate.md) gives the acceptance criteria and observed shortfalls.

| AXKU3 load export | SHA-256 |
| --- | --- |
| BIT | `326496572e059a42c56b35b904cee56d7af36687cdb1974cac861afb8b17213c` |
| LTX | `218cdffca6e651604679eb2e23e5b7718f95e0cdccfb228e7c16f264af5d0063` |

## Version 1.0.1 package verification

On 30 December 2026, a fresh extraction of the customer ZIP passed all 132 file checks. From that extraction, QuestaSim 10.7c and Vivado XSim 2023.2 each ran the 18 portable cases, the six RGMII cases and the nine load cases. The negative control detected an intentionally corrupted FCS. Replaying the saved hardware logs reproduced all three published CSVs, including the PC receive shortfalls. Both [IP Catalog packages](ip_catalog.md) were regenerated from the extracted sources and matched the supplied files.

The AX7101 Ethernet4 image was rebuilt from the v1.0.1 sources on 30 December 2026 with Vivado 2023.2. The 3,825,788 bytes of FPGA configuration data after the BIT header are identical to the image that ran on the board, with SHA-256 `150c38f8b5958280113fd024bb85bf0d4192648dd50c280638c1507ecd3edf4a`. The corrected MDIO flags belong to the host MDIO option, which this image leaves out.

The AXKU3 images use the native MAC, the RGMII adapter and the JL21xx manager. Their VHDL and constraints are unchanged. The build script now accepts folder names with spaces and is otherwise the same. These images were not rebuilt. No board was programmed for v1.0.1.

## Version 1.0.0 package verification

An independent extraction of the customer ZIP passed all 99 file checks. QuestaSim 10.7c ran the full portable regression, six RGMII cases and nine load cases. The negative control detected an intentionally corrupted FCS. Replaying the saved hardware logs reproduced all three published CSVs, including the PC receive shortfalls.

Vivado 2023.2 rebuilt the AX7101 Ethernet4, AXKU3 echo and AXKU3 traffic-generator examples from the extracted sources. For these three builds, the FPGA configuration payload and debug probes matched the original measured exports byte for byte. The BIT file timestamps differed. The separate Ethernet1 example passed its build checks. Only Ethernet4 has passing AX7101 cable measurements.

The package checks ran offline. See [hardware validation](validation.md) for the physical tests and [sustained traffic](line_rate.md) for the performance limits.
