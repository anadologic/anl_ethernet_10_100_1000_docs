# Hardware validation

Both fixtures passed at all three speeds. Each completed its own 87,300-reply sweep. The photographs show the physical connections. The host checker and FPGA counters provide the measurements below.

**Version 1.0.1:** these measurements were made with the v1.0.0 images on 29 December 2026. The corrected logic is not part of any board image. A rebuild of the AX7101 Ethernet4 image from the v1.0.1 sources produced the same FPGA configuration data, and the VHDL of the AXKU3 images is unchanged. The measurements therefore apply to this release. The board tests were not repeated.

[AX7101 Ethernet4 · GMII/MII](#ax7101-ethernet4-managed-image-20-passes) · [AXKU3 · RGMII](#axku3-rgmii-at-three-speeds) · [AXKU3 measurement CSV](axku3_20261229.csv)

## AX7101 Ethernet4 managed image, 20 passes

**AX7101 Ethernet4 passed at 1,000, 100 and 10 Mb/s on 29 December 2026.** The managed profile ran in an XC7A100T-2FGG484 with an RTL8211EG PHY at address 1. A dedicated Realtek PCIe GbE adapter connected directly to the board. The PC compared the complete application bytes of every response, in order.

<p align="center">
  <a href="../docs/images/ax7101-ethernet4.png"><img src="../docs/images/ax7101-ethernet4.png" width="270" alt="AX7101 with a black cable in Ethernet4, the rightmost RJ45 jack next to the power connector."></a><br>
  <em>AX7101 · The GMII/MII tests used Ethernet4, the jack closest to the power connector.</em>
</p>

[AX7101 Ethernet4 measurement CSV](ax7101_e4_20261229.csv) · [Setup and reproduction](reproduction.md) · [Timing](timing.md)

| Interface | Negotiated rate | Checked replies | Bytes each way | RX edges per ms | TX edges per ms | Errors |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GMII | 1,000 Mb/s | 29,100 | 22,901,700 | 125,002 | 125,000 | 0 |
| MII | 100 Mb/s | 29,100 | 22,901,700 | 25,001 | 25,000 | 0 |
| MII | 10 Mb/s | 29,100 | 22,901,700 | 2,500 | 2,500 | 0 |

Each sweep covered every application length from 60 to 1,514 bytes in shuffled order, with up to 16 outstanding requests. The recorded total is **87,300 verified replies and 68,705,100 bytes in each direction**. These counts exclude preamble, FCS, interframe gap, negative probes, earlier development runs and the separate recovery test.

At each speed the PC sent 29,103 frames. Two additional station-addressed negatives entered the MAC and the application ignored them. One foreign destination was filtered. The MAC recorded 29,102 accepted frames and 29,100 transmissions. The filtered count also includes background traffic from the host. There were zero FCS, PHY, length, overflow and TX reject events, zero observed link drops, zero PC capture drops and zero NIC errors or discards.

Restoring all speed advertisements negotiated 1 Gb/s. Eleven further requests returned correctly. This tested automatic renegotiation. A physical unplug/replug on E4 remains untested.

## AX7101 Ethernet4 feature checks

| Check | 1,000 | 100 | 10 | Observation |
| --- | --- | --- | --- | --- |
| Magic wake | Pass | Pass | Pass | A one-byte mismatch left wake inactive. The correct sequence set cause 0, the wake output and IRQ bit 8. |
| Unicast wake | Pass | Pass | Pass | A valid frame to the station address set cause 1. The sleeping responder sent no echo. |
| Resume | Pass | Pass | Pass | Cleared sleep, cause and IRQ, then compared 11 ordinary replies at each speed. |
| VLAN | Pass | Pass | Pass | A tagged frame produced one delivered-tag count and TCI 0xA123. |
| PAUSE | Pass | Pass | Pass | Software XOFF and XON produced two TX control events. One PC PAUSE produced one RX event. |

The wake and IRQ signals were observed inside the FPGA through JTAG. An external power controller was outside the fixture. PAUSE packet contents, CRC and automatic threshold feedback have separate simulation checks. The PC sweep measures interoperability and packet integrity. It does not establish sustainable full-duplex throughput.

## Other AX7101 ports

The E1 and E2 trials did not produce packet replies. Their receive inputs remained static on this setup, including in an independent pin monitor. Only Ethernet4 is qualified on the AX7101.

## AXKU3 RGMII at three speeds

**The native RGMII design passed at 1,000, 100 and 10 Mb/s on 29 December 2026.** The ACKU3 module on the AXKU3 carrier used an XCKU3P-2 and a JL21xx PHY. Clause 22 returned ID `0x937C4032` at address 1. The FPGA checked the receive clock on V23 against the resolved PHY speed. The directly connected Realtek PCIe GbE adapter confirmed full duplex at each speed.

<p align="center">
  <a href="../docs/images/axku3.png"><img src="../docs/images/axku3.png" width="361" alt="AXKU3 carrier with the black RJ45 cable, JTAG ribbon, red UART cable and power lead connected."></a><br>
  <em>AXKU3 · The RGMII tests used the RJ45 jack beside the red USB-UART cable.</em>
</p>

| Rate | Passes | Checked replies | Bytes each way | RX edges per ms | PHY status | Errors |
| --- | ---: | ---: | ---: | ---: | --- | ---: |
| 1,000 Mb/s | 20 | 29,100 | 22,901,700 | 124,999 | `0x102E` | 0 |
| 100 Mb/s | 20 | 29,100 | 22,901,700 | 25,000 | `0x101E` | 0 |
| 10 Mb/s | 20 | 29,100 | 22,901,700 | 2,500 | `0x100E` | 0 |

Each pass exercised every length from 60 through 1,514 bytes before FCS. The PC compared the complete response bytes and order. This AXKU3 run alone accounts for **87,300 verified sweep replies and 68,705,100 bytes per direction**. The totals exclude exploratory runs, negative probes and recovery traffic.

At each speed the PC sent 29,103 frames. The application ignored a reply marker and a different EtherType. A foreign destination was filtered. The MAC accepted 29,102 frames and sent 29,100 replies. Background frames also contribute to the filter count. The FCS, PHY, length, overflow and TX rejection counters all remained zero. The PC reported no capture drops, NIC errors or discards.

Restoring all advertisements produced a 1 Gb/s link and 11 correct replies. The physical RJ45 disconnect cleared the packet counters and deasserted the link. Reconnecting the cable restored 1 Gb/s without reprogramming the FPGA. All 11 additional replies matched.

The RX clock and PHY status columns are end-of-test samples. This fixture has no separate TX clock or link-drop counter. The sweeps check interoperability and data integrity. They do not measure sustained throughput. The wake, VLAN and PAUSE results above apply to the extended profile on AX7101 Ethernet4.

[AXKU3 measurements in CSV](axku3_20261229.csv) · [Setup and export hashes](reproduction.md) · [Routed timing](timing.md)

## Sustained traffic

The [separate load report](line_rate.md) records the three-speed PHY loopback and direct-PC tests. The [CSV](axku3_rate_20261229.csv) preserves PC shortfalls. These frames are excluded from the reply sweeps.
