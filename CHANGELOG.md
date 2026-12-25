# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Updated to CAS BACnet Stack 6.x `1cafa459` (6.4.0, 2026-12-25); no example code
  changed. The PICS Firmware Revision is now 6.4.0.0.
- **VeriBACnet project** refreshed on stack 6.4.0: 213 tests selected, was 211. The run on 2026-12-25 (VeriBACnet 0.22.0, unattended): 101 PASS, 112 SKIP, 0 FAIL.
  `tests/veribacnet/RESULTS.md` still describes an earlier run.

## [1.4.0] - 2026-12-09

### Added

- **`--dcc-password <string>`**: the DeviceCommunicationControl and
  ReinitializeDevice password, listed in `--help`. With one set, start-up
  prints that a password is required (never the password).
- **`tests/dcc_test.py`**: DeviceCommunicationControl and ReinitializeDevice
  with `--dcc-password` - a wrong or missing password is refused with
  PASSWORD_FAILURE, the right one accepted; disable-initiation keeps the
  controller answering, enable restores it; without `--dcc-password` no
  password is required.

### Changed

- Updated to CAS BACnet Stack 6.x `343774c8` (6.3.0, 2026-12-09). The PICS
  Firmware Revision is now 6.3.0.0, and the VeriBACnet project (device snapshot,
  EPICS and IUT description) is re-captured from the 6.3.0 build.
- **README in the series order:** "What is the B-EC profile?", the device, the
  scenario (with what is simulated and the alarms under it), what the example
  supports, and the rest. It is written in plain words instead of internal
  feature codes (F-OUTPUTS, F-COVM, F-ELEVATOR, F-TIMESYNC, F-REINIT), and the
  note on what was checked by hand moved to `TODO.md` (#10).
- **Links to the stack documentation on bacnetstack.com:** the B-EC and B-EM
  profile pages, every BIBB in the table, building the examples and presets
  (with what `STACK_OPTION_PROFILE_B_EC` leaves out), troubleshooting and debug
  logging, the new-device checklist, object types, serving property values, the
  property callbacks, the Network Port, the `BACnetStack_Tick()` lifecycle,
  DeviceCommunicationControl, ReinitializeDevice, COV and alarms, DS-COVM-B,
  acting as a client and the device clock. The README's "What is BACnet?" now
  points to the BACnet primer.
- **The profile example table** links each profile to its bacnetstack.com page,
  and names the stack issues blocked examples wait on without linking them.
- **`main.cpp`:** the file header says what the example does instead of which
  repositories each part came from, and no longer points to a README section
  that does not exist (#10). Sections are numbered 1 to 10 by what they do (the
  old 1, 2, 2b-2h and 3) and named after it, not after the repository the code
  came from. The property callback section explains the `errorCode` argument
  itself, and the DeviceCommunicationControl section says what an unset
  `errorCode` sends, instead of pointing to other repositories. The unused
  Network Port `APDU_Length` branch is removed (the stack answers it), and the
  demo Who-Is result is checked. `SetElevatorGroupLandingCallControl` is
  `static`, like the other callbacks.
- **DeviceCommunicationControl and ReinitializeDevice check the password with
  the shared `CASExampleHelper::PasswordMatches()`**; the local
  `PasswordAccepted()` is removed. The password is no longer a constant in
  `main.cpp`: it is set with `--dcc-password` (default: none required).
- **The device clock (DM-TS-B) keeps an offset from the host clock**, as the
  other examples in the series do: TimeSynchronization sets the offset, and
  `Local_Date` / `Local_Time` read the host clock plus the offset, so the
  clock keeps running after a sync instead of standing still. A wildcard date
  or time is ignored, and COLDSTART returns to the host clock.
- **The simulation's console lines start `Simulation:`** (was `SIMULATION:`),
  as in the rest of the series.
- `tests/discovery_test.py` describes the Network Port checks instead of
  citing tracker issue numbers. AGENTS.md's Run line lists `--dcc-password`
  and `--xml`.
- `common/` updated to 3.7.0 (shared password check, `--help` hook).
- **Plain words, no internal material:** feature tags, "NEW vs B-EM",
  "canonical" and "copied verbatim" notes, history notes, internal stack file
  names, private stack issue links, references to files the reader does not
  have (`docs/colour-table.md`, `docs/menu-keys.md`), and undefined terms
  ("Peer", "Failure Mode", "Profile Function", "Simulation") are gone from the
  code, README, TUTORIAL, PICS, `docs/objects.json`, TODO and the Wire Tests.
  A declined `Object_Name` is described as reading "Object <type>,<instance>",
  as the stack now answers. Where the code came from is in AGENTS.md.
  `docs/plan.md` (a stub) is removed.
- **TODO.md lists only open items.** Moved here from it: after a car door fault
  cleared, a held `Passenger_Alarm` was not re-judged (stack #3967), and
  `SetPropertySubscribable` left `COV_Increment` absent (stack #4602); both were
  fixed in the stack at `1e7dffe2b`.
- Each service is enabled with its own `BACnetStack_SetServiceEnabled` call and
  error message, as in the series template (B-SS-CPP), instead of a table and a
  loop.
- CI: the checkout no longer leaves the access token in `.git/config`
  (`persist-credentials: false`). The Wire Tests step is named "Wire Tests": it
  runs every script in `tests/`, not only discovery.
- docs/PICS.md gives Firmware Revision 6.1.2.0, the stack this example is built
  on.

### Fixed

- **A refused landing call said the wrong reason** (#10). The console always
  printed "floor N is not served by this group", also for a valid floor with a
  direction that is not a call button, and for a destination call whose
  destination is its own floor. Each refusal now prints its own reason (floor,
  destination not served, destination equal to the floor, or direction).
  `tests/landing_call_failure_test.py` now also refuses a destination equal to
  the floor and a STOPPED direction, and checks the console reason of every
  refusal.
- **A time sync now moves the clock the stack reads.** `SetSystemTime` sets
  common/'s device clock (`CASExampleHelper::SetClockOffsetSeconds`), which
  common/ hands the stack as its system time, and Local_Date / Local_Time are
  served from it (`GetDeviceTime()`). The example kept an offset of its own that
  only Local_Date / Local_Time used, so after a sync the stack's own time stamps
  and COV subscription lifetimes stayed on the host clock. (Schedules and
  Calendars already followed the sync: they read Local_Date / Local_Time.)
- **The VeriBACnet project matches this build again**, so its 7.1.1 and 7.1.3
  pass (they failed). The device snapshot is re-captured; the EPICS and IUT
  description give Firmware_Revision 6.1.2.0 (they had 6.0.23.0), and the EPICS
  lists the Network Port's BBMD_Accept_FD_Registrations,
  BBMD_Broadcast_Distribution_Table and BBMD_Foreign_Device_Table, which stack
  6.1.2 lists on every BACnet/IP port it can make a BBMD (Table 12-71.3,
  footnote 4).

## [1.3.1] - 2026-11-02

Built on CAS BACnet Stack 6.x (`1e7dffe2b`).

### Changed

- **CAS BACnet Stack moved to 6.x `1e7dffe2b`.**
- **Vendored `common/` updated to 3.6.1**; see `common/CHANGELOG.md`. At this
  stack revision the example chooses the address of a broadcast the stack sends
  without a destination address, such as the I-Am that answers a Who-Is. Such a
  broadcast now also goes, as a unicast, to the last peer that sent from a UDP
  port other than the example's own, so a client on the same computer but on
  another port hears the answer. Only frames the stack addresses itself are
  copied (network layer messages, I-Am and I-Have); event notifications, such as
  the alarms broadcast to Notification Class 1's default recipient, are not.
- **README**: the profile example table is the same in every example (each
  blocked example names its open stack issue).

## [1.3.0] - 2026-10-27

Built on CAS BACnet Stack 6.x (`69b6249f`).

### Added

- **`--deviceName <text>`** sets the Device's Object_Name at start-up, like
  `--deviceID` sets its instance (ASHRAE 135-2024 cl. 12.1.1.3 and 12.1.1.4).
  Object_Name must be unique on the internetwork, so two units can now be
  installed together. The default is unchanged (`Chipkin Example B-EC`); a name
  must be 1 to 255 bytes with no control characters, otherwise a warning is
  printed and the default is kept. A WriteProperty of the Device's Object_Name
  is refused.
- **`--xml`** prints each received and sent frame as an XML block.

### Changed

- **Notification Class 1's Recipient_List is writable**, so a management
  station can point the alarms at itself. A written list lasts until the
  example restarts.
- **`--help` lists only the options the example reads.** It no longer lists
  `--dcc-password`; the DeviceCommunicationControl / ReinitializeDevice
  password is the `DCC_PASSWORD` constant in `main.cpp`.
- **ReinitializeDevice START_BACKUP / START_RESTORE** (not supported by this
  example) now returns Error (SERVICES, OPTIONAL_FUNCTIONALITY_NOT_SUPPORTED)
  instead of an Abort, as the standard requires.
- **Test scripts** under `tests/` default to this example's own port, 47833.
- Vendored `common/` updated to 3.5.0; see `common/CHANGELOG.md`.
- **Documentation**: the PICS lists the COV notifications the device
  initiates and the Elevator Group's optional properties, and now matches what
  the device serves (Lift required properties, `Property_List` on the Elevator
  Group, Lift, Escalator and Positive Integer Value). No behaviour change.

### Fixed

- **Notification Class 1's default Recipient_List entry** is now the standard
  default of ASHRAE 135-2024 cl. 12.21: local broadcast, Process Identifier 0,
  unconfirmed, all transitions. Alarms are still broadcast on the local subnet.
- **Analog Input 1 now has COV_Increment** (read-only, 1.0), as required by
  cl. 12.2 for an Analog Input that supports COV reporting.
- **PICS: Database_Revision** is documented as 13, the value the device
  actually reports.
- **Requests no longer go unanswered on Windows**: a request arriving just as
  a receive timed out could be silently discarded (vendored `common/` 3.4.1).
- **The Device's Description** read as an empty string because it was too long
  for the stack to hold; it is now shorter and reads correctly.

## [1.2.0] - 2026-10-16

Built on CAS BACnet Stack 6.x (`64b2cfac5`, 6.0.23).

This release makes the example Profile-functional for B-EC (ANSI/ASHRAE
135-2024 Annex L.13.2): a landing call written over BACnet now moves the car.
It also rolls up the earlier 1.0.1 through 1.1.0 work, which was never
released separately.

### Added

- **Lift car simulation** (`simulation/`, see README "What is Simulation"):
  floors 1 to 8, one floor every 2 seconds, door cycle, collective control, a
  door interlock, and a doorway that can be obstructed into
  `DOOR_CLOSING_FAULT`. The car moves only for landing calls.
- **Landing calls are served** (cl. 12.58.10): a write to Elevator Group 1's
  `Landing_Call_Control` enters `Landing_Calls` and the car's
  `Assigned_Landing_Calls`, sends the car, and clears when the car stops at the
  floor. A destination call becomes a car call to its destination. A call for
  a floor outside 1-8 is refused with an Error; a call while the car is
  faulted is accepted but served only after the car recovers.
- **Lift 1 presents the car**: `Car_Position`, `Car_Moving_Direction`,
  `Car_Door_Status`, `Fault_Signals` and `Landing_Door_Status` are live and
  subscribable. FAULT_LISTED is armed on `Fault_Signals` with `Reliability`
  enabled.
- **`Number_Of_APDU_Retries`** is 3 (cl. 12.11.29).
- **`s` key** presses and releases the car's passenger alarm button.
- **Automated self-tests** under `tests/`: object discovery, landing calls and
  their failure modes, passenger alarm and acknowledgement, output priority
  arbitration.

### Changed

- **Segmentation is supported** (`segmented-both`, 16 segments, 5000 ms
  segment timeout); `docs/PICS.md` updated.
- **Protocol_Revision** is 30.
- **The passenger alarm** is driven by the car's alarm button, not a 30-second
  timer.
- **ReinitializeDevice COLDSTART** also clears the landing calls and the car's
  stops.
- **Device renamed** from "Rainbow" to "Chipkin Example B-EC" so examples from
  this series can be told apart on one network.
- **Build** uses the stack's source mode by default
  (`cmake -B build -S .` then `cmake --build build --config Release`); no
  prebuilt static library step is needed.
- **Documentation** restructured into README, `TUTORIAL.md` and `docs/PICS.md`;
  the README now states what the example does and does not control.
- Application_Software_Version is 1.2.0.

### Fixed

- **Elevator Group 1 `Landing_Calls` and `Landing_Call_Control`** could not be
  read (read-access-denied). They now read as an empty list and floor 0,
  direction none, until a call is written.
- **`Application_Software_Version` and `Firmware_Revision`** were hard-coded
  and stale; they now follow the example and stack versions.

## [1.0.0] - 2026-09-15

Built on CAS BACnet Stack 6.x (`abd4cee1`, 6.0.21).

### Added

- **Initial B-EC (Elevator Controller) example**, an elevator monitor plus
  control: DS-RP-B, DS-RPM-B, DS-COV-B, DS-COVM-B, AE-N-I-B, AE-ACK-B,
  AE-INFO-B, DM-DDB-B, DM-DOB-B, DM-DCC-B, the base sensors, Network Port,
  the Elevator Group / Lift / Escalator family, Notification Class, and an
  intrinsic ChangeOfState alarm on the Lift's `Passenger_Alarm`.
- **Commandable outputs** (DS-WP-B, DS-WPM-B): Analog Output 1, Binary Output
  1 and Multi-State Output 1, each with a 16-slot Priority_Array,
  Relinquish_Default and range-checked WriteProperty.
- **Writable `Landing_Call_Control`** on Elevator Group 1.
- **Device discovery** (DM-DDB-A): the `d` key broadcasts a Who-Is.
- **Time synchronization** (DM-TS-B): local date and time start from the host
  clock and follow TimeSynchronization.
- **ReinitializeDevice** (DM-RD-B): COLDSTART and WARMSTART are accepted;
  COLDSTART restores power-on values and re-announces with an I-Am.
- README, `TUTORIAL.md` and `docs/PICS.md`.
