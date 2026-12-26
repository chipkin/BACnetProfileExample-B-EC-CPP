# BACnet B-EC (Elevator Controller) - C++ example

A tutorial example showing how to implement the BACnet **B-EC (Elevator
Controller)** device profile, in C++, using the
[CAS BACnet Stack](https://store.chipkin.com/services/stacks/bacnet-stack). It
answers **ReadProperty / ReadPropertyMultiple**, accepts **WriteProperty /
WritePropertyMultiple** to three commandable outputs and to the Elevator
Group's **landing-call control - and serves the call**: a simulated lift car
travels to the floor, opens its door, and the call clears. It supports
**SubscribeCOV** and **SubscribeCOVPropertyMultiple**, generates **intrinsic
alarms** (an EventNotification when a passenger presses the car's alarm button,
and a fault notification when a car door fails to close), accepts
**AcknowledgeAlarm** and answers **GetEventInformation**, handles
**DeviceCommunicationControl**, **initiates discovery** (Who-Is) on demand,
accepts **TimeSynchronization**, and accepts **ReinitializeDevice**.

**[Download a prebuilt binary](https://github.com/chipkin/BACnetProfileExample-B-EC-CPP/releases)**
(Windows and Linux x64) - or build it yourself, see [Build](#build) below.

- **[TUTORIAL.md](TUTORIAL.md)** - how to extend this example and how to review
  it for conformance. Read it when you start turning this into your own device.
- **[docs/PICS.md](docs/PICS.md)** - the Protocol Implementation Conformance
  Statement: every object, every property, and who answers it.

> **Versions:** this document describes **example v1.4.0**, built and verified
> against **CAS BACnet Stack 6.4.0** (`6.x` @ `1cafa459b`), at
> **Protocol_Revision 30**, with the vendored `common/` helper at **v3.7.0**.
> Running the example prints all three - if what it prints disagrees with this
> line, trust the program and check `CHANGELOG.md`.

## What is the B-EC (Elevator Controller) profile?

**B-EC**, defined in Annex L.13.2 of ANSI/ASHRAE 135-2024: "A B-EC device
performs elevator control. It supports limited modification of its elevator
objects by another device." Like a
[B-EM](https://bacnetstack.com/documentation/profiles/b-em/) (Elevator
Monitor) it reports what an elevator installation - lifts, escalators, the
group that coordinates them - is doing, with COV and alarms. Unlike a B-EM it
also **accepts commands**: WriteProperty to a set of outputs and a landing call
on the Elevator Group, TimeSynchronization, and ReinitializeDevice.

More: [the B-EC profile](https://bacnetstack.com/documentation/profiles/b-ec/) on
bacnetstack.com, and [all the profiles](https://bacnetstack.com/profiles/).

## The device this example creates

```
Device 389013  "Chipkin Example B-EC"   (Vendor 389 - Chipkin Automation Systems)
    ├── Analog Input  1            "Bronze"      read-only sensor (REAL, deg C); COV on 2 properties
    ├── Binary Input  1            "Emerald"     read-only sensor (active/inactive)
    ├── Multi-State Input 1        "Hot Pink"    read-only sensor (state 1..3)
    ├── Analog Output 1            "Chartreuse"  REAL setpoint; commandable
    ├── Binary Output 1            "Fuchsia"     active/inactive; commandable
    ├── Multi-State Output 1       "Indigo"      state 1..3; commandable
    ├── Network Port 1             "Vermilion"   the BACnet/IP port (required)
    ├── Elevator Group 1           "Maroon"      groups Mauve; Landing_Call_Control writable - the car serves the call
    ├── Lift 1                     "Mauve"       the simulated car: position, direction, door; CHANGE_OF_STATE on Passenger_Alarm, FAULT_LISTED on Fault_Signals
    ├── Escalator 1                "Mint"        not grouped (escalators aren't lifts)
    ├── Positive Integer Value 1   "Turquoise"   Maroon's Machine_Room_ID target (added before Maroon)
    └── Notification Class 1       "Crimson"     routes Mauve's alarm and fault events
```

Object names follow the series' colour convention (Device is always
"Chipkin Example B-EC"). Every required property of every object, and who answers it, is in
[docs/PICS.md](docs/PICS.md).

## The scenario: a landing call, answered

What a B-EC is for, in one sentence: **it runs the lift a building system
calls.** The client is whatever sends landing calls on a real site - a
destination-dispatch kiosk, a BMS, a security system calling the car to a
floor - or the Python client in [`tests/`](tests/README.md). It writes
Maroon's `Landing_Call_Control` (cl. 12.58.10: "A write to this property is
equivalent to a passenger pressing a call button at a landing, indicating
either desired direction of travel or destination floor"):

1. Someone at floor 6 presses DOWN: the client writes `{ floor 6, direction
   DOWN }`. `Landing_Call_Control` reads it back; Maroon's `Landing_Calls`
   (12.58.9: "a currently active call for the group of lifts") and the car's
   `Assigned_Landing_Calls` (12.59.11) list it.
2. The car locks its door (`SAFETY_LOCKED`), goes `UP` one floor at a time at
   its speed - `Car_Position` 2, 3, 4, 5, 6 - stops, and opens its door. The
   moment it stops at 6 the call leaves `Landing_Calls`.
3. A **destination call** `{ floor 3, destination 8 }`: the car goes down to 3,
   the landing call clears, the passenger's destination appears in
   `Registered_Car_Call`, and the car carries on to 8.

**When it fails**, the client is told:

- **A call the group cannot serve.** The car serves floors 1-8. A call for
  floor 9 or floor 0, a destination of 9, a destination equal to the call's own
  floor, or a direction that is not a call button (up, down, or up-and-down) is
  **refused** with an Error; nothing registers and the car does not move. The
  console prints which of these it was.
- **A faulted car.** Something blocks the doorway at a stop: the door cannot
  close, the car raises `DOOR_CLOSING_FAULT` in `Fault_Signals` (cl. 12.59.32:
  "A door is failing to close"), the Lift's FAULT_LISTED algorithm takes it to
  `FAULT`, and the recipients get a to-fault notification. A landing call
  written now is **accepted** - the passenger pressed the button, it is in
  `Landing_Calls` - but **not assigned**: `Assigned_Landing_Calls` stays empty
  and the car stays where it is. Clear the doorway: the door closes, the fault
  clears, the call is assigned, and the car goes.

Every step is printed on the console as it happens, and every one is a
[Wire Test](#wire-tests).

### What is simulated

None of the simulation is BACnet code:

- **The lift car** behind Lift 1 (`Mauve`), `simulation/ElevatorCar.cpp`. A
  real B-EC drives its elevator over its own bus; this example has none, so a
  small model stands in. It serves floors 1-8, moves one floor every 2 s, opens
  its door for 1 s, holds it 2 s, closes it for 1 s, runs its stops
  collectively, and only leaves a floor with its door closed and locked. There
  are no simulated passengers: the car moves only for the landing calls written
  to it. Replace it with the interface to your elevator controller (`main.cpp`
  section 9).
- **The passenger alarm button** in the car, pressed (or released) with the `s`
  key.

The BACnet behaviour around them is real: the landing-call callback sends the
car, the Lift's properties are read from it, and every change goes to the stack
with `BACnetStack_UpdateValue` (which drives COV and both event algorithms).

The Wire Tests reach into the simulation through a **test-only control
channel** (`simulation/SimulationControl.cpp`): a loopback-only UDP socket, off
unless `BEC_SIMULATION_CONTROL_PORT` names a port. It presses the alarm button,
blocks the doorway and speeds the car up for a test; landing calls always come
over BACnet. A second test-only variable, `BEC_TEST_EVENT_RECIPIENT_PORT`, adds
the test's workstation (127.0.0.1) to Notification Class 1 as a confirmed
recipient from start-up (`Recipient_List` is also writable over BACnet; see
`tests/recipient_list_test.py`). Neither is a command-line option, and neither
changes anything a BACnet client can reach.

### Alarms (AE-N-I-B, AE-ACK-B, AE-INFO-B)

Lift 1 arms the two algorithms cl. 12.59 names: an intrinsic CHANGE_OF_STATE on
its `Passenger_Alarm` (the `s` key) and FAULT_LISTED on its `Fault_Signals` (the
door that cannot close). The passenger alarm is listed by GetEventInformation
and acknowledged with AcknowledgeAlarm, with an ACK_NOTIFICATION to the
recipients. Notification Class 1 (`Crimson`) sends the notifications to the
local subnet broadcast by default, and its `Recipient_List` is writable.

More: [COV, alarms and trends](https://bacnetstack.com/documentation/using-the-stack/cov-alarms-trends/),
[DeviceCommunicationControl](https://bacnetstack.com/documentation/using-the-stack/device-communication-control/),
[ReinitializeDevice](https://bacnetstack.com/documentation/using-the-stack/reinitialize-device/)
and [the device clock](https://bacnetstack.com/documentation/platforms/time/) on
bacnetstack.com.

## What this example supports

The example implements every BIBB the B-EC profile requires (the Annex L.13
table), and nothing beyond it.

### BIBBs (BACnet Interoperability Building Blocks)

| BIBB | Description | Supported |
|------|-------------|:---------:|
| [DS-RP-B](https://bacnetstack.com/documentation/bibbs/ds-rp-b/) | Data Sharing - ReadProperty - B | ✅ |
| [DS-RPM-B](https://bacnetstack.com/documentation/bibbs/ds-rpm-b/) | Data Sharing - ReadPropertyMultiple - B | ✅ |
| [DS-WP-B](https://bacnetstack.com/documentation/bibbs/ds-wp-b/) | Data Sharing - WriteProperty - B | ✅ (the three outputs and the Elevator Group's `Landing_Call_Control`) |
| [DS-WPM-B](https://bacnetstack.com/documentation/bibbs/ds-wpm-b/) | Data Sharing - WritePropertyMultiple - B | ✅ |
| [DS-COV-B](https://bacnetstack.com/documentation/bibbs/ds-cov-b/) | Data Sharing - COV - B | ✅ |
| [DS-COVM-B](https://bacnetstack.com/documentation/bibbs/ds-covm-b/) | Data Sharing - COV-Multiple - B | ✅ |
| [AE-N-I-B](https://bacnetstack.com/documentation/bibbs/ae-n-i-b/) | Alarm and Event - Notification Internal - B | ✅ (intrinsic ChangeOfState on the Lift's Passenger_Alarm) |
| [AE-ACK-B](https://bacnetstack.com/documentation/bibbs/ae-ack-b/) | Alarm and Event - ACK - B | ✅ |
| [AE-INFO-B](https://bacnetstack.com/documentation/bibbs/ae-info-b/) | Alarm and Event - Information - B | ✅ |
| [DM-DDB-A](https://bacnetstack.com/documentation/bibbs/dm-ddb-a/) | Device Management - Dynamic Device Binding - A | ✅ (on demand - the `d` key) |
| [DM-DDB-B](https://bacnetstack.com/documentation/bibbs/dm-ddb-b/) | Device Management - Dynamic Device Binding - B | ✅ |
| [DM-DOB-B](https://bacnetstack.com/documentation/bibbs/dm-dob-b/) | Device Management - Dynamic Object Binding - B | ✅ |
| [DM-DCC-B](https://bacnetstack.com/documentation/bibbs/dm-dcc-b/) | Device Management - DeviceCommunicationControl - B | ✅ |
| [DM-TS-B](https://bacnetstack.com/documentation/bibbs/dm-ts-b/) | Device Management - TimeSynchronization - B (the profile needs this or DM-UTC-B) | ✅ (local time only) |
| [DM-RD-B](https://bacnetstack.com/documentation/bibbs/dm-rd-b/) | Device Management - ReinitializeDevice - B | ✅ (COLDSTART and WARMSTART) |

No other BIBBs are supported - in particular AE-CRL-B (not claimed: the
Notification Class's `Recipient_List` is writable, so a workstation can add
itself, but this profile does not require the BIBB) and DM-UTC-B (this example
synchronizes local time only).

### Services (executed / B-side, plus what this device initiates)

| Service | Notes |
|---------|-------|
| ReadProperty / ReadPropertyMultiple | Responds to property reads (DS-RP-B / DS-RPM-B). |
| WriteProperty / WritePropertyMultiple | Accepts writes to the three outputs' `Present_Value` and the Elevator Group's `Landing_Call_Control` (DS-WP-B / DS-WPM-B). |
| SubscribeCOV / SubscribeCOVPropertyMultiple | Analog Input 1 (Bronze) is subscribable on `Present_Value` and `Status_Flags`; its `COV_Increment` is 1.0. |
| ConfirmedEventNotification / UnconfirmedEventNotification | Sent when the Lift's intrinsic ChangeOfState algorithm transitions (AE-N-I-B). |
| AcknowledgeAlarm | Accepts an operator's acknowledgement of the Lift's alarm (AE-ACK-B). |
| GetEventInformation | Answers with the Lift's current event state (AE-INFO-B). |
| Who-Is / I-Am | Answers Who-Is with I-Am, and broadcasts an I-Am on start-up; also **initiates** a Who-Is on demand (press `d`) (DM-DDB-A/B). |
| Who-Has / I-Have | Answers Who-Has with I-Have (DM-DOB-B). |
| DeviceCommunicationControl | Accepts an enable/disable-initiation request, checking the password set with `--dcc-password` (DM-DCC-B). |
| TimeSynchronization | Sets the device clock that `Local_Date`/`Local_Time` read (DM-TS-B). |
| ReinitializeDevice | Accepts COLDSTART/WARMSTART, deferred until the SimpleACK reaches the wire (DM-RD-B). |

### Object types

| Object type | Instance | Name |
|-------------|:--------:|------|
| Device | 389013 | Chipkin Example B-EC |
| Analog Input | 1 | Bronze |
| Binary Input | 1 | Emerald |
| Multi-State Input | 1 | Hot Pink |
| Analog Output | 1 | Chartreuse |
| Binary Output | 1 | Fuchsia |
| Multi-State Output | 1 | Indigo |
| Network Port | 1 | Vermilion |
| Elevator Group | 1 | Maroon |
| Lift | 1 | Mauve |
| Escalator | 1 | Mint |
| Positive Integer Value | 1 | Turquoise |
| Notification Class | 1 | Crimson |

Every required property of every object, and who answers it, is in
[docs/PICS.md](docs/PICS.md). More: [object types](https://bacnetstack.com/documentation/objects/)
on bacnetstack.com.

## Requires the CAS BACnet Stack (licensed product)

This example **builds against the CAS BACnet Stack, which is a commercial Chipkin
product** - it is not free or open source, and there is no public/trial build.
The stack is referenced here as the **private** git submodule
`submodules/cas-bacnet-stack`; you can only fetch and build it once you have a CAS
BACnet Stack license and access to that repository.

**To get the CAS BACnet Stack (and access to build this example), contact
Chipkin:** <https://store.chipkin.com/services/stacks/bacnet-stack> or
sales@chipkin.com.

You do not need a stack licence to *read* this example, or to run a
[prebuilt release binary](https://github.com/chipkin/BACnetProfileExample-B-EC-CPP/releases).
The licence is what lets you *build* it - that is the part the stack submodule
gates.

## What's in this repository

This is a **self-contained** project. It ships:

- `main.cpp` - the example device.
- `simulation/` - the simulated lift car, and the test-only control channel the
  Wire Tests drive it with.
- `common/` - the shared helper (UDP, callbacks, CLI, keyboard) vendored in.
- `CMakeLists.txt` - the build, the same on Windows, Linux, and macOS.
- `docs/PICS.md` - the conformance statement.
- `docs/objects.json` - source for `docs/PICS.md`'s generated object tables.
- `TODO.md` - the stack limits this example works around, and open work.
- `tests/` - the [Wire Tests](#wire-tests), and `wiretest/`, the shared Python
  harness they are written against (vendored, like `common/`).
- `submodules/cas-bacnet-stack/` - the **CAS BACnet Stack as a git submodule**
  (private; requires a license - see above). Its sources are compiled into the
  executable, so there is no library or DLL to build, ship, or install.

## Prerequisites

- A C++17 compiler (MSVC, GCC, or Clang).
- CMake >= 3.15.
- Git (to fetch the stack submodule).

### Windows

- **C++ compiler** - install
  [Visual Studio Community](https://visualstudio.microsoft.com/downloads/)
  (free) and select the **"Desktop development with C++"** workload.
- **CMake** - from <https://cmake.org/download/>, or `winget install Kitware.CMake`.

### Linux / macOS

- Debian/Ubuntu: `sudo apt install build-essential cmake git`
- macOS: `xcode-select --install` and `brew install cmake`

## Build

CMake only, and the same two commands on every platform:

```bash
git clone --recursive https://github.com/chipkin/BACnetProfileExample-B-EC-CPP.git
cd BACnetProfileExample-B-EC-CPP

cmake -B build -S .
cmake --build build --config Release
```

Already cloned without `--recursive`? Run `git submodule update --init --recursive`
first - the build needs the stack submodule.

> **The first build takes a few minutes** - it compiles the entire CAS BACnet
> Stack (~600 source files) into the executable. Rebuilds after that are
> incremental and take seconds.

If your CAS BACnet Stack lives somewhere other than the bundled submodule, point
CMake at it: `cmake -B build -S . -D CAS_STACK_DIR=/path/to/cas-bacnet-stack`.

More: [Building the examples](https://bacnetstack.com/documentation/getting-started/building-the-examples/)
and [stack presets](https://bacnetstack.com/documentation/configuration/presets/)
on bacnetstack.com. This example builds with the stack's default options. For a
smaller build, the `STACK_OPTION_PROFILE_B_EC` preset turns on the services
B-EC requires and the Elevator Group, Lift, Escalator, Positive Integer Value
and Notification Class object types; choose its other object types (Analog,
Binary and Multi-State Input and Output, Network Port) yourself.

## Run

```bash
# Linux / macOS
./build/BACnetExampleBEC

# Windows
.\build\Release\BACnetExampleBEC.exe
```

Expected output:

```
BACnet B-EC (Elevator Controller) Example - C++ v1.4.0
CAS BACnet Stack version: 6.4.0.0
Common helper (common/) version: 3.7.0
FYI: Listening for BACnet/IP on UDP port 47808 (Network Port 1).
TX 21 bytes to 192.168.3.255:47808 (broadcast) (Network Port 1)
FYI: Device 389013 ("Chipkin Example B-EC") ready. Vendor ID 389. Accepts WriteProperty to Chartreuse/Fuchsia/Indigo and Landing_Call_Control on Maroon. Press 'd' to broadcast a demo Who-Is (DM-DDB-A), or 'h' for help.
```

The `TX` line is the start-up I-Am the device broadcasts to announce itself. It
goes to the **local subnet broadcast** address (here `192.168.3.255`, computed
from the Network Port's interface), not the global `255.255.255.255`. As
clients talk to the device you'll see `RX ... bytes from ...` and `TX ... bytes
to ...` lines showing the traffic.

The device listens on UDP **47808** (BACnet/IP). Allow that port through your
firewall. To use a different port, pass `--port` (see below).

> **A wall of red `Error:` lines at start-up is expected and is not your bug** -
> it is the stack's own debug logging (the device hearing its own broadcast I-Am,
> and a one-time BACnet/SC UUID notice). [TUTORIAL.md](TUTORIAL.md#troubleshooting)
> explains both. More: [Troubleshooting](https://bacnetstack.com/documentation/getting-started/troubleshooting/)
> and [debug logging](https://bacnetstack.com/documentation/using-the-stack/debug-logging/)
> on bacnetstack.com.

### Command-line options

| Option | Default | Meaning |
|--------|---------|---------|
| `--port <n>` | `47808` | UDP port to listen on (BACnet/IP). |
| `--deviceID <n>` | `389013` | The device's BACnet instance number (BACnet requires this to be configurable). |
| `--deviceName <text>` | `Chipkin Example B-EC` | The Device object's `Object_Name`, 1..255 bytes, no control characters. It must be unique across the BACnet internetwork, so give every unit its own (BACnet requires it to be configurable, like the instance). An invalid value prints a warning and keeps the default. |
| `--dcc-password <string>` | none | Require this password on DeviceCommunicationControl and ReinitializeDevice. Prints a `FYI: ... require a password` line at start-up (never the password). |
| `--xml` | off | Print every received and sent BACnet message as an indented XML block instead of a one-line summary (very verbose; for protocol debugging). |
| `--help`, `-h` | - | Show usage and exit. |
| `--version` | - | Print the example, stack, and `common/` helper versions, then exit. |

### Interactive commands

While the example runs, these keys are available:

| Key | Action |
|-----|--------|
| `h` | Show the version information and this command list. |
| `q` | Quit. |
| up arrow | Increase Analog Input 1 (`Bronze`) by 1.1 (also feeds its COV subscribers). |
| down arrow | Decrease Analog Input 1 (`Bronze`) by 1.1. |
| `d` | Broadcast a demo Who-Is (DM-DDB-A). |
| `s` | Press (or release) the simulated car's passenger alarm button. |

Landing calls and every other write are exercised over the wire; there is no
interactive key that commands one - use a BACnet client. The console prints
each floor the car reaches and each call it serves.

## Verify

Use a BACnet client such as the
[**CAS BACnet Explorer**](https://store.chipkin.com/products/tools/cas-bacnet-explorer):

1. **Discover** - send a **Who-Is**. The device replies with **I-Am** from
   instance **389013** (vendor **389**). It also broadcasts an I-Am at
   start-up.
2. **Browse the object model** - the device shows thirteen objects: the Device
   (`Chipkin Example B-EC`), the three read-only sensors, the three commandable outputs,
   the Network Port (`Vermilion`), the Elevator Group/Lift/Escalator family,
   the Positive Integer Value, and the Notification Class. Reading the
   Device's `Object_List` returns all thirteen; `Protocol_Revision` = 30.
3. **Command the outputs** - WriteProperty Chartreuse's `Present_Value` at a
   priority, confirm the readback, relinquish (WriteProperty NULL), confirm it
   falls back to `Relinquish_Default` (20.0). WriteProperty Fuchsia to
   `active`, confirm the readback. WriteProperty Indigo to state 2, confirm the
   readback; write Indigo to an out-of-range state (9) and confirm
   `value-out-of-range`.
4. **COV on two properties** - SubscribeCOVPropertyMultiple naming Analog
   Input 1 (Bronze)'s `Present_Value` AND `Status_Flags`. A plain SubscribeCOV
   also still works.
5. **Call the elevator** - ReadProperty every required property of
   Maroon/Mauve/Mint; WriteProperty a landing call to Maroon's
   `Landing_Call_Control` (before any write it reads floor 0, direction
   `none`), e.g. floor 6, direction down (`09 06 19 04`). Watch
   `Landing_Calls`, then Mauve's `Car_Position` climb to 6 and the call clear.
   A call for floor 9 is refused.
6. **DM-TS-B** - TimeSynchronization to an arbitrary date/time; confirm
   `Local_Date`/`Local_Time` read back the commanded value.
7. **DM-RD-B** - ReinitializeDevice COLDSTART; confirm a SimpleAck and that
   the commandable outputs read back their `Relinquish_Default` afterward.
8. **DM-DDB-A** - press `d`; confirm a Who-Is broadcast on the wire.
9. **Point the alarms at your workstation** - read Crimson's `Recipient_List`
   (one entry: local broadcast, Process Identifier 0, unconfirmed), write it
   back with your workstation added, and press `s`: the alarm reaches you. A
   written list lasts until the example restarts.

For a property-by-property review against the conformance statement, see
[TUTORIAL.md](TUTORIAL.md).

## Wire Tests

The **Wire Tests** are the checks above, automated: Python scripts that start the
example and act as a BACnet client - a landing-call panel, an operator
workstation that is also Crimson's event recipient - talking to it over
BACnet/IP (UDP) from outside, as a real controller would. The landing calls are
raw-encoded BACnetLandingCallStatus values
(`wiretest.services.landing_call_status`). Python 3 standard library only.

| Script | What it proves |
|---|---|
| `discovery_test.py` | Every object and every property it lists reads as a value. |
| `configuration_test.py` | `--deviceID`, `--deviceName`, `--help` and `--xml`. |
| `dcc_test.py` | DeviceCommunicationControl and ReinitializeDevice with `--dcc-password`: a wrong or missing password is refused with PASSWORD_FAILURE, the right one accepted; disable-initiation keeps the device answering, enable restores it; with no `--dcc-password`, no password is required. |
| `landing_call_test.py` | **What a B-EC is for.** A landing call (direction, then destination) is served - the car travels, opens, the call clears. |
| `landing_call_failure_test.py` | **When it fails:** a call the group cannot serve is refused, and the console says why; a faulted car (`DOOR_CLOSING_FAULT`, FAULT_LISTED) holds its calls unassigned, then serves them. |
| `passenger_alarm_test.py` | The passenger alarm reported, listed, acknowledged (with ACK_NOTIFICATION); the car's status refuses writes. |
| `recipient_list_test.py` | Crimson's `Recipient_List`: the seeded local-broadcast default, written over BACnet, read back, alarms delivered to the written recipient; a malformed write refused. |
| `outputs_test.py` | The commandable outputs arbitrate priorities; an out-of-range state is refused. |

Run them all:

```bash
python3 tests/run_wire_tests.py --exe build/BACnetExampleBEC              # Linux/macOS
python tests\run_wire_tests.py --exe build\Release\BACnetExampleBEC.exe   # Windows
```

It ends with `ALL WIRE TESTS PASSED` (exit 0), in about a minute and a half.
Ports: `--port` (default 47833) and `--port + 1` for the control channel. CI
runs it on Linux after the smoke test. [tests/README.md](tests/README.md) says
what each check proves, and shows each check failing with its feature removed.
Bronze's COV, time synchronization, restart and the demo Who-Is (Verify steps
4 and 6-8) are not yet covered; see [TODO.md](TODO.md).

## The BACnet profile example series

<!-- PROFILE-TABLE:BEGIN (the same table is in every example repository: change them all together) -->
There is one example repository per standardized device profile in ASHRAE 135-2024 Annex L. An example marked ⛔ is blocked: the stack cannot yet perform that profile's function through its public API, and the example's README says what it does today. Pick the profile your device claims, then the language you build in. "Ask" means the example hasn't been built yet for that language - [contact Chipkin](https://store.chipkin.com/contact-us) if you need one.

### Controllers (Annex L.4)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-SS**](https://bacnetstack.com/documentation/profiles/b-ss/) Smart Sensor | [B-SS-CPP](https://github.com/chipkin/BACnetProfileExample-B-SS-CPP) | [B-SS-Node](https://github.com/chipkin/BACnetProfileExample-B-SS-Node) | [B-SS-CS](https://github.com/chipkin/BACnetProfileExample-B-SS-CS) | [B-SS-Rust](https://github.com/chipkin/BACnetProfileExample-B-SS-Rust) | [B-SS-Python](https://github.com/chipkin/BACnetProfileExample-B-SS-Python) | [B-SS-Go](https://github.com/chipkin/BACnetProfileExample-B-SS-Go) |
| [**B-SA**](https://bacnetstack.com/documentation/profiles/b-sa/) Smart Actuator | [B-SA-CPP](https://github.com/chipkin/BACnetProfileExample-B-SA-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-ASC**](https://bacnetstack.com/documentation/profiles/b-asc/) Application Specific Controller | [B-ASC-CPP](https://github.com/chipkin/BACnetProfileExample-B-ASC-CPP) | [B-ASC-Node](https://github.com/chipkin/BACnetProfileExample-B-ASC-Node) | [B-ASC-CS](https://github.com/chipkin/BACnetProfileExample-B-ASC-CS) | Ask | [B-ASC-Python](https://github.com/chipkin/BACnetProfileExample-B-ASC-Python) | Ask |
| [**B-AAC**](https://bacnetstack.com/documentation/profiles/b-aac/) Advanced Application Controller | [B-AAC-CPP](https://github.com/chipkin/BACnetProfileExample-B-AAC-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-BC**](https://bacnetstack.com/documentation/profiles/b-bc/) Building Controller | [B-BC-CPP](https://github.com/chipkin/BACnetProfileExample-B-BC-CPP) | Ask | [B-BC-CS](https://github.com/chipkin/BACnetProfileExample-B-BC-CS) | Ask | [B-BC-Python](https://github.com/chipkin/BACnetProfileExample-B-BC-Python) | Ask |

### Life safety controllers (Annex L.5)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-LSC**](https://bacnetstack.com/documentation/profiles/b-lsc/) Life Safety Controller | [B-LSC-CPP](https://github.com/chipkin/BACnetProfileExample-B-LSC-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-ALSC**](https://bacnetstack.com/documentation/profiles/b-alsc/) Advanced Life Safety Controller | [B-ALSC-CPP](https://github.com/chipkin/BACnetProfileExample-B-ALSC-CPP) | Ask | Ask | Ask | Ask | Ask |

### Access control controllers (Annex L.6)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-ACC**](https://bacnetstack.com/documentation/profiles/b-acc/) Access Control Controller | [B-ACC-CPP](https://github.com/chipkin/BACnetProfileExample-B-ACC-CPP) ⛔ blocked on stack #2150, #2044 | Ask | Ask | Ask | Ask | Ask |
| [**B-AACC**](https://bacnetstack.com/documentation/profiles/b-aacc/) Advanced Access Control Controller | [B-AACC-CPP](https://github.com/chipkin/BACnetProfileExample-B-AACC-CPP) ⛔ blocked on stack #2150, #2044 | Ask | Ask | Ask | Ask | Ask |

### Lighting controllers (Annex L.11)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-LD**](https://bacnetstack.com/documentation/profiles/b-ld/) Lighting Device | [B-LD-CPP](https://github.com/chipkin/BACnetProfileExample-B-LD-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-LS**](https://bacnetstack.com/documentation/profiles/b-ls/) Lighting Supervisor | [B-LS-CPP](https://github.com/chipkin/BACnetProfileExample-B-LS-CPP) | Ask | Ask | Ask | Ask | Ask |

### Elevator controllers (Annex L.13)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-EM**](https://bacnetstack.com/documentation/profiles/b-em/) Elevator Monitor | [B-EM-CPP](https://github.com/chipkin/BACnetProfileExample-B-EM-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-EC**](https://bacnetstack.com/documentation/profiles/b-ec/) Elevator Controller | [B-EC-CPP](https://github.com/chipkin/BACnetProfileExample-B-EC-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-AEC**](https://bacnetstack.com/documentation/profiles/b-aec/) Advanced Elevator Controller | [B-AEC-CPP](https://github.com/chipkin/BACnetProfileExample-B-AEC-CPP) | Ask | Ask | Ask | Ask | Ask |

### Authentication and authorization (Annex L.14)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-AS**](https://bacnetstack.com/documentation/profiles/b-as/) Authorization Server | [B-AS-CPP](https://github.com/chipkin/BACnetProfileExample-B-AS-CPP) ⛔ blocked on stack #2043 | Ask | Ask | Ask | Ask | Ask |

### Miscellaneous (Annex L.7, combinable with any one family)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-BBMD**](https://bacnetstack.com/documentation/profiles/b-bbmd/) Broadcast Management Device | [B-BBMD-CPP](https://github.com/chipkin/BACnetProfileExample-B-BBMD-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-ACDC**](https://bacnetstack.com/documentation/profiles/b-acdc/) Access Control Door Controller | [B-ACDC-CPP](https://github.com/chipkin/BACnetProfileExample-B-ACDC-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-ACCR**](https://bacnetstack.com/documentation/profiles/b-accr/) Access Control Credential Reader | [B-ACCR-CPP](https://github.com/chipkin/BACnetProfileExample-B-ACCR-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-RTR**](https://bacnetstack.com/documentation/profiles/b-rtr/) Router | [B-RTR-CPP](https://github.com/chipkin/BACnetProfileExample-B-RTR-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-GW**](https://bacnetstack.com/documentation/profiles/b-gw/) Gateway | [B-GW-CPP](https://github.com/chipkin/BACnetProfileExample-B-GW-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-DAP**](https://bacnetstack.com/documentation/profiles/b-dap/) Device Address Proxy | [B-DAP-CPP](https://github.com/chipkin/BACnetProfileExample-B-DAP-CPP) ⛔ blocked on stack #2032 | Ask | Ask | Ask | Ask | Ask |
| [**B-SCHUB**](https://bacnetstack.com/documentation/profiles/b-schub/) BACnet/SC Hub | [B-SCHUB-CPP](https://github.com/chipkin/BACnetProfileExample-B-SCHUB-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-GENERAL**](https://bacnetstack.com/documentation/profiles/b-general/) General device (Annex L.8) | *(satisfied by every example above)* | — | — | — | — | — |

### Operator interfaces and workstations (Annex L.1–L.3, L.9–L.10, L.12)

Client-side profiles.

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-OD**](https://bacnetstack.com/documentation/profiles/b-od/) Operator Display | [B-OD-CPP](https://github.com/chipkin/BACnetProfileExample-B-OD-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-OWS**](https://bacnetstack.com/documentation/profiles/b-ows/) Operator Workstation | planned | — | — | — | — | — |
| [**B-AWS**](https://bacnetstack.com/documentation/profiles/b-aws/) Advanced Operator Workstation | planned | — | — | — | — | — |
| [**B-XAWS**](https://bacnetstack.com/documentation/profiles/b-xaws/) Extended Advanced Operator Workstation | planned | — | — | — | — | — |
| [**B-LSAP**](https://bacnetstack.com/documentation/profiles/b-lsap/) Life Safety Annunciator Panel | planned | — | — | — | — | — |
| [**B-LSWS**](https://bacnetstack.com/documentation/profiles/b-lsws/) Life Safety Workstation | planned | — | — | — | — | — |
| [**B-ALSWS**](https://bacnetstack.com/documentation/profiles/b-alsws/) Advanced Life Safety Workstation | planned | — | — | — | — | — |
| [**B-ACSD**](https://bacnetstack.com/documentation/profiles/b-acsd/) Access Control Security Display | planned | — | — | — | — | — |
| [**B-ACWS**](https://bacnetstack.com/documentation/profiles/b-acws/) Access Control Workstation | planned | — | — | — | — | — |
| [**B-AACWS**](https://bacnetstack.com/documentation/profiles/b-aacws/) Advanced Access Control Workstation | planned | — | — | — | — | — |
| [**B-LOD**](https://bacnetstack.com/documentation/profiles/b-lod/) Lighting Operator Display | planned | — | — | — | — | — |
| [**B-ALWS**](https://bacnetstack.com/documentation/profiles/b-alws/) Advanced Lighting Workstation | planned | — | — | — | — | — |
| [**B-LCS**](https://bacnetstack.com/documentation/profiles/b-lcs/) Lighting Control Station | planned | — | — | — | — | — |
| [**B-ALCS**](https://bacnetstack.com/documentation/profiles/b-alcs/) Advanced Lighting Control Station | planned | — | — | — | — | — |
| [**B-ED**](https://bacnetstack.com/documentation/profiles/b-ed/) Elevator Display | planned | — | — | — | — | — |
| [**B-EWS**](https://bacnetstack.com/documentation/profiles/b-ews/) Elevator Workstation | planned | — | — | — | — | — |
| [**B-AEWS**](https://bacnetstack.com/documentation/profiles/b-aews/) Advanced Elevator Workstation | planned | — | — | — | — | — |

⛔ = Blocked Example (blocked on the named stack gap). "Ask" = not yet built for that language; contact Chipkin if you need it. Profile definitions: ANSI/ASHRAE 135-2024 Annex L, and each profile's page on <https://bacnetstack.com/profiles/>. BIBB definitions: Annex K. Get the stack: <https://store.chipkin.com/services/stacks/bacnet-stack>.
<!-- PROFILE-TABLE:END -->

## References

- **ANSI/ASHRAE 135** (BACnet) - the protocol standard. Object model
  (Clause 12), alarming/events (Clause 13), services (Clause 15), BACnet/IP
  (Annex J), device profiles (Annex L).
- **What is BACnet?** - the BACnet primer:
  <https://bacnetstack.com/documentation/getting-started/bacnet-primer/>.
- **CAS BACnet Stack documentation** - <https://bacnetstack.com/documentation/>.
- **CAS BACnet Stack** - product page:
  <https://store.chipkin.com/services/stacks/bacnet-stack>.
- **CAS BACnet Explorer** - client for testing this device:
  <https://store.chipkin.com/products/tools/cas-bacnet-explorer>.
- **B-EM example** (the Elevator Monitor: the same elevator objects, read-only) -
  <https://github.com/chipkin/BACnetProfileExample-B-EM-CPP>.
- **B-AEC example** (the Advanced Elevator Controller, B-EC plus object
  creation, an Event Log, a Schedule and backup and restore) -
  <https://github.com/chipkin/BACnetProfileExample-B-AEC-CPP>.
- **Shared helper used by this example** - [`common/README.md`](common/README.md).

See also [TUTORIAL.md](TUTORIAL.md), [docs/PICS.md](docs/PICS.md),
[CHANGELOG.md](CHANGELOG.md) and [TODO.md](TODO.md) (known gaps).
