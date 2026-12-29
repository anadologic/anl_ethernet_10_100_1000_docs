# Hardware validation

**AX7101 Ethernet4 passed at 1,000, 100 and 10 Mb/s on 29 December 2026.** The managed profile ran in an XC7A100T-2FGG484 with an RTL8211EG PHY at address 1. A dedicated Realtek PCIe GbE adapter connected directly to the board. The PC compared the complete application bytes of every response, in order.

[Measured results in CSV](ax7101_e4_20261229.csv) · [Setup and reproduction](reproduction.md) · [Timing](timing.md)

## Managed image, 20 passes

| Interface | Negotiated rate | Checked replies | Bytes each way | RX edges per ms | TX edges per ms | Errors |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GMII | 1,000 Mb/s | 29,100 | 22,901,700 | 125,002 | 125,000 | 0 |
| MII | 100 Mb/s | 29,100 | 22,901,700 | 25,001 | 25,000 | 0 |
| MII | 10 Mb/s | 29,100 | 22,901,700 | 2,500 | 2,500 | 0 |

Each sweep covered every application length from 60 to 1,514 bytes in shuffled order, with up to 16 outstanding requests. The recorded total is **87,300 verified replies and 68,705,100 bytes in each direction**. These counts exclude preamble, FCS, interframe gap, negative probes, earlier development runs and the separate recovery test.

At each speed the PC sent 29,103 frames. Two additional station-addressed negatives entered the MAC and the application ignored them. One foreign destination was filtered. The MAC recorded 29,102 accepted frames and 29,100 transmissions. The filtered count also includes background traffic from the host. There were zero FCS, PHY, length, overflow and TX reject events, zero observed link drops, zero PC capture drops and zero NIC errors or discards.

Restoring all speed advertisements negotiated 1 Gb/s. Eleven further requests returned correctly. This tested automatic renegotiation. A physical unplug/replug on E4 remains untested.

## Separate feature checks

| Check | 1,000 | 100 | 10 | Observation |
| --- | --- | --- | --- | --- |
| Magic wake | Pass | Pass | Pass | A one-byte mismatch left wake inactive. The correct sequence set cause 0, the wake output and IRQ bit 8. |
| Unicast wake | Pass | Pass | Pass | A valid frame to the station address set cause 1. The sleeping responder sent no echo. |
| Resume | Pass | Pass | Pass | Cleared sleep, cause and IRQ, then compared 11 ordinary replies at each speed. |
| VLAN | Pass | Pass | Pass | A tagged frame produced one delivered-tag count and TCI 0xA123. |
| PAUSE | Pass | Pass | Pass | Software XOFF and XON produced two TX control events. One PC PAUSE produced one RX event. |

The wake and IRQ signals were observed inside the FPGA through JTAG. An external power controller was outside the fixture. PAUSE packet contents, CRC and automatic threshold feedback have separate simulation checks. The PC sweep measures interoperability and packet integrity. It does not establish sustainable full-duplex throughput.

## Other interfaces

The E1 and E2 trials did not produce packet replies. Their receive inputs remained static on this setup, including in an independent pin monitor. Only Ethernet4 is qualified by these results. The AXKU3 RGMII board run is pending and has no hardware pass claim.
