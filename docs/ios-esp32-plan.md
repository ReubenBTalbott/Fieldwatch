# iOS port with an ESP32 radio sensor

Planning document for a fork. Nothing here is built. Nothing here has been tested on hardware. Claims that came from a web search and were not checked against a datasheet or on a bench are marked **(verify)**.

## Goal

Run Fieldwatch's signature engine, sits, map and reports on an iPhone. iOS cannot supply the radios Fieldwatch listens to, so a small pocket sensor built on an ESP32 does the listening and streams what it hears to the phone over Bluetooth LE. The idea is the same shape as a pocket Wi-Fi analyzer that talks to a phone app, but open and built on parts we choose.

Not goals:

- No use of the UniFi WiFiman Wizard. It has no public API, its Bluetooth protocol is closed, and it is a channel-energy analyzer rather than a per-AP scanner.
- No SDR, no monitor-mode Wi-Fi on the phone, no jailbreak.
- No change to Android behavior. The Android app keeps working as it does today.

## What iOS cannot do (the reason for the sensor)

| Fieldwatch feature | Android source | iPhone alone |
|---|---|---|
| Wi-Fi AP list (BSSID, SSID, vendor IEs, hidden SSID) | `WifiManager` scan results | No public API. An app can only see the network it is joined to. |
| BLE advertisements | `BluetoothLeScanner` | CoreBluetooth gives name, service UUIDs, service data, manufacturer data. |
| BLE MAC address | `ScanResult.device.address` | Not exposed. iOS gives a per-app UUID. OUI and MAC-prefix rules cannot match. |
| BLE in the background | foreground service | Needs a service-UUID filter. Names and manufacturer data are not delivered. |
| GNSS raw measurements (AGC, C/N0) | `GnssMeasurementsEvent` | Not exposed. Only fixes and accuracy. |
| Serving cell identity | `TelephonyManager.getAllCellInfo()` | Not exposed. |
| Remote ID drones | Wi-Fi NAN and BLE | BLE only, and long-range extended adverts may not be delivered (verify). |

Counts from `dist/fieldwatch-signatures-v2.json` (catalog 155, 509 signatures): 127 have only Wi-Fi rules and can never match on an iPhone. Up to 381 have at least one rule an iPhone could evaluate on BLE. The 381 is an upper bound, because a rule with no radio set could be a Wi-Fi name. About 6,000 OUI rules need the real MAC.

## Architecture

```
  radios ──► ESP32 sensor ──BLE GATT notify──► iPhone app ──► shared domain engine
  Wi-Fi 2.4/5, BLE, GNSS, cell                  CoreBluetooth       signatures, sits,
                                                CoreLocation        reports, alerts
```

The seam already exists. `WifiRadio` and `BleRadio` end by emitting an `Observation` (`domain/Models.kt`). It carries kind, MAC, name, RSSI, channel, frequency, hidden-SSID flag, service UUIDs, manufacturer id and data, raw hex, and vendor-IE OUIs. Everything after that works from that record. The sensor's job is to produce `Observation`-shaped records, and the iOS app treats the sensor as another radio source.

Two other inputs follow the same idea: GNSS epochs for `GnssInterference`, and the registered cell for the cell watch (see below).

### The phone's own BLE stays as a second source

It still hears name, service UUIDs and manufacturer data with no MAC. The sensor covers what it cannot.

### Port strategy for the shared code

- `domain/` is 52k lines and nearly pure Kotlin. Only 2 of 118 files import Android types.
- Move it to a Kotlin Multiplatform module. Replace JVM-only calls (`java.io.File`, `java.nio.ByteBuffer`, `java.util.zip`, `java.net.URI` and `URLEncoder`, `SimpleDateFormat`) and the `org.json` use in 4 files. `kotlinx.serialization` is already used in 26 files.
- The `data/` layer (PDF, SQLite, geocoder, file sharing) and the `ui/` layer (about 29k lines of Compose Material 3) are the expensive part. Decide later between Compose Multiplatform and a SwiftUI shell. Do not decide before the hardware gates below pass.

## Hardware

### Pick one MCU first, plan for two

An ESP32-S3 has one 2.4 GHz radio shared by Wi-Fi and BLE. Promiscuous capture and BLE scanning at the same time is time-sliced, and both degrade. It is also 2.4 GHz only, so it cannot see 5 GHz access points. Capture quality is the first unknown, so build the prototype on one board and measure.

| Role | Part | Why | Notes |
|---|---|---|---|
| Brain, BLE scan, BLE link to phone | ESP32-S3 | BLE 5 including LE Coded PHY and extended advertising, enough RAM, Meshtastic-class community support | 2.4 GHz Wi-Fi only |
| 5 GHz Wi-Fi capture | ESP32-C5 | Dual-band Wi-Fi 6 with a sniffer interface in ESP-IDF | One band at a time, not both. A forum post reports wrong frame types on a 5 GHz channel in ESP-IDF 5.4.2 (verify). |
| GNSS | u-blox MAX-M10S or NEO-M10S | UBX binary protocol exposes jamming and spoofing fields (below) | L1 only |
| Dual-band GNSS (upgrade) | u-blox F10 series (MAX-F10S, NEO-F10N) | L1 and L5, so the existing per-band AGC logic has two bands | Higher cost (verify) |
| Cell | LTE Cat-1 modem, Quectel or SIMCom | Serving-cell AT commands (below) | Needs a SIM for a registered cell. See power and RF notes. |

### Starting points that already exist

- **LilyGO T-Beam Supreme.** ESP32-S3FN8 (8 MB flash, 8 MB PSRAM), u-blox MAX-M10S GNSS on a selectable module (the alternative is a Quectel L76K), SX1262 LoRa we would not use, 1.3-inch OLED, IMU, BME280, AXP2101 power management and an 18650 holder. Check the module on the exact unit. Source: [LilyGO wiki](https://wiki.lilygo.cc/get_started/en/LoRa_GPS/T-Beam-SUPREME/T-Beam-SUPREME.html). Best single-board prototype: S3 plus a real u-blox GNSS plus battery and display, already integrated.
- **An ESP32-C5 dev board** added as a Wi-Fi helper, for 5 GHz.
- **A Cat-1 modem on a carrier board** (see Cell). LilyGO also sells ESP32 plus SIMCom boards. Check which modem and whether a GNSS is included before buying.

### What the owner already has

A classic ESP32 (the original chip). It is useful for step one and not for the finished sensor:

- It does 2.4 GHz Wi-Fi promiscuous capture and BLE scanning, so it can prove the capture and link design.
- It is Bluetooth 4.2 only. It cannot do BLE 5 extended advertising or the Coded PHY, so it will miss Remote ID drones that use long-range BLE and anything else sent as an extended advertisement.
- It is 2.4 GHz only, with no path to 5 or 6 GHz.

### Bands (decision: US, as many bands as are easy)

| Band | US channels (20 MHz) | Easy? | How |
|---|---|---|---|
| 2.4 GHz | 11 | Yes | Any ESP32 in promiscuous mode. |
| 5 GHz | about 25 (UNII-1, 2A, 2C, 3), some of them DFS | Yes, with an ESP32-C5 | Dual-band Wi-Fi 6 with the same sniffer interface. One band at a time, so the C5 hops across both bands. |
| 6 GHz | 59 | **No, not on an MCU today** | See below. |

Rough hop budget: about 36 channels (11 + 25) at about 150 ms each is a full pass in about 5 to 6 seconds, longer than a beacon interval, so a device is usually heard once per pass. A second C5 fixed to 5 GHz would double the 5 GHz rate. Whether the C5 can sniff DFS channels as well as others is not checked (verify).

#### 6 GHz

- No ESP32 in the C-series does 6 GHz. The C5 is 2.4 and 5 GHz. The C6 is 2.4 GHz only. Espressif's ESP32-E22 is a tri-band Wi-Fi 6E chip, but it is described as a co-processor for a host, with a secondary source listing PCIe, SDIO or USB host links. Whether it has a sniffer interface, whether a dev board is available, and what it costs are all unchecked (verify). It is not a drop-in MCU.
- 6 GHz is receive-only passive. An access point announces itself on preferred scanning channels (PSC), every fourth 20 MHz channel, so a hopper only needs the 15 PSC channels (verify the list for the US), not all 59.
- **Indirect awareness.** APs on 2.4 and 5 GHz usually advertise their co-located 6 GHz radio in a Reduced Neighbor Report element inside the beacon. A 2.4/5 GHz sensor can learn a 6 GHz BSSID and channel without hearing the 6 GHz radio. It misses 6 GHz-only networks. Add RNR parsing to the firmware and report such entries as "seen indirectly".
- **Direct capture needs a Linux sensor.** The realistic hardware is a MediaTek mt76 adapter such as the Alfa AWUS036AXML (MT7921AU class, Wi-Fi 6E) on a small Linux board. Monitor mode is listed as supported for mt76. Intel AX210 cards reportedly lose their 6 GHz channels when switched to monitor mode, so avoid those. No source I found confirms a clean 6 GHz sniff on the Alfa. It could also have kernel-version regressions in monitor mode. Treat it as a research gate, not a plan (verify on the owner's kernel with a known 6 GHz access point and Wireshark).
- A Linux sensor can serve the same GATT protocol over BlueZ, so the phone does not need to know which sensor class it is talking to.

### Prototype shopping list (tiers, no prices checked)

0. **Owned: classic ESP32.** Phase 1 capture comparison, and the first link prototype. Nothing to buy.
1. **ESP32-S3 with GNSS.** T-Beam Supreme, or an S3 dev board plus a u-blox M10 breakout. BLE 5, Wi-Fi 2.4 GHz, GNSS, battery, display. This becomes the sensor's brain: BLE scan, GNSS, cell, and the link to the phone.
2. **ESP32-C5 dev board.** Wi-Fi capture on 2.4 and 5 GHz. Connect to the S3 over UART or SPI. Optional second C5 to keep 5 GHz continuous.
3. **LTE Cat-1 modem board, SIM, LTE antenna.** See Cell.
4. **6 GHz research kit (optional).** A Linux board (a Raspberry Pi class with enough USB power) and an mt76 Wi-Fi 6E adapter, tried first on a laptop. Only buy this after the 2.4 and 5 GHz sensor works.
5. **Enclosure** with separate antenna positions for GNSS and cellular.

## GNSS on the ESP32

The ESP32 has no GNSS receiver. A u-blox module on a UART provides it. Use the UBX binary protocol, not NMEA. NMEA gives position and satellite counts, but not the fields interference detection needs.

What Fieldwatch consumes today: `GnssMonitor.kt` reduces Android's raw measurements to per-constellation, per-band buckets of AGC level and C/N0 (top-3 mean and per-satellite), then `GnssInterference.kt` watches for a change. A receiver with a UBX protocol can supply equivalents:

| Need | u-blox message | Notes |
|---|---|---|
| Fix, accuracy, time | `UBX-NAV-PVT` | Position and `hAcc` for the place logic. |
| C/N0 per satellite | `UBX-NAV-SAT` | The per-satellite buckets. |
| RF health, AGC, noise | `UBX-MON-RF` | `jamInd` indicates broadband and continuous-wave interference. u-blox lists it as replacing parts of `MON-HW` on M10. Not implemented in SparkFun's Arduino library, so poll it directly (verify). |
| Spoofing state | `UBX-NAV-STATUS` flags2 `spoofDetState`: 0 unknown, 1 none, 2 indicated | Needs multiple constellations. Cannot detect if the receiver starts under spoofing. |
| Signal security | `UBX-SEC-SIG` (class 0x27, id 0x09) | Jamming and spoofing state. Field layout from third-party docs. Check u-blox's interface description for the module's firmware (verify). |

Differences from Android to plan for:

- **Units.** u-blox AGC is a count, not Android's dB. The existing per-device profile mechanism (`GnssProfileStore`, `agcFloorDb`, `cn0FloorDb`) is the place to hold a sensor profile. Expect to collect a baseline outdoors before any threshold is trusted.
- **Single band.** The M10 is L1 only. The cross-band consistency checks Fieldwatch can do with L1 plus L5 are not available until a dual-band receiver is used.
- **This is the sensor's GNSS, not the phone's.** On iOS the phone provides no interference data at all, so the sensor's receiver is the only source. Keep the two clearly labelled so a user does not read a sensor warning as a phone warning.
- **Position stamps.** Keep using CoreLocation on the phone for "where was I when I heard it." The sensor's GNSS can also stamp records if the phone is in a bag, but pick one source per sit and record which.

## Cell on the ESP32

The ESP32 has no cellular radio. Cell needs a separate LTE modem module on a UART, with the ESP32 reading its AT interface. This is a receive-and-report feature, as on Android: read the registered cell, store it per place, warn on change. See `docs/cell-watch-requirements.md`.

What the existing cell watch stores: generation, PLMN, area code (TAC or LAC), cell id, physical cell id, channel (EARFCN, NR-ARFCN, ARFCN), signal (RSRP or equivalent) and timing advance. A modem needs to supply those fields.

| Candidate | What it offers | Caveats |
|---|---|---|
| Quectel EC25 / EG25-G family | `AT+QENG="servingcell"` returns MCC, MNC, cell id, PCI, EARFCN and TAC. Forum reports it responds even with no SIM (verify). | Neighbour cells report PCI only, because the cell id is in SIB1 and the module does not decode neighbours' SIB1 (forum report). Regional variants (EC25-A vs -E) cover different bands. Larger and hungrier than the small modules. |
| Quectel EC200U / EG800Q class | Smaller Cat-1 bis, with a "QuecCell" application note from Quectel | Read the application note for exact commands before buying. |
| SIMCom A7670 class | Cheap, found on ESP32 carrier boards | `AT+CPSI?` is the usual command. Confirm it gives TAC, cell id, PCI, EARFCN, RSRP and timing advance on the exact firmware (verify). |
| Cat-M or NB-IoT only modules | Low power | Not suitable. No 2G or 3G, narrow coverage, and the downgrade warning cannot happen. |

Decisions and risks:

- **Whose cell is it.** The cell the modem camps on, with the modem's SIM, not the phone's. The warning wording and the screen must say "sensor" so a user does not think the iPhone connected to it. An independent observer next to the phone is still useful, but it is a different claim than Android's.
- **SIM.** A registered cell needs a SIM and a plan. A cheap IoT or prepaid SIM is enough. Whether a no-SIM modem still reports a usable serving cell varies by module (verify).
- **Region and bands (US).** The US 2G and 3G networks are shut down, so the "drop to 2G or 3G" warning cannot fire on a US carrier and should not be wired for the US build. The more useful warnings are a cell this place has not used and a sudden change of cell id, PCI or area code. Pick a modem whose LTE band list covers the common US bands (verify the exact list on the datasheet: 2, 4, 5, 12, 13, 14, 66 and 71 are the ones to look for). A North America variant such as the EC25-A is the likely fit. A global variant may omit some US bands (verify).
- **5G.** Fieldwatch also stores NR cells. A Cat-1 modem sees the LTE side only. A 5G module (Quectel RM-series class) would see NR, at a higher price and power draw. Start with Cat-1.
- **SIM and carrier rules.** US carriers often only allow devices they have approved. Use an IoT or MVNO data SIM that accepts bring-your-own modems, and check the modem's band support with that carrier first (verify).
- **Self-interference.** An LTE modem transmitting next to a GNSS antenna can raise the receiver's noise floor and trigger the very warning we want to trust. Separate the antennas, test with the modem idle and active, and treat early GNSS warnings as suspect until this is measured.
- **Power.** Modem transmit bursts are far above an ESP32's draw. Budget for the burst, not the average, and do not share a rail with the GNSS.
- **Neighbour cells.** Fieldwatch only counts neighbours for diagnostics and stores the registered cell. That matches the Quectel limit above, so the missing neighbour cell id is not a blocker.

## Link protocol sketch

Keep the firmware simple and let the phone do the matching. The link is BLE GATT with notifications. Throughput is a few KB/s, enough for compact per-device summaries, not for raw frames. If it is ever not enough, the sensor can run a TCP stream on its own Wi-Fi access point instead. The Android app already has a TAK/CoT publisher (`radio/TakPublisher.kt`) that could be reused for the format.

Record types, one notification each, each with a type byte, a sequence number and a millisecond timestamp:

- `WIFI_AP` — BSSID, channel, band, RSSI, security, SSID, hidden flag, vendor-IE OUIs.
- `BLE_ADV` — address and type, RSSI, PHY, connectable flag, raw advertisement bytes.
- `GNSS_EPOCH` — fix state, `hAcc`, per-band AGC and C/N0, jamming and spoofing flags.
- `CELL` — generation, PLMN, area code, cell id, PCI, channel, RSRP, timing advance.
- `STATUS` — battery, temperature, radio states, firmware version, dropped-record counter.

A control characteristic takes start and stop, scan mode, channel list and hop dwell. Dedupe in firmware with a short per-device window so the link is not flooded in a busy place. The firmware should drop records rather than block when the link is slow, and say how many it dropped in `STATUS`.

## iOS specifics

- **Keeping the link alive.** The `bluetooth-central` background mode keeps notifications flowing to a connected peripheral, with state restoration for relaunch after the system ends the app. Confirm on a device that a pocketed phone keeps the link for a full walk (verify).
- **Location.** CoreLocation with "Always" and the location background mode is what keeps an app running reliably. Plan for the permission prompts and the battery cost.
- **Alerts.** Local notifications. No foreground-service notification as on Android.
- **No signature matching on the sensor.** The sensor sends data. The phone decides what it means, so the same RSI-1 catalog and the same user-edited signatures work on both platforms.
- **Distribution.** Apple review of a Bluetooth and Wi-Fi surveillance-detection app is a risk. Sideload is restricted. TestFlight or the paid developer program is the realistic route.

## Reuse before building

Not reviewed in depth. Read each repository and its license first. The point is to borrow capture code (channel hopping, frame parsing, BLE scanning), not their detection logic, since Fieldwatch's catalog is the detection.

- [OUI-SPY](https://github.com/colonelpanichacks/oui-spy) and [flock-you-esp32](https://github.com/simeononsecurity/flock-you-esp32) — ESP32-S3 BLE and Wi-Fi detectors. Sources disagree on whether Flock You still does BLE (verify in the repo).
- [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder/wiki/Flock-Sniff) — channel hopping and capture.
- Open Drone ID receiver code for ESP32 — for Remote ID over Wi-Fi NAN and BLE. Not reviewed.
- The Espressif [Wi-Fi driver docs](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-guides/wifi.html) cover the sniffer interface, `esp_wifi_set_promiscuous()` and its filters.

## Phases and gates

1. **Capture quality (a weekend).** Flash existing capture firmware on one ESP32-S3. In a room where an Android phone running Fieldwatch is also scanning, compare what both hear. Gate: the sensor sees at least what the phone sees, and real BSSIDs and MACs for what the phone cannot.
2. **Link.** Add a GATT notify service and the record format. Write a minimal iOS app that connects and prints decoded records. Gate: a walk with the phone in a pocket and the screen locked loses no data for the length of the walk.
3. **Coexistence.** Run Wi-Fi capture and BLE scanning together on one S3 and measure what is lost. Gate: decide between one MCU and the S3 plus C5 pair.
4. **GNSS.** Read `NAV-SAT`, `MON-RF`, `NAV-STATUS` and `SEC-SIG` from the M10. Collect an outdoor baseline, then check against a known interference test if one can be done legally. Do not transmit anything to test it. Gate: the numbers move when interference is present and are quiet when it is not.
5. **Cell.** Pick a modem for the region, read the serving cell over AT, and check the GNSS noise floor with the modem idle and active. Gate: all fields the cell watch stores are available, and the GNSS receiver is not disturbed.
6. **6 GHz (research, optional).** On a laptop first: put the mt76 adapter in monitor mode, tune a PSC channel, and confirm beacons from a known 6 GHz AP appear in Wireshark. Gate: it works on a current kernel without tricks. Only then build a Linux sensor that speaks the same GATT protocol. In parallel, add RNR parsing to the ESP32 firmware, which needs no new hardware.
7. **Shared code.** Move `domain/` to Kotlin Multiplatform. Gate: the Android app builds and behaves the same from the shared module.
8. **iOS app.** Live list, then map, then sits and reports. Decide on Compose Multiplatform versus SwiftUI with the real cost in front of us.

Steps 1 to 3 are cheap and answer the two largest unknowns. Do not start step 7 or 8 before those gates pass.

## Verification approach

No committed tests. Use the sensor and the Android app side by side, a bench capture of the link, and an outdoor walk. A throwaway script can decode link records for inspection.

## Decisions so far

- The owner has a classic ESP32 and is open to other boards. Plan: S3 plus C5, with the owned board used for step one.
- US only. This sets the channel plan, the cell bands, and drops the 2G/3G warning.
- Wants 2.4 GHz first, then 5 GHz, then 6 GHz if it can be done easily. Plan: 2.4 and 5 on ESP32, 6 GHz indirectly through RNR first, then directly through a Linux sensor if the research gate passes.

## Open questions

- Is a SIM and data plan acceptable for the cell part?
- Cat-1 (LTE only) first, or a 5G module from the start?
- Does the sensor stream to Android as well, giving real MACs on Android for the same signatures?
- Is the upstream maintainer open to an iOS port or a hardware sensor? Ask before large changes.
- Does this stay a private fork, or will it be shared?

## Naming and licensing

The upstream README says the only official builds are the ones in that repository, and that Fieldwatch is a trademark of Off Grid Pete LLC with registration pending. The source is MIT licensed, so a fork is allowed, but a distributed iOS app or sensor firmware should not use the Fieldwatch name or look like an official build. Pick a different name before sharing anything.

Check each firmware dependency's license before copying code. Some ESP32 sniffer projects are GPL, which would affect how the firmware can be shared.

## Sources

- [LilyGO T-Beam Supreme](https://wiki.lilygo.cc/get_started/en/LoRa_GPS/T-Beam-SUPREME/T-Beam-SUPREME.html)
- [ESP-IDF Wi-Fi driver, ESP32-C5](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-guides/wifi.html)
- [Quectel forum: neighbour cell id](https://forums.quectel.com/t/neighbor-cell-cell-id/36317) and [servingcell with no SIM](https://forums.quectel.com/t/at-qeng-servingcell-responds-with-details-even-when-no-sim/12244)
- [u-blox M10 SPG 5.10 interface description](https://cdn.sparkfun.com/assets/f/1/2/9/e/u-blox-M10-SPG-5.10_InterfaceDescription_UBX-21035062.pdf)
- [Espressif ESP32-E22 announcement](https://www.espressif.com/en/news/ESP32_E22_Announcement)
- [Intel community: AX210 6 GHz disabled in monitor mode](https://community.intel.com/t5/Wireless/Intel-AX210-6GHz-Channel-disabled-in-Monitor-mode-for-Ubuntu/m-p/1514881)
- [openwrt/mt76 issue 839](https://github.com/openwrt/mt76/issues/839)
- [UniFi WiFiman Wizard tech specs](https://techspecs.ui.com/unifi/other/wm-w)
