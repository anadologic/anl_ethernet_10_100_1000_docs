# Reproducing the measurements

Use the implementation and bench tools supplied with the commercial IP. This public repository distributes measurement summaries and interface documentation.

## Hardware setup

1. Use an AX7101 with factory GMII straps, XC7A100T-2FGG484 and RTL8211EG. Connect **Ethernet4** directly to a dedicated gigabit-capable PC adapter with a four-pair cable. Connect JTAG and power.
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

## RGMII status

The separate AXKU3 carrier with ACKU3 module is the planned RGMII hardware target. Its acceptance run requires a separate bitstream, RGMII delay configuration and measured packet checks at each speed. No E4 result is counted toward that board.
