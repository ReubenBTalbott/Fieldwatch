# iOS port with an ESP32 radio sensor

Planning document for a fork. Nothing here is built. Nothing here has been tested on hardware. Claims that came from a web search and were not checked against a datasheet or on a bench are marked **(verify)**.

## Goal

Run Fieldwatch's signature engine, sits, map and reports on an iPhone. iOS cannot supply the radios Fieldwatch listens to, so a small pocket sensor built on an ESP32 does the listening and streams what it hears to the phone over Bluetooth LE. The idea is the same shape as a pocket Wi-Fi analyzer that talks to a phone app, but open and built on parts we choose.

Not goals:

- No use of the UniFi WiFiman Wizard. It has no public API, its Bluetooth protocol is closed, and it is a channel-energy analyzer rather than a per-AP scanner.
- No SDR, no monitor-mode Wi-Fi on the phone, no jailbreak.
- No Android development. This fork is iOS only. The Android module stays in the tree so upstream changes (new signature catalogs land often) can still be merged. The owner has an Android phone for bench testing only. It is a reference that stays at the desk, never carried, and the product is never designed around it.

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

## Lower-cost routes

The first sensor design priced out at roughly $55 to $65 plus an S3 board, and more with cell. Two ways to cut that.

### Route A: a spare Pixel as the sensor, running the unmodified upstream app

The owner has Pixel 4 phones and possibly a Pixel 5. Stock Android on one of them can run the upstream Fieldwatch APK as it is today, with no SIM, no development and no cost beyond a power bank and a printed case.

What a Pixel already gives:

- Wi-Fi AP scanning on 2.4 and 5 GHz (both phones are Wi-Fi 5 class, so no 6 GHz) and BLE with real MACs. This is exactly what the Android app was written against, so every signature in the catalog (509 today) works, and catalog updates arrive through the normal app update.
- Raw GNSS measurements. Sources list both the Pixel 4 and Pixel 5 as dual-frequency (L1 and L5), the Pixel 4 after a post-launch update (verify on the owner's units with a GNSS test app). The app's GNSS interference watch is written for exactly this. It removes the $41 to $60 GNSS board from the plan.
- Cell: the app reads the registered cell only. With no SIM there may be no registered cell, so expect no cell watch (verify).
- Its own battery, charging, and radios. Nothing to design.

How it reaches the iPhone with no Android development: the app already publishes sightings as CoT (TAK) messages over UDP, with the host and port as settings. It sends watchlist or signature-matched devices, a GNSS interference line and a cell line. A UDP unicast to the iPhone on a shared network, such as the iPhone's Personal Hotspot with the Pixel joined to it, would carry them. This needs checking on the bench:

- Whether a Pixel keeps scanning Wi-Fi while joined to a hotspot (it should).
- Whether iOS can receive the stream with the app in the background. A sleeping iOS app does not keep a UDP listener alive, so this likely needs the same Always-location trick as the ESP32 plan (verify). Unicast avoids the multicast entitlement iOS requires.
- Whether the existing iOS app iTAK can show the markers with no code written (verify). That would be a zero-cost first test.

What this route changes about the iOS app: the Pixel runs the signature engine, so the iOS app can start as a thin viewer and alerter. It does not need the Kotlin Multiplatform port of `domain/` at first, and it does not have to keep up with upstream catalog and engine changes. That is a large cut in the work and in what the owner has to maintain. The price is that only what the app chooses to publish reaches the iPhone. Sits, reports, filters, and the full list stay on the Pixel and can be reviewed at a desk, for example over `scrcpy` from a laptop.

Limits compared with an ESP32:

- Android throttles Wi-Fi scans (a few per couple of minutes in the foreground, and much less in the background). The app already works around this, and there is a developer option that turns the throttling off. A scan every 30 seconds or so is the practical pace.
- It is a phone: heavier, more power, and it must be configured once on its screen. A used battery may be weak.
- No raw frames, no probe-request capture. The upstream app does not use them either.
- Pixel 4 and 5 are Wi-Fi 5. A phone with Wi-Fi 6E would be the cheap way to see 6 GHz access points (FCC filings show the Pixel 6 series supports it; no 6 GHz scan results were found, so verify, and price a used one if wanted).

Do not strip the phone. Taking the screen and parts out saves size and nothing else: a phone with the screen off draws very little, the battery is the part that matters, and opening a Pixel 4 or 5 risks the battery and the flex cables. Use a printed case around the whole phone, and control it by USB or Wi-Fi.

### Route A2: postmarketOS or Alpine on the Pixel (not recommended)

Replacing Android with postmarketOS (Alpine-based) gives up the thing that makes Route A cheap, the working app. It would need a scanner written against BlueZ and `iw` instead. The Pixel 4 (google-flame) has a postmarketOS page in the "testing" category (USB networking is marked working in the snippet found). I could not read its Wi-Fi, Bluetooth and GNSS rows, and I found no Pixel 5 (redfin) page. Even if Wi-Fi scanning and BLE work, nothing is gained that the unmodified Android app does not already do. The only reasons to go this way are a smaller idle footprint or custom raw capture, and monitor mode on these chips is not promised. Revisit only if Route A fails.

### Route B: a single ESP32-C5 board, no GNSS

An ESP32-C5 board alone covers 2.4 and 5 GHz Wi-Fi capture and BLE 5 (its ESP-IDF docs list the Coded PHY and advertising extensions as supported, though scan behavior for extended adverts was not confirmed). That removes the separate S3. Drop the GNSS board too, since the iPhone's own location stamps each record and the sensor's GNSS only matters for interference detection. The core sensor is then about $8 (LilyGO T7-C5) to $15 (ESP32-C5-DevKitC-1), plus a battery or power bank. GNSS and the S3 come back later only if the first results justify them.

### Cost ladder

| Route | Cash cost | What the iPhone gets | Work |
|---|---|---|---|
| A, Pixel + upstream app | about $0 plus a case and power bank | Detections, GNSS warnings (dual-frequency raw data), markers on a map | Low. Bench-check the link. Thin iOS viewer. |
| B, one ESP32-C5 | about $8 to $15 | Raw observations, full signature engine on the phone | High. Firmware, GATT link, Kotlin Multiplatform port, full iOS app. |
| Original plan, S3 + C5 + GNSS | about $55 to $65 plus S3 board | Same as B, plus sensor GNSS | Highest. |

Routes A and B are not exclusive. A Pixel can act as the reference and as the first sensor while the ESP32 is built, and the CoT link is one more source the iOS app can read.

## Hardware

### Pick one MCU first, plan for two

An ESP32-S3 has one 2.4 GHz radio shared by Wi-Fi and BLE. Promiscuous capture and BLE scanning at the same time is time-sliced, and both degrade. It is also 2.4 GHz only, so it cannot see 5 GHz access points. Capture quality is the first unknown, so build the prototype on one board and measure.

| Role | Part | Why | Notes |
|---|---|---|---|
| Brain, BLE scan, BLE link to phone | ESP32-S3 | BLE 5 including LE Coded PHY and extended advertising, enough RAM, Meshtastic-class community support | 2.4 GHz Wi-Fi only |
| 5 GHz Wi-Fi capture | ESP32-C5 | Dual-band Wi-Fi 6 with a sniffer interface in ESP-IDF | One band at a time, not both. A forum post reports wrong frame types on a 5 GHz channel in ESP-IDF 5.4.2 (verify). |
| GNSS (recommended) | u-blox NEO-F10N on a breakout | L1 and L5, so the per-band AGC logic has two bands. UBX binary protocol (below). | Check that the F10 firmware has the same `MON-RF` and spoofing messages as the M10 (verify). |
| GNSS (integrated alternative) | u-blox MAX-M10S, as on the T-Beam Supreme | Already on the board with a battery and display | L1 only |
| Cell | Deferred. No SIM. | See Cell | Left open for later by decision. |

### Starting points that already exist

- **LilyGO T-Beam Supreme.** ESP32-S3FN8 (8 MB flash, 8 MB PSRAM), u-blox MAX-M10S GNSS on a selectable module (the alternative is a Quectel L76K), SX1262 LoRa we would not use, 1.3-inch OLED, IMU, BME280, AXP2101 power management and an 18650 holder. Check the module on the exact unit. Source: [LilyGO wiki](https://wiki.lilygo.cc/get_started/en/LoRa_GPS/T-Beam-SUPREME/T-Beam-SUPREME.html). Best single-board prototype: S3 plus a real u-blox GNSS plus battery and display, already integrated.
- **An ESP32-C5 dev board** added as a Wi-Fi helper, for 5 GHz.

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

### Prototype shopping list and prices

Prices are from a single web search each, in USD, and will have moved. They are for sizing, not for ordering. Anything not listed was not priced.

| Tier | Part | Price seen | Notes |
|---|---|---|---|
| 0 | Owned classic ESP32 | owned | Step 1 capture and link only. |
| 1 | ESP32-S3 dev board | not priced | Any S3 board with USB. The brain: BLE scan, GNSS, phone link. |
| 1 alt | LilyGO T-Beam Supreme (S3 + MAX-M10S + 18650 holder + OLED) | about $37 on LilyGO, about $60 at a US reseller, by variant | Skips the separate GNSS and battery work. L1 only. LoRa part unused. |
| 1 | SparkFun GNSS L1/L5 Breakout, NEO-F10N, SMA | about $41.50 | Dual-band GNSS. Needs an external antenna (not priced). Cheaper than the M10S breakout. |
| 1 alt | SparkFun GNSS Breakout, MAX-M10S | about $45.95 | L1 only. |
| 1 alt | SparkFun DAN-F10N dual-band breakout | about $59.95 | F10 family with an antenna switch. |
| 2 | ESP32-C5-DevKitC-1 | about $15 | 2.4 and 5 GHz capture. |
| 2 alt | LilyGO T7-C5 | about $8 | Cheaper C5 board. Check the pinout for the UART link to the S3. |
| 4 | 6 GHz research kit: Linux board plus an mt76 Wi-Fi 6E adapter | not priced | Only after the 2.4 and 5 GHz sensor works. |
| 5 | Enclosure, GNSS antenna, battery, cables | not priced | |

Rough core cost, S3 board plus the L1/L5 GNSS breakout plus a C5 board, before antenna and enclosure: about $55 to $65 plus the S3 board. The T-Beam route is lower if L1 is enough. **See Lower-cost routes: a single C5 board with no GNSS is about $8 to $15, and a spare Pixel running the upstream app is about $0. Treat the rows above as the full build, not the starting point.**

Tier 3, cell, is on hold. Its prices are in the Cell section so the decision can be made later.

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

**Decision: no SIM in the sensor, and cell is left open for later.** The firmware and link keep a reserved `CELL` record type so it can be added without changing the protocol. Nothing else in the plan depends on it.

The ESP32 has no cellular radio. Reading the serving cell needs a separate LTE or 5G modem module, normally on USB or UART, with the ESP32 reading its AT interface. This is a receive-and-report feature, as on Android: read the camped cell, store it per place, warn on change. See `docs/cell-watch-requirements.md`.

What the existing cell watch stores: generation, PLMN, area code (TAC or LAC), cell id, physical cell id, channel (EARFCN, NR-ARFCN, ARFCN), signal (RSRP or equivalent) and timing advance.

### Can it work with no SIM

Possibly, and this is the first thing to test before buying a modem. A modem with no SIM can usually camp on a cell in limited-service mode, for emergency calls. A Quectel forum thread says `AT+QENG="servingcell"` responds with details even with no SIM (verify on the exact module and firmware). If it does:

- The sensor reports the cell it camped on, not a cell it is registered to. It will pick a cell by signal strength, not by the owner's carrier, so the "usual cell at this place" baseline is the strongest cell of any carrier, which can change more often than a registered cell.
- It cannot say anything about the phone's cell. The warning wording must say "sensor".
- A modem may not give timing advance or RSRP without registration (verify).
- A network scan command that lists operators usually does not need a SIM, but lists carriers rather than cells (verify).

The no-SIM test costs one modem and an afternoon. If limited-service camping reports stable cell ids, cell can be built with no SIM. If not, cell stays out.

### Modem prices seen, if cell is added

| Option | Price seen | Covers | Notes |
|---|---|---|---|
| Quectel EC21-A mini PCIe (LTE Cat 1) | about $99 | Bands 2, 4, 12 only | Misses 13, 14, 66, 71, so poor US coverage. |
| Quectel EC25-A mini PCIe (LTE Cat 4) | about $45 (open-box eBay), $99 and $149 (resellers) | North America LTE | EC25-A is Cat 4, not Cat 1. Confirm the band list on the datasheet. |
| Quectel RM520N-GL 5G, M.2 module only | about $245 to $272 new | 5G sub-6, sees NR cells | Needs an M.2 to USB board, antennas and a power budget (not priced). |

These are mini PCIe or M.2 modules. They speak USB, not a plain UART, so the S3 would need its USB host port and a driver for the modem's AT port. ESP-IDF has modem support for Quectel USB modems, but check it on the exact module (verify). Small UART modules (EC200U, EG800Q, SIMCom A7670 class on carrier boards) are the other route, with different band coverage. Check each against the US band list before buying.

Decisions and risks if cell is added later:

- **Whose cell is it.** The cell the modem camps on, not the phone's. Label it "sensor" everywhere.
- **US.** US 2G and 3G are shut down, so the "drop to 2G or 3G" warning cannot fire and should not be wired for the US build. The useful warnings are a cell this place has not used and a change of cell id, PCI or area code.
- **5G.** Fieldwatch also stores NR cells. A Cat 1 or Cat 4 modem sees the LTE side only.
- **Self-interference.** A modem transmitting next to a GNSS antenna can raise the receiver's noise floor and trigger the warning we want to trust. A no-SIM modem transmits much less, but test it. Separate the antennas and test idle and active.
- **Power.** Modem bursts are far above an ESP32's draw. Budget for the burst, and do not share a rail with the GNSS.
- **Neighbour cells.** Fieldwatch only counts neighbours for diagnostics. Quectel modules report PCI only for neighbours, which matches.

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

0. **Pixel bench test (an evening, no cost).** Install the upstream APK on a spare Pixel, with no SIM. Confirm it scans, matches signatures, and shows GNSS data. Turn on its TAK output, point it at a laptop on the same network, and look at the CoT it sends. Gate: the detections are useful and the stream carries what an iPhone viewer needs. If this passes, Route A can be the first sensor and Steps 1 to 6 become optional.
1. **Capture quality (a weekend).** Flash existing capture firmware on one ESP32-S3. Compare against two references in the same room. The Android phone running the upstream Fieldwatch APK shows what the app itself would report, including which signatures match. A Linux laptop (`iw dev <interface> scan` for access points, `bluetoothctl` for BLE with real MACs) is the neutral check. The classic ESP32 you own is enough for this. Gate: the sensor sees at least what the Android phone and the laptop see on 2.4 GHz and on BLE, and the same signatures match when its records are fed through the engine.
2. **Link.** Add a GATT notify service and the record format. Write a minimal iOS app that connects and prints decoded records. Gate: a walk with the phone in a pocket and the screen locked loses no data for the length of the walk.
3. **Coexistence.** Run Wi-Fi capture and BLE scanning together on one S3 and measure what is lost. Gate: decide between one MCU and the S3 plus C5 pair.
4. **GNSS.** Read `NAV-SAT`, `MON-RF`, `NAV-STATUS` and `SEC-SIG` from the M10. Collect an outdoor baseline, then check against a known interference test if one can be done legally. Do not transmit anything to test it. Gate: the numbers move when interference is present and are quiet when it is not.
5. **Cell (on hold, no SIM).** If revisited: test one modem with no SIM and see whether limited-service camping reports stable cell ids. Gate: stable ids and no disturbance to the GNSS receiver. If not, drop cell.
6. **6 GHz (research, optional).** On a laptop first: put the mt76 adapter in monitor mode, tune a PSC channel, and confirm beacons from a known 6 GHz AP appear in Wireshark. Gate: it works on a current kernel without tricks. Only then build a Linux sensor that speaks the same GATT protocol. In parallel, add RNR parsing to the ESP32 firmware, which needs no new hardware.
7. **Shared code.** Add a Kotlin Multiplatform target for `domain/` so it compiles for iOS. Keep the files in place so upstream merges stay easy. Gate: the upstream domain tests, which already exist in `app/src/test`, pass against the iOS target, and the stock catalog loads with 509 signatures. No new tests are added.
8. **iOS app.** Live list, then map, then sits and reports. Decide on Compose Multiplatform versus SwiftUI with the real cost in front of us.

Step 0 is free and may make the next steps unnecessary. Steps 1 to 3 are cheap and answer the two largest unknowns for the ESP32 route. Do not start step 7 or 8 before those gates pass.

## Verification approach

No committed tests. Compare the sensor against a Linux laptop on the bench, capture the link for inspection, and walk outdoors with the phone in a pocket. Use the Android phone running upstream Fieldwatch as the behavior reference on the bench, for example to confirm that the same advertisement triggers the same signature on both. Rely on upstream's existing domain tests for the shared code. A throwaway script can decode link records.

## Decisions so far

- The owner has a classic ESP32 and is open to other boards. Plan: S3 plus C5, with the owned board used for step one.
- US only. This sets the channel plan and the cell bands, and drops the 2G/3G warning.
- No SIM in the sensor. Cell is deferred and may be dropped. Prices for modems are recorded for later.
- iOS only. Android is not a target. An Android phone is available as a bench reference and is never carried.
- Wants 2.4 GHz first, then 5 GHz, then 6 GHz if it can be done easily. Plan: 2.4 and 5 on ESP32, 6 GHz indirectly through RNR first, then directly through a Linux sensor if the research gate passes.

## Open questions

- Does the Pixel bench test (step 0) pass, so Route A can be the first sensor? If so the GNSS board is not needed.
- If the ESP32 route goes ahead: a single C5 with no GNSS, or the full S3 + C5 + GNSS build?
- Is the sensor battery-powered in a pocket, or carried on a pack with a power bank?
- Is the upstream maintainer open to an iOS port or a hardware sensor? Ask before large changes.
- Does this stay a private fork, or will it be shared?

## Naming and licensing

The upstream README says the only official builds are the ones in that repository, and that Fieldwatch is a trademark of Off Grid Pete LLC with registration pending. The source is MIT licensed, so a fork is allowed, but a distributed iOS app or sensor firmware should not use the Fieldwatch name or look like an official build. Pick a different name before sharing anything.

Check each firmware dependency's license before copying code. Some ESP32 sniffer projects are GPL, which would affect how the firmware can be shared.

## Sources

- [LilyGO T-Beam Supreme](https://wiki.lilygo.cc/get_started/en/LoRa_GPS/T-Beam-SUPREME/T-Beam-SUPREME.html)
- [ESP-IDF Wi-Fi driver, ESP32-C5](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-guides/wifi.html)
- [postmarketOS Pixel 4 (google-flame) page](https://wiki.postmarketos.org/wiki/Google_Pixel_4_(google-flame))
- [ESP32-C5 BLE feature support status](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-guides/ble/ble-feature-support-status.html)
- [Android raw GNSS measurements](https://developer.android.com/guide/topics/sensors/gnss)
- [SparkFun GNSS L1/L5 Breakout, NEO-F10N](https://www.sparkfun.com/products/24114)
- [SparkFun GNSS Breakout, MAX-M10S](https://sparkfun.com/products/18037)
- [ESP32-C5-DevKitC-1 price, Hackster](https://www.hackster.io/news/espressif-s-dual-band-esp32-c5-finally-lands-on-the-15-esp32-c5-devkitc-1-development-board-549233d8db52)
- [Waveshare RM520N-GL](https://waveshare.com/wiki/RM520N-GL)
- [Quectel EC25 mini PCIe](https://www.quectel.com/product/lte-ec25-mini-pcie-series/)
- [Quectel forum: neighbour cell id](https://forums.quectel.com/t/neighbor-cell-cell-id/36317) and [servingcell with no SIM](https://forums.quectel.com/t/at-qeng-servingcell-responds-with-details-even-when-no-sim/12244)
- [u-blox M10 SPG 5.10 interface description](https://cdn.sparkfun.com/assets/f/1/2/9/e/u-blox-M10-SPG-5.10_InterfaceDescription_UBX-21035062.pdf)
- [Espressif ESP32-E22 announcement](https://www.espressif.com/en/news/ESP32_E22_Announcement)
- [Intel community: AX210 6 GHz disabled in monitor mode](https://community.intel.com/t5/Wireless/Intel-AX210-6GHz-Channel-disabled-in-Monitor-mode-for-Ubuntu/m-p/1514881)
- [openwrt/mt76 issue 839](https://github.com/openwrt/mt76/issues/839)
- [UniFi WiFiman Wizard tech specs](https://techspecs.ui.com/unifi/other/wm-w)
