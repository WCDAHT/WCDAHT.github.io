# **FENDER \- Forensic Extraction of Navigational Data & Event Records**

FENDER is a powerful tool for extracting GPS location data from vehicle telematics binary files. It supports multiple vehicle manufacturers and provides an easy-to-use interface for forensic investigators and researchers.

## Feedback
Your input helps make FENDER better! Please share bugs, feature requests, or suggestions by [creating a GitHub Issue](https://github.com/BitEU/FENDER/issues/new). Include the diagnostic details in your test file, as well as your logs/fender.log file.

I would also appreciate any assistance with analyzing QNX systems, as all of my attempts have failed thusfar. If you have experience in this, please contact me and we can work on adding it to FENDER!

## **Table of Contents**

* [Feedback](#feedback)
* [Simple Guide](#simple-guide)  
  * [Quick Start](#quick-start)  
    * [Windows Users](#windows-users)  
    * [Python Users](#python-users)  
  * [Supported Vehicles](#supported-vehicles)  
  * [Features](#features)  
  * [Command-Line Interface (CLI)](#command-line-interface-cli)
  * [System Requirements](#system-requirements)  
* [Advanced Guide](#advanced-guide)  
  * [Architecture Overview](#architecture-overview)  
    * [Core Components](#core-components)  
  * [Module Structure](#module-structure)
  * [Technical Details](#technical-details)  
    * [Plugin Architecture](#plugin-architecture)  
  * [Decoder Specifications](#decoder-specifications)  
    * [OnStar Decoder](#onstar-decoder)  
    * [Toyota Decoder](#toyota-decoder)  
    * [Honda Decoder](#honda-decoder)
    * [Honda TLHOBINN0D1 Decoder](#honda-tlhobinn0d1-decoder)
    * [Mercedes-Benz Decoder](#mercedes-benz-decoder)
    * [BMW NBT-HDD Decoder](#bmw-nbt-hdd-decoder)
    * [Stellantis Decoder](#stellantis-decoder)
    * [Denso Decoder](#denso-decoder)
    * [Acura/Honda Telechips ec-stack Decoder](#acurahonda-telechips-ec-stack-decoder)
    * [Kia Dealer Mode Decoder](#kia-dealer-mode-decoder)
  * [Installation from Source](#installation-from-source)  
    * [Windows](#windows)  
    * [Linux/macOS](#linuxmacos)  
  * [Building Executables](#building-executables)  
    * [Windows Executable with PyInstaller](#windows-executable-with-pyinstaller)  
  * [Decoder Development](#decoder-development)  
    * [Key Methods to Implement](#key-methods-to-implement)  
  * [Data Formats](#data-formats)  
    * [GPSEntry Structure](#gpsentry-structure)  
    * [XLSX Output Format](#xlsx-output-format)  
  * [Troubleshooting](#troubleshooting)  
    * [Common Issues](#common-issues)  
* [Todo](#todo)  
* [Scoreboard](#scoreboard)
* [Contributing](#contributing)  
* [Credits](#credits)

## **Simple Guide**

### **Quick Start**

#### **Windows Users**

1. Download the latest release from the releases page.  
2. Double-click FENDER.exe to run the application.  
3. Select your decoder type from the left panel.  
4. Drag and drop your binary file or click to browse.  
5. Click "Process File" to extract GPS data.  
6. Results will be saved as an XLSX file in the same directory.

#### **Python Users**

```bash
# Install dependencies  
pip install -r requirements.txt

# Run the GUI  
python main.py

# Run in CLI mode  
python main.py --cli
```

### **Supported Vehicles**

* **OnStar Gen 10+** \- Extracts GPS reports from GM OnStar NOR/NAND images (`NORimage.bin`) and `sysinfo/*.dat` state files  
* **Toyota TL19** \- Extracts GPS data from Toyota infotainment systems (.CE0 files)  
* **Honda Telematics** \- Extracts GPS data from Honda Android eMMC images (.USER files)
* **Honda TLHOBINN0D1** \- Extracts GPS data from Honda telematics binary files (.CE0, .bin, .001 files)
* **Mercedes-Benz** \- Extracts GPS data directly from a raw Mercedes NTG5*2 head-unit image (.bin/.img/.dd/.001/.raw)
* **BMW NBT-HDD** \- Extracts GPS data from a raw BMW NBT-HDD image (.bin/.img/.dd/.001/.raw) **or** a manually-uploaded `trails.sqlite` / `trips.sqlite` (.sqlite/.db). Per-fix timestamps are reconstructed from the Path BLOB's TLV stream so each row carries its own UTC time (not just the trail BeginTime).
* **Stellantis** \- Extracts GPS data directly from a raw Stellantis vehicle eMMC/HDD image (.bin/.img/.dd/.001/.raw)
* **Denso DNNS087** \- Extracts GPS, speed, and bluetooth data from Denso and Acura Android eMMC images (.001 files)
* **Acura/Honda Telechips ec-stack** \- Extracts Bluetooth profile-connection history, and any GPS fixes surviving in coredump memory, from raw eMMC images of the Telechips TCC8031/8034 head unit used in recent Acura/Honda vehicles (.bin/.img/.dd/.001/.raw). A **different platform** from the Denso DNNS087 above: it stores plain-text service logs rather than JSON telemetry
* **Kia Dealer Mode** \- Extracts GPS data from Kia head unit dealer-mode log bundles (.tar.gz files)

### **Features**

* 🚗 Multi-manufacturer support with modular decoder architecture  
* 📍 Extracts latitude, longitude, and timestamps  
* 📊 Exports data to XLSX, JSON, and KML formats for analysis  
* 🖱️ Drag-and-drop file support  
* 💻 Both GUI and command-line interfaces  
* 🔌 Plugin architecture for easy decoder additions

### **Command-Line Interface (CLI)**

FENDER ships with an interactive CLI driven by `python main.py --cli` (or `FENDER.exe --cli` on the Windows release). Use it when:

* You're working on a headless system / over SSH where the GUI isn't an option
* You want to script extractions across multiple cases by piping stdin (see "Scripting" below)
* You're benchmarking a decoder change and want a quick repeatable harness

#### **Interactive walkthrough**

```bash
python main.py --cli
```

The CLI walks you through six prompts in order:

1. **Decoder** — numbered list (Acura Denso DNNS087 = 1, Acura/Honda Telechips ec-stack = 2, Audi MIB3 = 3, BMW NBT-HDD = 4, Honda TLHOBINN0D1 = 5, Honda Telematics = 6, Kia Control Module = 7, Kia Dealer Mode USB Copy = 8, Mercedes NTG5*2 = 9, OnStar Gen 10+ = 10, Stellantis Vehicles = 11, Toyota TL19 = 12). Order is alphabetical by decoder name, so it shifts when decoders are added.
2. **Export format** — `1` = XLSX, `2` = JSON, `3` = KML.
3. **Examiner name** — optional; embedded in the XLSX/JSON metadata sheet.
4. **Case number** — optional; embedded in the XLSX/JSON metadata sheet.
5. **Input path** — either:
   * A **raw image file** (`.bin`, `.img`, `.dd`, `.001`, `.raw`) for Stellantis / BMW NBT-HDD / Mercedes NTG5*2 — the decoder mounts every QNX6 partition inside and pulls the relevant log files or SQLite DBs (`/nav/trails.sqlite`, `/nav/trips.sqlite`, etc.) directly from the image. No need to know which partition holds them.
   * A **single binary file** for the other decoders (`.CE0`, `.USER`, `.bin`, etc.).
   * A **`.tar.gz` bundle** for Kia Dealer Mode.
6. **Filter duplicate entries?** — `y` collapses entries that agree on lat/lon (4-decimal precision), timestamp, and source.

Output filename is auto-generated as `<input-basename>_<decoder>_<YYYYMMDD_HHMMSS>.<ext>` next to the input file.

#### **Scripting**

The prompts read from stdin one line at a time, so you can pipe a here-doc to drive a non-interactive run. Example — extract Stellantis GPS from a Jeep eMMC image to XLSX with no duplicate filtering:

```bash
printf '11\n1\nYour Name\nCASE-1234\n/path/to/CFL-24-0170_EVD1_EMMC_ROM1.bin\nn\n' | python main.py --cli
```

The same shape works for BMW (decoder `4`), Mercedes (decoder `9`) and the Acura/Honda Telechips ec-stack (decoder `2`) with their respective raw image paths.

#### **Note on Stellantis / BMW / Mercedes input**

These three decoders used to accept folders (Stellantis) or loose `.sqlite` files (BMW / Mercedes). They **no longer do** — they now accept only raw images and locate the relevant files inside the image's QNX6 partitions themselves. If you have a previously-extracted partition tree, run the QNX6 partitioner in reverse (or re-image the device) before feeding it to FENDER. The motivation is forensic provenance: the decoder reads bytes directly from the image and reports the internal POSIX path (e.g. `/persistentLogs/AASXMTC/Log1` or `/nav/trails.sqlite`) as the source rather than a host-filesystem path that's outside the chain of custody.

### **System Requirements**

* Windows 10/11 (for .exe release)  
* Python 3.8+ (for source code)  
* 4GB RAM minimum  
* 500MB free disk space

## **Advanced Guide**

### **Architecture Overview**

FENDER uses a modular plugin architecture that allows for easy addition of new decoder types:

```
FENDER/  
├── main.py                # Main application entry point
├── src/                   # Source code modules
│   ├── core/             # Core components
│   │   └── base_decoder.py    # Abstract base class  
│   ├── gui/              # GUI components  
│   │   └── main_window.py     # Main GUI application
│   ├── cli/              # CLI components
│   │   └── cli_interface.py   # Command-line interface
│   └── utils/            # Utility modules
│       ├── file_operations.py
│       └── system_info.py
├── decoders/             # Decoder plugins directory  
│   ├── __init__.py  
│   ├── onstar_decoder.py  
│   ├── toyota_decoder.py  
│   ├── honda_decoder.py  
│   ├── mercedes_decoder.py  
│   ├── bmw_decoder.py
│   ├── denso_decoder.py    
│   ├── stellantis_decoder.py  
│   └── kia_decoder.py
└── requirements.txt
```

#### **Core Components**

1. **DecoderRegistry**: Auto-discovers and manages available decoders  
2. **BaseDecoder**: Abstract class defining the decoder interface  
3. **VehicleGPSDecoder**: Main GUI application using tkinter  
4. **GPSEntry**: Standard data structure for GPS points

### **Module Structure**

This section provides detailed information about the modular architecture and components:

#### **1. `main.py`**
- **Purpose**: Main entry point for the application
- **Contents**: 
  - Logging setup
  - Command line argument parsing
  - Application initialization
  - Import and execution of GUI or CLI modes

#### **2. `main_window.py`**
- **Purpose**: GUI components and user interface
- **Contents**:
  - `VehicleGPSDecoder` class - Main GUI application
  - `CustomRadiobutton` and `CustomToggleButton` classes - Custom UI widgets
  - GUI setup, styling, event handling
  - File processing workflow for GUI mode
  - Drag-and-drop functionality
  - Progress reporting and error handling

#### **3. `cli_interface.py`**
- **Purpose**: Command-line interface logic
- **Contents**:
  - `DecoderRegistry` class - Manages available decoders
  - `run_cli()` function - Main CLI workflow
  - User interaction for decoder/format selection
  - CLI-specific processing and output
  - Helper functions for CLI operation

#### **4. `file_operations.py`**
- **Purpose**: File handling and export operations
- **Contents**:
  - File validation and security functions
  - Export format writers (Excel, JSON, KML)
  - Secure file operations (temp files, copying, etc.)
  - Duplicate entry filtering
  - File path sanitization and validation

#### **5. `system_info.py`**
- **Purpose**: System information gathering
- **Contents**:
  - Hardware and OS information collection
  - Decoder integrity verification
  - Network connectivity checks
  - Permission validation
  - Extraction metadata generation

### **Technical Details**

#### **Plugin Architecture**

The application automatically discovers decoders at runtime:

1. Scans the `decoders/` directory for `*_decoder.py` files  
2. Imports modules and finds classes inheriting from BaseDecoder  
3. Registers decoders in the registry  
4. Makes them available in the GUI/CLI

### **Decoder Specifications**

#### **OnStar Decoder**

File Format: OnStar Gen 10+ NOR/NAND images - `DiskImages/NORimage.bin` in a  
Berla extraction - and the `sysinfo/*.dat` state files carved from them  
Data Location: CRLF text documents written directly to flash  
Extraction Method: Document and section parsing, with fragment recovery

**Record layout**: a document opens with a bare `[*]` line carrying
`TimeStamp` and `Version` and ends at a `0x1A` byte. `[SectionName]` lines
introduce runs of `key=value` lines. GPS fixes live in `GPSRegularReport<N>`
sections - several per document, immediately adjacent to one another - so a
report is exactly one section and no field is ever read across a section
boundary.

Report keys:

- `lat` / `lon` - coordinate, little-endian double in 1e-7 degree units  
- `utc_year` through `utc_sec` - the module's own UTC reading (`utc_sec` is a little-endian float)  
- `gps_week` / `gps_tow` - GPS week number and time of week in milliseconds  
- `elevation`, `sog`, `cog`, `hdop`, `sv_used_cnt` - motion and fix quality

**Coordinate Format**:

* Stored as eight hex bytes, space-separated or contiguous  
* Decoded as a little-endian double  
* Divided by 10,000,000 for decimal degrees

**Time**: the reported timestamp is the module's own `utc_*` reading. The
redundant `gps_week`/`gps_tow` pair sits on the **GPS** timescale, which runs
ahead of UTC by the accumulated leap seconds (18 s since 2017-01-01). It is
converted with that offset removed and surfaced in a separate cross-check
column alongside its delta from the UTC reading; a delta above a second flags
a record whose two clocks disagree.

**Fragment recovery**: reports whose `[*]` opening was overwritten but whose
`key=value` lines survived are still read. The `Read From` column records
`Document` or `Fragment` for every row, and `Times Found` counts how often an
identical record recurs in the dump.

#### **Toyota Decoder**

File Format: Toyota TL19 NAND dumps (.CE0 files)  
Data Location: Structured binary format with markers  
Extraction Method: Binary pattern matching with offsets  
Key markers:

- `loc.position` - Base location marker  
- Various longitude markers (e.g., `ong6`, `ongi5`)  
- Latitude marker: `latitud,`  
- Multiple timestamp markers

**Data Structure**:

* Fixed offsets from markers  
* Timestamps stored as Unix milliseconds  
* Coordinates as ASCII strings in binary

#### **Honda Decoder**

File Format: Honda Android eMMC images (.USER files)  
Data Location: SQLite database in Android userdata partition  
Extraction Method: Filesystem extraction using pytsk3  
Process:

1. Find userdata partition (GPT or ext4)  
2. Extract filesystem using TSK  
3. Locate crm.db in Honda telematics app data  
4. Query eco\_logs table for GPS data

**Database Schema**:

- `start_pos_lat`, `start_pos_lon` - Starting coordinates  
- `finish_pos_lat`, `finish_pos_lon` - Ending coordinates  
- `start_pos_time`, `finish_pos_time` - Timestamps

#### **Mercedes-Benz Decoder**

File Format: Raw Mercedes NTG5*2 head-unit image (.bin/.img/.dd/.001/.raw)
Data Location: `/nav/trails.sqlite` and `/nav/trips.sqlite` inside any QNX6 partition of the image
Extraction Method: QNX6 partition mount → SQLite extraction → Trails/Trips schema detection → binary Path BLOB decode with Bounding-box filtering
Process:

1. Mount every QNX6 partition discovered in the raw image (the same image typically contains 5+ QNX6 partitions; we don't require the user to know which one holds `/nav/`)
2. Locate `/nav/trails.sqlite` and `/nav/trips.sqlite` via the union-view file source; extract each to a private temp directory
3. For each extracted DB, probe the schema: Mercedes' `trails.sqlite` carries a `Trails` table with `BeginTime`/`EndTime`/`Path`/`Bounding`; Mercedes' `trips.sqlite` carries a `Trips` table with `DepartureTime`/`ArrivalTime`/`Path`/`Bounding` (and sometimes a stub `Trails` table that the decoder safely skips)
4. Decode the segmented Path BLOB (event_id 1 = GPS coordinates, lon/lat/elev as 32-bit ints); a 24-byte Bounding BLOB filters out marker-byte false positives
5. Merge results from both DBs, dedupe, and emit rows tagged with their `SourceTable` (`/nav/trails.sqlite:Trails`, `/nav/trips.sqlite:Trips`)

**Data Format**:

* Coordinates encoded as int32 (`value * 180 / 2^31`); unsigned-to-signed conversion applied per Mercedes convention
* Begin/Departure and End/Arrival times stored as Unix epoch
* `Bounding` BLOB: 4-byte magic (`01 01 01 00`) + SW (lon, lat as i32, 4 pad bytes) + NE (lon, lat as i32, 4 pad bytes) = 24 bytes

#### **Stellantis Decoder**

File Format: Raw Stellantis vehicle eMMC/HDD image (.bin/.img/.dd/.001/.raw)
Data Location: Log files at fixed paths under various QNX6 partitions inside the image (e.g. `/persistentLogs/AASXMTC/Log*`)
Extraction Method: QNX6 partition mount → glob across union view → text-mode line scan with multi-pattern matching
Key patterns:

- `SAL_SDARS_FUEL` - Navigation destination coordinates
- `NW_SOS` - Emergency call position data
- `SAL_KONA_NAVI` - Navigation system coordinates
- `GetCurrentLocAddressResponse` - Location service responses
- `JSR179InterfaceImpl` - Low-level positioning with speed data
- `NaviTelematicsDataRequest` - Telematics position reports

**Extraction Process**:

1. Mount every QNX6 partition in the raw image (typically 15+ partitions on a Stellantis dump)
2. Glob for known log-file patterns (`**/pas_debug.log.*`, `**/persistentLogs/...`, `**/Logs/**/*.log*`, etc.) across all partitions; the decoder doesn't need to know which partition holds the logs
3. Stream each matching file directly from the QNX6 image without writing it to disk; parse lines with the regex set above
4. Extract timestamps from log entries, validate coordinates, and convert to standard format
5. Sort entries chronologically; `Source_File` column carries the internal POSIX path inside the image (e.g. `/persistentLogs/AASXMTC/Log1`)

**Data Format**:

- Coordinates stored as decimal degrees in text format  
- Timestamps in various formats (`MM/DD/YYYY HH:MM:SS.mmm` or `YYYY.MM.DD HH:MM:SS,mmm`)  
- Some patterns include additional data like speed and heading

#### **Denso Decoder**

File Format: Denso and Acura Android eMMC images (.001, .bin, .CE0 files)  
Data Location: JSON-formatted telemetry data embedded in binary files  
Extraction Method: Binary pattern matching with JSON parsing  
Key patterns:

- `Navigation.Location` - GPS coordinates with accuracy and velocity data  
- `Frame.VehicleSpeed` - Vehicle speed in kilometers per hour  
- `Phone.BluetoothConnection` - Bluetooth device connection events  

**Extraction Process**:

1. Scan binary file for JSON telemetry record boundaries  
2. Extract records using regex pattern matching for timestamp and tag fields  
3. Parse JSON-formatted data from binary context  
4. Categorize data by event type (location, speed, bluetooth)  
5. Convert timestamps from ISO format to Unix epoch and UTC  
6. Validate GPS coordinates and filter invalid entries  

**JSON Record Structure**:

- `timestamp` - ISO format timestamp (e.g., `2023-12-15T14:30:25.123Z`)  
- `tag` - Event type identifier (`Navigation.Location`, `Frame.VehicleSpeed`, `Phone.BluetoothConnection`)  
- `value` - Event-specific data payload containing coordinates, speed, or device information  

**GPS Data Format**:

- Coordinates stored as decimal degrees in JSON `coordinate` object  
- Additional fields: `accuracy`, `speed`, `bearing`, `fixTime`  
- Speed data includes `kilometersPerHour` field  
- Bluetooth data includes `deviceName`, `deviceId`, `deviceAddress`, and connection `state`  

**Output Structure**:

The decoder creates separate data categories for comprehensive analysis:
- Location data with GPS coordinates and navigation details  
- Speed data with vehicle velocity measurements  
- Bluetooth data with device connection logs and states  

#### **Acura/Honda Telechips ec-stack Decoder**

File Format: Raw eMMC image (.bin/.img/.dd/.001/.raw)  
Data Location: the `log` GPT partition (plain-text service logs) and the
`coredump_log` partition (crashed-process memory)  
Extraction Method: streaming pattern match over the whole image, with absolute
byte offsets retained for every record

**This is not the Denso DNNS087 platform.** Despite also being an Acura, this
is a Telechips TCC8031/8034 ("ELP") head unit running an `ec*` service stack,
and it writes plain-text logs rather than JSON telemetry. Scanning such an
image for the DNNS087 `Navigation.Location` / `Frame.VehicleSpeed` /
`Phone.BluetoothConnection` records returns **zero** hits, so the two are kept
as separate decoders. Identify the platform from these markers:

| Marker | Meaning |
| --- | --- |
| `sysconf(env(TelechipELP))` | board environment |
| `TCC8031/8034 Board for ELPADV` | SoC / board banner |
| `model:[P0003HO1]` | head unit model code |
| `libecXml`, `libecMessage`, services named `ec*` | the service stack |

A dump with no `DNNS` string and no non-incidental `Denso` string belongs here.
(Beware of false positives when grepping for the vendor: a stock image carries
"DENSO" in the IEEE OUI table, the USB vendor-ID table, the ELF `EM_NDR1`
constant and the Wayland `ivi_application` copyright header, none of which say
anything about who built the unit.)

**Bluetooth — `ric_access.cpp:4984`.** The Bluetooth manager logs every
per-profile connection state change for every handset the vehicle ever talked
to:

```
2026/09/15 22:00:25.805884   428   917 E @ecBluetoothMgr|ric_access.cpp:4984:
    onProfileConnectionChanged: device = C8:1F:E8:A0:B5:0E, Profile = 6,
    state = 1, reason = -1, requestprofile :6.
```

Each event yields the handset MAC, the profile, the resulting state, PID/TID
and the byte offset. MACs are resolved to the friendly name and negotiated
profile set the handset advertised, recovered from the
`req:register(id(..), addr(..), name(..), profile(..))` lines in the same log.

Neither enum has a symbolic table in the firmware — the manufacturer never
shipped one — so both were derived empirically from four independent lines of
evidence across the 3,938 events in the reference image. Figures are
**unfiltered**; no selection is needed to reach the mapping.

1. **Structural.** `reason` is populated *only* when `state = 0` and is `-1`
   for states 1/2/3, with zero exceptions. A reason attaches to the outcome
   that has a cause to report — a failure.
2. **The stack's own result line** (`DMWrapper.cpp:2420`/`:2536`), same device
   within 2 s: `state 0` → `ope(Connect) result(Failed)` in **1,348 of 1,352**
   cases (99.7%); `state 1` → `result(Succeed)` (81%); `state 2` →
   `ope(Disconnect) result(Succeed)` (81%).
3. **What the HMI showed the driver** (`btdevstatus_pri(hfp(..))`): `state 0` →
   `Disconnected` 96%; `state 1` → `Connected` 97%; `state 2` →
   `Disconnecting`/`Disconnected` 91%.
4. **Decisive, and free of word-interpretation.** The HMI keeps a live
   connection register, `btdevice(curcon_hfp_pri(..), curcon_avp(..))`, holding
   the device ID currently connected or empty. Sampling it before each event
   and after a 10 s settle (it lags briefly during teardown), 3,281
   observations: a `state 1` event **never** turned the register off (0 of
   435); a `state 2` event **never** turned it on (0 of 404); a `state 0` event
   left it empty (99.5%). If `state 1` meant "connecting" and `state 2`
   "connected", `state 2` would be the event switching the register on — it
   never does.

| Profile | Meaning | State | Meaning |
| --- | --- | --- | --- |
| 1 | HFP (hands-free / calling) | 0 | **Not connected** — attempt failed |
| 5 | PBAP (phonebook access) | 1 | Connected |
| 6, 7 | A2DP/AVRCP (audio streaming) | 2 | Disconnected |
| 15 | SPP (serial port / iAP) | 3 | Disconnecting |

> **`state = 0` does not mean "was connected, then dropped."** It is a
> connection *attempt that never succeeded* — the handset was remembered and in
> range, but no link was established. It is also the single most common value
> (71% of events in the reference image), so reading it as a connection will
> dramatically overstate how often a phone was actually present in the vehicle.
> In that image one handset logged 1,164 events and connected exactly **once**.
> Sub-second `1 -> 2` pairs are duplicate notifications for one transition, not
> two events — 413 of 551 were duplicates, leaving 138 genuine sessions.

Both observed `reason` values are causes of a *failed* attempt; neither
indicates success. `reason 2` is the general case (2,742 events, all devices
and profiles) and `reason 0` is confined to SPP on a single handset (39
events). What distinguishes them is **not** established, so the decoder reports
them without inventing a mechanism. One trap when reading the 39 by hand: they
are followed by `SppCtrl::notifyConnected ... status :1`, but that method is a
*result* callback despite its name and the authoritative next line reads
`result(Failed)`.

**Timestamps are JST.** The `ec*` logger renders local wall-clock with no zone
suffix, and on this platform that clock is Japan Standard Time regardless of
the market the vehicle is sold into. The decoder converts to UTC and Unix epoch
using a fixed UTC+09:00 — JST has no daylight saving, so the offset is exact
year-round — and also reports the original local string so the as-logged value
stays visible for the chain of custody. The reading is checkable against the
data itself: re-expressing successful-connection events in the vehicle's
operating zone should leave the small hours empty, whereas a wrong zone
scatters driving across the middle of the night.

**Location.** These units stream position to the connected handset over
CarPlay/iAP (`iAPMgrStartLocationInformation(SentenceTypeAttr(GpggaGprmcPascd))`)
rather than persisting a location history, so there is usually **no stored
track to recover** — the location evidence lives on the phone. What can survive
is NMEA sitting in crashed-process memory in `coredump_log`. The decoder
recovers GGA/RMC/GLL sentences from anywhere in the image and **verifies each
sentence's own XOR checksum before reporting it**, since a coredump is
arbitrary binary and an unvalidated regex hit is not evidence of a fix. GGA
quality indicators are reported in full, so a dead-reckoning estimate
(`quality 6`) is never silently presented as a satellite fix.

**Rotated gzip archives — where most of the history actually is.** The live
text log is only a small ring at the head of the `log` partition. Everything
older has been gzipped in place, and those archives hold the overwhelming
majority of the record. The decoder finds them, inflates them and scans the
recovered text for the same events, with no extra steps.

On the reference image this is not a marginal gain:

| | live text ring | inside gzip archives |
| --- | ---: | ---: |
| Bluetooth events | 3,938 | 30,519 |
| events found *only* here | — | 26,697 |
| handsets visible | 4 | **6** |

Recovering the archives multiplied the Bluetooth record **7.8×** and exposed two
handsets that appear nowhere in the live log at all. Reading only the live ring
would have missed them entirely.

Every exported row carries a `Source` column naming the archive it came from
(or `live log`), because a decompressed byte has no single image offset. The
same line usually exists in both the live ring and whichever archive later
captured it, so events are de-duplicated on content — timestamp to the
microsecond plus pid/tid/device/profile/state/reason — not on offset. Genuine
stack duplicates differ in their timestamp and so correctly survive.

**Damaged and purged archives.** `gzip` and `zlib.decompress` raise on a
truncated member and discard the partial output with it. `src/utils/`
`deflate_recover.py` streams instead and keeps every byte decoded before the
damage: on the reference image 7 damaged members still yielded 0.6–7.1 MiB
each. `inflate_resilient()` goes further and resynchronises *past* a hard
fault onto the next DEFLATE block boundary, so the intact tail of a damaged
member is recovered too rather than being abandoned at the first error.

> **Content from a damaged member must be validated before it is believed.**
> DEFLATE has no internal error detection. Altered bytes either hit an invalid
> code (which faults) or decode into valid-but-wrong symbols (which does not),
> and only the gzip CRC catches the second case — which is precisely what a
> damaged member has lost. Measured on a real archive, **four** flipped bytes
> produced up to **3.7 MB of silently wrong output**, every byte of which the
> decoder reported as successfully decoded. The `known` bitmap distinguishes
> *decoded* from *placeholder*; it is not an integrity check.
>
> The fix is to make the record format do the certifying the stream cannot.
> The decoder screens every record recovered from a non-`COMPLETE` archive
> against the value domains the records are observed to obey — a real calendar
> date in a sane year, a plausible pid/tid, and profile/state/reason drawn from
> their known sets. Corrupted output degenerates into noise that cannot
> satisfy that, so with damage injected at four different depths this gave
> **zero false accepts while still returning every genuine record**. Records
> from CRC-verified `COMPLETE` archives are not screened, since there an
> unusual value is real data rather than corruption. It also handles the harder case of a member whose *header* is gone —
there is no gzip magic left to find, no known bit alignment and no Huffman
tables, and zlib cannot start mid-stream at all. See that module's docstring
for the method, the measured recovery rate (100.0000% of bytes it marks as
recovered were byte-exact against ground truth) and, importantly, its limits:
the most repetitive strings in a log are the *least* recoverable from a
headless stream, because repetition is exactly what gets back-referenced into
the lost prefix.

Beware of false positives when carving: a raw image contains the bytes
`1f 8b 08` by coincidence inside other compressed data. On the reference image
156 of 269 candidate headers in the `log` partition were spurious. Validating
the gzip header's reserved FLG bits and requiring a minimum decompressed size
removed all of them (the 112 genuine archives were also every one of the
1 KiB-aligned candidates).

**Reading the logs themselves — `tools/extract_logs.py`.** The decoder extracts
*events*; sometimes you want the log text. This standalone tool reassembles the
whole service log out of an image:

```bash
python tools/extract_logs.py <image> -o <outdir>
```

It writes `by-day/YYYY-MM-DD.log` (de-duplicated, time-ordered), a `MANIFEST.txt`
recording every archive with its CRC verification result, a `COVERAGE.txt`
giving per-day line counts with gaps called out explicitly, and an
`ARCHIVE_INDEX.txt` (below). It handles the three things that make this awkward:
the live ring wraps so it is not in time order; the archives overlap the ring so
naive concatenation double-counts; and two formats are interleaved, the `ec*`
service format which carries a full date and plain syslog which carries **no
year**. Syslog lines are dated by carrying forward the surrounding service-format
date and are counted separately in `COVERAGE.txt`, so an inferred date is never
mistaken for a logged one.

**Proving what was deleted — `ARCHIVE_INDEX.txt`.** The `log` partition is an
ext4 filesystem mounted at `/var/debuglog` (block size 1024, which is why
archives sit on 1 KiB boundaries), and rotation writes
`/var/debuglog/normal/log.<SEQ>_<YYYYMMDD>_<HHMMSS>.gz`. Those filenames survive
in directory entries and SELinux audit records — tiny structures in different
blocks from the 5 MiB payloads — so a purged archive routinely leaves its
**name** behind after its **contents** have been reallocated.

`<SEQ>` is a rotation counter that wraps at 100, so the named archives
reconstruct the rotation series and **a gap in the sequence is affirmative
evidence that an archive existed and has been destroyed**. That is a materially
stronger statement than "no data for that day". On the reference image: 214
rotations are named, while sequence gaps evidence **873 more** that were created
and purged — against only 112 archives whose content is still recoverable.

**Large images.** The image is streamed in overlapping 64 MiB windows rather
than read into memory, so full multi-gigabyte eMMC dumps are processed without
exhausting RAM. Byte offsets are tracked as absolute file offsets throughout,
so the offset reported for each entry is the real one.

#### **BMW NBT-HDD Decoder**

File Format: Raw BMW NBT-HDD image (.bin/.img/.dd/.001/.raw) **or** a manually-supplied `trails.sqlite` / `trips.sqlite` (.sqlite/.db)
Data Location: `/nav/trails.sqlite` and `/nav/trips.sqlite` inside any QNX6 partition of the image; for direct uploads the file is processed in place
Extraction Method: QNX6 partition mount (image inputs only) → SQLite extraction → schema detection → TLV-stream decoding of the Path BLOB with Bounding-box filtering and per-fix timestamp reconstruction
Process:

1. Mount every QNX6 partition in the raw image; the decoder probes each for `/nav/` rather than requiring the user to identify the right partition (commonly `p2` but varies by case). If the input is a `.sqlite`/`.db`, the QNX6 mount is skipped and the file is read directly — useful for working with DBs already pulled by another tool while keeping the same decode pipeline.
2. Extract `/nav/trails.sqlite` and `/nav/trips.sqlite` to a private temp directory; both are processed
3. Schema detection: `trails.sqlite` carries `Trails(BeginCoordinatedUniversalTime, EndCoordinatedUniversalTime, Path, Bounding, Length, DurationTime, ...)`; `trips.sqlite` carries the same shape under `Trips(Departure*, Arrival*, ...)`
4. Walk the Path BLOB as a d-monotone TLV stream. Each record begins with a 1-byte tag and a 4-byte cumulative-distance `d` (centimetres). GPS markers (`0x1e` = begin sample, `0x1d` = end sample) carry a 4-byte longitude + 4-byte latitude as signed int32. Time-anchor records (`0x02`) carry a 4-byte `v_ms` value — milliseconds since the trail's first GPS lock. Other tags (`0x07`, `0x15`, `0x16`, `0x17`, `0x1f`, `0x20`, `0x22`, `0x24`, `0x72`) are sized from a known table; unknown tags are resynced byte-by-byte using d-monotonicity as the validity constraint
5. For each GPS event, look up the co-located `0x02` time anchor and compute `fix_unix = BeginCoordinatedUniversalTime + (v_ms − v0_ms) / 1000`. Parking is detected when multiple `0x02` records share a `d` but `v_ms` jumps by more than 30 seconds — the decoder emits both a pre-park and a wake-up fix so the parked interval is preserved
6. Merge entries from both DBs, dedupe, and emit rows tagged with their `SourceTable` (`/nav/trails.sqlite:Trails`, `/nav/trips.sqlite:Trips`) and a per-fix `FixTime_UTC` column

**Database Schemas**:

- `TrailId` / `TripId` - Unique identifier per trail or trip
- `BeginCoordinatedUniversalTime` / `DepartureCoordinatedUniversalTime` - Unix epoch start
- `EndCoordinatedUniversalTime` / `ArrivalCoordinatedUniversalTime` - Unix epoch end
- `Length` - Total trail distance in centimetres (used to cap the TLV parser's `d` range)
- `DurationTime` - Trail duration in milliseconds (used to reject desync'd `0x02` anchors whose v_ms exceeds the real trip length)
- `Path` - Binary TLV stream of GPS samples, time anchors, and other event records
- `Bounding` - 28-byte SW/NE bounding box used as a geographic filter against marker-byte false positives

**Path Binary Format**:

* Header begins with `0a 01 01 00 01 00`. The byte at offset 0x16 discriminates between the short (0x24 → 45-byte header) and long (0x22 → 65-byte header) variants observed in the wild
* GPS coordinates encoded as signed 32-bit integers (no unsigned-to-signed cast, unlike Mercedes); formula: `decoded_value = encoded_value * 180 / 2147483647`
* `d` is cumulative distance in centimetres (matches the row's `Length` column at end-of-trail) and is strictly non-decreasing across the stream
* `v_ms` in `0x02` records is milliseconds since first GPS lock (matches `DurationTime` at end-of-trail). Berla iVE's per-fix timestamps are reproduced to within ~1 second for 99.7%+ of fixes across 1000+ validated trails

**Validating against Berla iVE**:

The decoder's accuracy was developed against Berla iVE's `journey-*.txt` exports as ground truth. Across 1000+ trails from a real case dataset, drift vs. Berla measured: p50 = 0.5 s, p90 = 1.3 s, p99 = 2.1 s, p99.9 = 7.6 s. The remaining tail is dominated by Berla emitting synthetic heartbeat fixes during long parks that aren't physically present in the Path BLOB.

#### **Honda TLHOBINN0D1 Decoder**

File Format: Honda telematics binary files (.CE0, .bin, .001 files)  
Data Location: Text-formatted GPS records embedded in binary files  
Extraction Method: Pattern matching for TIMESTAMP markers with field extraction  
Key patterns:

- `TIMESTAMP:` - Unix epoch timestamp in milliseconds  
- `LATITUDE:` - GPS latitude in decimal degrees  
- `LONG*` - GPS longitude in decimal degrees (with special character handling)  
- `ALTITUDE:` - Altitude data  
- `SPEED:` - Speed in meters per second  
- `BEARING:` - Heading/bearing information  

**Extraction Process**:

1. Scan binary file for TIMESTAMP markers using regex pattern matching  
2. Extract text blocks between consecutive TIMESTAMP markers  
3. Parse GPS data fields using flexible regex patterns  
4. Handle special characters in field names (e.g., `LONG¬` instead of `LONGITUDE`)  
5. Validate coordinates and filter invalid entries (null island, out of range)  
6. Convert Unix epoch milliseconds to UTC timestamps  

**Data Fields Extracted**:

- **Basic GPS**: Latitude, longitude, altitude, accuracy  
- **Motion**: Speed, bearing  
- **Quality**: Fix type, HDOP, VDOP, PDOP, number of satellites  
- **GNSS Systems**: GPS_SVC, GLONASS, GALILEO constellation indicators  
- **Time Components**: Year, month, day, hour, minute, GPS week, GPS TOW  
- **Metadata**: Source identifier, geodetic system, hex offset location  

**Record Format**:

- Records begin with `TIMESTAMP:` followed by Unix epoch in milliseconds  
- Each field follows the pattern `FIELD_NAME:VALUE`  
- Special characters may appear in field names due to binary corruption  
- Multiple regex patterns used to handle field name variations  
- Records are variable length, separated by next TIMESTAMP marker  

**Output Structure**:

The decoder provides comprehensive GPS telemetry with 26 columns including:
- Hex offset for binary file reference  
- Unix epoch and formatted UTC timestamp  
- Full GPS coordinates and motion data  
- Signal quality and satellite constellation information  
- Alternative timestamp components for verification  

#### **Kia Dealer Mode Decoder**

File Format: Kia head unit dealer-mode log bundles (.tar.gz files)  
Data Location: AUTOSAR DLT binaries and plain-text service dumps inside the tarball  
Extraction Method: Streaming tarball read with chunked binary regex scanning (no on-disk extraction)  
Process:

1. Open the .tar.gz with Python's `tarfile` module in streaming mode  
2. Route each member by path: `customlog/servicedump-*.log` and `dltlog/log_*.dlt`  
3. For DLT logs, slide a chunked buffer with overlap to find ASCII GPS payloads embedded in DLT verbose-mode messages  
4. For each match, walk backwards to the nearest DLT storage header (`DLT\x01` magic) to recover a per-message UTC timestamp  
5. Validate coordinates and reject the half-zero "no fix" sentinel Kia emits during cold start  

**Key Patterns**:

- `LocationService: gps <lon>, <lat>, <alt>, <speed>, <heading>, ...` - Primary GNSS fix stream from the Trimble receiver  
- `onLocationMapMatchingInfoChanged: lon=, lat=, alt=, handing=` - Map-matched position output  
- `CompassWidget ... lati:<int>, longi:<int>` - Integer fixed-point fixes (1e-6 degrees)  
- `longitude :`, `laptitude :`, `altitude :`, `time :` - LocationService snapshot inside servicedump  

**Timestamp Recovery**:

- Per-fix UTC timestamps are decoded from the 16-byte DLT storage header preceding each match (4-byte magic + LE uint32 seconds + LE uint32 microseconds + 4-byte ECU id)  
- Pre-2000 epochs are rejected to filter out RTC-not-yet-synced boots  
- Falls back to the filename's embedded `YYYYMMDD-HHMMSS` if no header is in range  

**Output Structure**:

The decoder produces 13 columns including:
- Latitude, longitude, and UTC timestamp  
- Source tag (`DLT.LocationService`, `DLT.MapMatching`, `DLT.CompassWidget`, `ServiceDump.LocationService`)  
- Altitude, speed, heading, satellite count, HDOP, PDOP  
- Timestamp source (DLT storage header / DLT filename / log line) for provenance  
- Member path and member offset (hex) inside the tarball for forensic citation  

### **Installation from Source**

#### **Windows**

```bash
# Clone repository  
git clone https://github.com/BitEU/fender.git  
cd fender

# Install dependencies  
pip install -r requirements.txt

# Run application  
python main.py
```

#### **Linux/macOS**

```bash
# Clone repository  
git clone https://github.com/BitEU/fender.git  
cd fender

# Install dependencies  
pip install -r requirements.txt

# Install system dependencies for pytsk3  
# Ubuntu/Debian:  
sudo apt-get install libtsk-dev

# macOS:  
brew install sleuthkit

# Install pytsk3  
pip install pytsk3

# Run application  
python main.py
```

### **Building Executables**

#### **Windows Executable with PyInstaller**

```bash
# Run build.bat
build.bat

# Output will be in dist/main_.exe
```

### **Decoder Development**

See the Development Tutorial for detailed instructions on creating new decoders.

#### **Key Methods to Implement**

1. `get_name()` - Decoder display name  
2. `get_supported_extensions()` - File extensions list  
3. `extract_gps_data()` - Main extraction logic  
4. `get_xlsx_headers()` - Column headers for output  
5. `format_entry_for_xlsx()` - Format GPS data for Excel

### **Data Formats**

#### **GPSEntry Structure**

```python
@dataclass  
class GPSEntry:  
    lat: float              # Latitude in decimal degrees  
    long: float             # Longitude in decimal degrees  
    timestamp: str          # ISO format timestamp  
    extra_data: Dict[str, Any]  # Decoder-specific metadata
```

#### **XLSX Output Format**

Each decoder can define custom columns, but typically includes:

* Latitude/Longitude coordinates  
* Timestamp information (per-fix where the source format carries it — e.g. BMW NBT-HDD emits a `FixTime_UTC` column alongside the trail-level Begin/EndTime)
* Decoder-specific metadata  
* Hex representations (for debugging and data verification)

### **Troubleshooting**

#### **Common Issues**

**"No decoders found" error**

- Ensure `decoders/` directory exists  
- Check that decoder files end with `_decoder.py`  
- Verify Python path includes the application directory

**Honda decoder not working**

- Install `pytsk3` library  
- Ensure you have a valid Android eMMC image  
- Check that the image contains a userdata partition

**Large file processing**

- Files over 4GB may require 64-bit Python  
- Ensure sufficient RAM (8GB+ recommended for large files)  
- Consider using CLI mode for better performance

**Windows Defender warnings**

- Add exception for `FENDER.exe`  
- Or build from source yourself


## **Todo**

* Add QNX support
* Plotting points on an interactive map
* Include more data than just timestamps and geolocation
* Batch processing
* Implement anomoly detection to flag any rows that arent in line eith the rest of the data
* Make this program compliant with leading guidelines (ISO 27037? NIST 800-86?)
    * NIST 800-86
        * Need more contextual reporting (offsets, file paths, etc)
* Improve unit testing
* Input sanitization
* Memory efficient processing
* Make test files publically available

## **Scoreboard**

This is the current tally of vehicles supported by FENDER. This contains the most common vehicles in the United States.

<br>

Fully supported vehicles:

* Toyota Group
  * Toyota
  * Lexus
* Honda Motor Co
  * Honda
  * Acura
* General Motors
  * GMC
  * Chevrolet
  * Buick
  * Cadillac

<br>

Vehicles with partial (parse from file/folder, not disk image) support:

* Hyundai Group
  * Kia (dealer-mode USB log bundle only)

<br>

Currently unsupported:

* Nissan Motor Corp
  * Nissan
  * Infiniti
* Hyundai Group
  * Hyundai
* Ford Motor Company
  * Ford
  * Lincoln
* Volkswagen Group
  * Volkswagen
  * Porsche
  * Audi
* Volvo
* Tesla

## **Contributing**

1. Fork the repository  
2. Create a feature branch  
3. Add your decoder to `decoders/`  
4. Include test files for validation. If you are unable to publically supply them due to sensitive content or an ongoing investigation, please contact sschiavone@pace.edu.
5. Submit a pull request

## **Credits**

1. This project includes images created by [Iconoir](https://iconoir.com/). Copyright 2025 Iconoir
