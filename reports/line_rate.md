# Sustained traffic on AXKU3

**29 December 2026 · Native MAC · RGMII · 16 KiB per direction.** All six 30-second local PHY loopback trials passed. The FPGA generated and checked **52,260,018 frames** in order. Every trial had zero MAC reject, PHY, length, FCS, overflow, content and spacing errors. The separate direct-PC test had receive shortfalls. Only the AXKU3 was connected for this campaign.

[Measurements and raw counter deltas](axku3_rate_20261229.csv) · [CDC review](cdc.md) · [Earlier frame sweeps](validation.md)

## Local PHY loopback

The FPGA drove real RGMII TX pins. The fitted PHY returned the frames to the RGMII RX pins using its local loopback setting. This exercises both MAC directions simultaneously, including the packet queues, framing, FCS and DDR I/O. It excludes the copper cable and PC. Each test began with a fresh reset, PHY identification, mode readback and two matching receive-clock measurements.

| Mode | Frame size including FCS | Frames checked in 30 s | TX and RX rate | Errors |
| --- | ---: | ---: | ---: | ---: |
| 1,000 Mb/s | 64 B | 44,642,859 | 1,000 Mb/s | 0 |
| 1,000 Mb/s | 1,518 B | 2,438,233 | 1,000 Mb/s | 0 |
| 100 Mb/s | 64 B | 4,464,287 | 100 Mb/s | 0 |
| 100 Mb/s | 1,518 B | 243,825 | 100 Mb/s | 0 |
| 10 Mb/s | 64 B | 446,430 | 10 Mb/s | 0 |
| 10 Mb/s | 1,518 B | 24,384 | 10 Mb/s | 0 |

A separate **five-minute** 1,000 Mb/s run checked **446,428,573 consecutive 64-byte frames**. Both completion timers measured 30,000,000,038 cycles. Each 32-bit timer rolled over six times. The host sampled the free-running counters throughout the run and rejected intervals of ten seconds or longer. No error or interframe gap violation occurred. Combined with the six shorter runs, the FPGA checked **498,688,591 frames** in local loopback.

## Direct cable to a PC

The PHY negotiated each speed in full duplex with a dedicated Realtek PCIe GbE adapter. The generator transmitted directed unicast frames at the nominal line rate for 30 seconds per trial. The final row repeats the gigabit full-size trial separately. All seven trials passed the local TX counter, spacing and duration checks. The host comparison failed in five trials.

| Speed | Frame | FPGA sent | PC unicast RX delta | Shortfall | PC discard delta |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1,000 Mb/s | 64 B | 44,642,859 | 22,080,283 | 22,562,576 | 18,192 |
| 1,000 Mb/s | 1,518 B | 2,438,233 | 2,397,364 | 40,869 | −24,667 |
| 100 Mb/s | 64 B | 4,464,287 | 4,464,173 | 114 | 114 |
| 100 Mb/s | 1,518 B | 243,825 | 243,825 | 0 | 0 |
| 10 Mb/s | 64 B | 446,430 | 444,239 | 2,191 | 2,191 |
| 10 Mb/s | 1,518 B | 24,384 | 24,384 | 0 | 0 |
| 1,000 Mb/s repeat | 1,518 B | 2,438,233 | 2,329,566 | 108,667 | −22,405 |

The PC reported zero packet errors. Its raw discard deltas match the shortfalls modulo 65,536, consistent with counter wrap. The negative deltas are preserved in the CSV. Two samples cannot establish a wrap count or isolate the cause of every missing frame. These are NIC counters, with no external payload comparison. Background traffic rejected by the FPGA address filter is reported separately.

**Release limit.** The results support sustained full-duplex MAC operation in local PHY loopback. They do not establish lossless cable reception at every size, simultaneous independent peers, sustained PC-to-FPGA traffic, sustained GMII/MII on Ethernet4, or line rate with extended packet services. Qualify those cases separately before claiming them. A bidirectional external packet tester with sequence checking at 1,488,095.24 minimum frames per second per direction would resolve the cable question.

## How the rate was measured

The generator sends 60 or 1,514 application bytes using experimental EtherType `0x88B5`. A sequence number and word-dependent payload let the hardware check every returned byte, byte-enable mask and end-of-frame marker. A separate TX monitor counts active cycles, the error signal and each interframe gap in the selected media clock domain. The required gap is 12 byte clocks or 24 nibble clocks.

A nominal 100 MHz application counter measures the time from first to last frame completion. For N completed frames of B bytes including FCS, the rate in Mb/s is `(N − 1) × (B + 20) × 8 × 100 / ticks`. The 20 bytes include eight preamble and delimiter bytes and twelve idle byte times. The extra frame allows for the first completion. Durations are rounded up to an integral number of frame intervals. The gate allows 200 ppm plus six counter cycles for sampling. The TX and reference clocks share an oscillator, so this measures utilization against nominal clock rates. It does not calibrate the oscillator or measure analog margin.

The load design uses the same production MAC as the native echo fixture. A separate generator, receive scoreboard and spacing monitor replace the echo application. The load image uses 3,662 LUTs, 7,043 registers, eight RAMB36 blocks and no DSPs including the test logic and debug hub.
