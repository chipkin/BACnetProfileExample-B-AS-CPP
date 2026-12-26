# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Updated to CAS BACnet Stack 6.x `1cafa459` (6.4.0, 2026-12-25); no example code
  changed. The PICS Firmware Revision is now 6.4.0.0.
- **VeriBACnet project** refreshed on stack 6.4.0: 52 tests selected, was 51. The run on 2026-12-25 (VeriBACnet 0.22.0, unattended): 35 PASS, 17 SKIP, 0 FAIL.
  `tests/veribacnet/RESULTS.md` still describes an earlier run.

## [1.2.0] - 2026-12-09

### Added

- **`--dcc-password <text>`** sets the DeviceCommunicationControl password at
  start-up (default "", none required), as in the rest of the series; `--help`
  lists it, and the console says when one is set (never what it is). It replaces
  the `DCC_PASSWORD` constant and the local `PasswordAccepted()`: the check is
  `CASExampleHelper::PasswordMatches()`.
- **Wire Test `tests/dcc_test.py`:** wrong or missing password refused with
  SECURITY / `password-failure`, deprecated `disable` refused with
  `service-request-denied`, `disable-initiation` and `enable` accepted, and no
  password required when none is set.

### Changed

- `common/` updated to 3.7.0 (shared password check, `--help` hook).
- `tests/discovery_test.py` names the Network Port properties it checks instead
  of citing tracker issue numbers.

- Updated to CAS BACnet Stack 6.x `343774c8` (6.3.0, 2026-12-09). The PICS
  Firmware Revision is now 6.3.0.0, and the VeriBACnet project (device snapshot,
  EPICS and IUT description) is re-captured from the 6.3.0 build.
- **README** in the series' section order, with links to bacnetstack.com (the
  B-AS profile, each BIBB, building, presets, troubleshooting,
  DeviceCommunicationControl, the references) and the regenerated profile
  table. The Blocked Example note is short and says what a client sees: an
  AuthRequest is answered with a Reject (`unrecognized-service`). The
  DeviceCommunicationControl section moved under "The scenario". The Build
  section says why there is no `STACK_OPTION_PROFILE_B_AS` preset to use.
- **main.cpp** sections numbered 1..4 by what they do; the header names
  `--deviceName` and no longer names a stack commit; the property-callback,
  Network Port and run-loop comments link the matching bacnetstack.com pages.
- **TODO, TUTORIAL, PICS, tests/README, AGENTS:** plain words ("the stack's
  public API"), no private stack links, internal stack names, test-tool runs or
  history notes; the stack-header check moved to AGENTS.md. `docs/plan.md`
  removed.
- `common/` 3.7.0 also keeps the device clock it hands the stack
  (`SetClockOffsetSeconds`, `GetDeviceTime`), for the examples that execute
  TimeSynchronization; this example does not, so nothing changes here.
- `wiretest/` (the series' shared test harness) updated from 0.6.0 to 0.7.0. It
  only adds helpers; the Wire Tests are unchanged.
- CI: the checkout no longer leaves the access token in `.git/config`
  (`persist-credentials: false`). The Wire Tests step is named "Wire Tests": it
  runs every script in `tests/`, not only discovery.
- docs/PICS.md gives Firmware Revision 6.1.2.0, the stack this example is built
  on.

### Fixed

- The DeviceCommunicationControl comment no longer says an unset `errorCode`
  goes out as `success`: the stack presets SECURITY / password-failure.
- The dead Network Port `APDU_Length` branch in `GetPropertyUnsignedInteger`
  is removed: the stack answers it.
- The Get-callback comment and TUTORIAL no longer say a declined
  `Object_Name` reads "undefined" (it reads `Object <type>,<instance>`).
- **The VeriBACnet project matches this build again**, so its 7.1.1 and 7.1.3
  pass (they failed). The device snapshot is re-captured; the EPICS and IUT
  description give Firmware_Revision 6.1.2.0 (they had 6.0.23.0), and the EPICS
  lists the Network Port's BBMD_Accept_FD_Registrations,
  BBMD_Broadcast_Distribution_Table and BBMD_Foreign_Device_Table, which stack
  6.1.2 lists on every BACnet/IP port it can make a BBMD (Table 12-71.3,
  footnote 4).

## [1.1.1] - 2026-11-02

Built on CAS BACnet Stack 6.x (`1e7dffe2b`).

This is still a **Blocked Example**, blocked on
[chipkin/cas-bacnet-stack#2043](https://github.com/chipkin/cas-bacnet-stack/issues/2043):
it does not answer AuthRequest and issues no tokens.

### Changed

- **CAS BACnet Stack updated** to 6.x (`1e7dffe2b`). At this version the stack
  no longer gives the example an address for a broadcast it sends on its own,
  such as the I-Am that answers a Who-Is; the vendored helper chooses it (next
  item).
- **Vendored `common/` updated to 3.6.1.** A broadcast the stack sends without
  a destination address (a network layer message, or an unconfirmed I-Am or
  I-Have) is broadcast on the subnet and also sent unicast to the last client
  heard from on another UDP port of the same host, so a tool running beside
  the example still hears the answer. Event notifications and BBMD-forwarded
  messages are not copied. See `common/CHANGELOG.md`.
- **README and PICS** name the new stack version; the profile example table is
  the same in every example, with the five blocked examples marked with their
  open stack issue.
- **TODO.md** brought up to date for this version.

## [1.1.0] - 2026-10-27

This is a **Blocked Example**. The CAS BACnet Stack cannot yet issue access tokens
(AA-AS-B, ANSI/ASHRAE 135-2024 K.9.5 / L.14.1) through its customer interface. See
the note at the top of the README.

- **Does today:** a discoverable BACnet/IP device that serves its Device, Network
  Port and three sensor objects. It answers ReadProperty, Who-Is/I-Am, Who-Has/I-Have
  and DeviceCommunicationControl (the profile's data-sharing and device-management
  base).
- **Does not do today:** it does not answer AuthRequest (a client gets Reject,
  unrecognized-service), issues no tokens, and AA-AS-B is not claimed in the PICS.

Built on CAS BACnet Stack 6.x (`69b6249f`, 6.0.23).

### Added

- **`--deviceName <text>`** sets the Device's `Object_Name` at start-up. The default
  is unchanged. `--help` lists the option, no longer lists a `--dcc-password`
  option the example never read, and `--xml` (print each frame as XML) now works.
- **Automated discovery self-test** under `tests/` reads every property of every
  object.
- **TUTORIAL.md** (extending the example, troubleshooting) and **docs/PICS.md**
  (Annex A style).

### Changed

- **Device renamed** from "Rainbow" to "Chipkin Example B-AS" so examples on one
  network can be told apart. Object names such as "Bronze" are unchanged.
- **Build now compiles the stack source directly into the executable**:
  `cmake -B build -S .` then `cmake --build build --config Release` on every
  platform; the separate static-library step is gone.
- **Protocol_Revision is 30** and segmentation is `segmented-both`.
- **PICS Database_Revision is 5**, as the stack counts the objects added at start-up
  (cl. 12.11).
- The AA-AS-B BIBB is named as Annex K.9.5 names it, "Authorization Server - B".

### Fixed

- **Application_Software_Version and Firmware_Revision** report the real build
  version and stack version instead of a fixed "1.0.0".
- **Requests no longer go unanswered on Windows** in rare timing cases (shared
  `common/` 3.5.0).

## [1.0.0] - 2026-09-15

### Added

- First **B-AS (Authorization Server)** profile example in C++, covering the
  profile's data-sharing and device-management base: **DS-RP-B** (ReadProperty),
  **DM-DDB-B** (Who-Is/I-Am), **DM-DOB-B** (Who-Has/I-Have) and **DM-DCC-B**
  (DeviceCommunicationControl, with an optional password).
- Objects: Device 389023, Analog Input 1 "Bronze", Binary Input 1 "Emerald",
  Multi-State Input 1 "Hot Pink" and Network Port 1 "Vermilion". All are read-only,
  since this profile does not require DS-WP-B.
- Built on CAS BACnet Stack 6.x (`abd4cee1`, 6.0.21).

### Known gap

- **AA-AS-B (Access Authorization) is not implemented.** The stack functions it
  needs are not available to a customer build. See [TODO.md](TODO.md).
