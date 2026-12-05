# Tutorial - extending and reviewing the B-EC example

[README.md](README.md) says what this example *is*. This document is the *how*:
how to extend it into your own controller, what each object type needs the
application to serve, how to review the result for conformance, and what goes
wrong when you get it subtly right.

Read this once before you start changing `main.cpp`. The most expensive
mistake in this example is silent - see
[The Relinquish_Default trap](#the-relinquish_default-trap).

- [Extending the example](#extending-the-example)
- [What each object type needs you to serve](#what-each-object-type-needs-you-to-serve)
- [Who serves what: a representative object](#who-serves-what-a-representative-object)
- [The Relinquish_Default trap](#the-relinquish_default-trap)
- [Reviewing your device](#reviewing-your-device)
- [Troubleshooting](#troubleshooting)

## Extending the example

The example is intentionally as small as a controller with this many BIBBs can
be. `main.cpp` is split into numbered sections (see its file header):

- **The commandable outputs** - the `Commandable` struct,
  `CommandWrite`/`CommandRelinquish`, `ReadPrioritySlot`, `GetCommandable`,
  and the `SetProperty*` callbacks (sections 1, 2 and 6).
- **The elevator objects** - the Elevator Group / Lift / Escalator object
  family and their list callbacks (section 3), plus
  `BACnetStack_RegisterCallbackSetElevatorGroupLandingCallControl`: a landing
  call written to `Landing_Call_Control` is served by the car (section 4).
- **The lift car** - a simulation (`simulation/ElevatorCar.cpp`; README "What
  is simulated", `main.cpp` section 9). `SetElevatorGroupLandingCallControl`
  sends it (`g_car.RequestStop`), `RunLandingCalls()` clears a call when the car
  stops at its floor, and `ReportCarChanges()` calls `BACnetStack_UpdateValue`
  for every car property that changed - without that call no COV subscriber
  and no event algorithm hears of it. To drive a real elevator, replace `g_car`
  and keep those three seams.
- **The device clock** - TimeSynchronization and `Local_Date`/`Local_Time`
  (section 7).
- **ReinitializeDevice** - with a deferred (post-ACK) restart (section 8).

**Change a sensor's value or name** - edit the constants / callbacks in
`main.cpp` (e.g. the initial value of `g_analogInput1Value`, or the `"Bronze"`
string in `GetPropertyCharString`).

**Change the device identity before you ship** - vendor ID, vendor name, model
name, description, firmware revision and device name are all in the `CHANGE ALL OF THIS BEFORE YOU SHIP` block at the top of
`main.cpp`, with a per-field note on each saying what to change it to. The
device name there is only the default: each unit takes its own with
`--deviceName` at start-up, as it takes its instance with `--deviceID`, and its
DeviceCommunicationControl / ReinitializeDevice password with `--dcc-password`. That
block is the authoritative checklist; it is in the source rather than here so
it cannot be skipped by someone who only reads the code. The full checklist for
a new device is on bacnetstack.com:
[New-device checklist](https://bacnetstack.com/documentation/getting-started/new-device-checklist/).

**Adding a fourth commandable output, or a new elevator object** - walk every
`Get*`/`Set*` callback branch for that object type, one at a time, against a
working object of the same type (the Real/Enumerated/UnsignedInteger branches
of the existing outputs for a new output; the Lift/Escalator callbacks for a
new elevator object). Then **read back every required property of the new
object and diff it against a working one**. A half-added object is not caught
by "it scanned OK" - see below for exactly why, and for the bug this mistake
causes.

> **Why falling through a callback is SILENT.**
> Most `GetProperty*` callbacks match on **both** object type *and* instance,
> so a new instance falls through every one of them. The stack errors only for
> the handful of properties it refuses to invent - on this device that is
> `Present_Value`, `Number_Of_States`, `Relinquish_Default`, `Local_Date`,
> `Local_Time`, and (elevator-specific)
> `Car_Position`, `Car_Moving_Direction`, `Car_Door_Status`, `Passenger_Alarm`
> and `Operation_Direction`. For everything else it **silently substitutes a
> default**:
>
> | Property | If you forget to serve it | Loud? |
> |---|---|:--:|
> | `Present_Value` (input/output) | Error (`read-access-denied`) | yes |
> | `Car_Position`, `Passenger_Alarm`, etc. | Error (`value-not-initialized`) | yes |
> | `Object_Name` | reads back as **`"Object <type>,<instance>"`** | **no** |
> | `Units` | reads back as **`no-units` (95)** | **no** |
> | `Out_Of_Service` | served on type alone for most objects - works by accident | n/a |
>
> It is worse than "wrong value": the object's `Property_List` **still
> advertises the property**. So the object actively claims to have it, and
> then answers with a default. Nothing on the wire says you forgot anything -
> **"it scanned OK" is exactly how this fails, not evidence against it.**
> Set the `errorCode` out-parameter only where *this device* knows the read is
> wrong (this file does it for `State_Text` with an out-of-range index, and for
> the out-of-range WriteProperty checks in the `SetProperty*` callbacks) -
> naming an error on the catch-all breaks the properties the stack is supposed
> to answer for you (the Device's `Max_APDU_Length_Accepted` among them).

## What each object type needs you to serve

The application must serve every REQUIRED property the stack does not
generate. It differs per type - this is the checklist, so you do not have to
infer it:

| Object type | You must serve | Plus |
|---|---|---|
| Analog Input | `Present_Value` (Real), `Object_Name`, `Units` | - |
| Binary Input | `Present_Value` (Enumerated), `Object_Name` | `Polarity` |
| Multi-state Input | `Present_Value` (Unsigned), `Object_Name` | `Number_Of_States` |
| Analog Output | `Object_Name`, `Units`, `Priority_Array` slots, `Relinquish_Default` | commandable `Present_Value` |
| Binary Output | `Object_Name`, `Polarity`, `Priority_Array` slots, `Relinquish_Default` | commandable `Present_Value`, range-check the write |
| Multi-state Output | `Object_Name`, `Number_Of_States`, `Priority_Array` slots, `Relinquish_Default` | commandable `Present_Value`, range-check the write |
| Network Port | `Object_Name`, `Out_Of_Service`, `Network_Type`, `Protocol_Level`, `Changes_Pending`, IP octet strings | - |
| Elevator Group | `Object_Name` | the four elevator list callbacks; `SetElevatorGroupLandingCallControl` for the write side |
| Lift | `Object_Name`, `Car_Position`, `Car_Moving_Direction`, `Car_Door_Status`, `Passenger_Alarm`, `Out_Of_Service`, `Fault_Signals` | the alarm's intrinsic ChangeOfState algorithm |
| Escalator | `Object_Name`, `Operation_Direction`, `Passenger_Alarm`, `Out_Of_Service` | - |
| Positive Integer Value | `Present_Value`, `Object_Name` | must exist before `AddElevatorGroupObject` |
| Notification Class | `Object_Name` | seeded via `AddNotificationClassObject`/`AddRecipientToNotificationClass`, not a `Get` callback |

The Network Port is the object people most often get wrong: the stack cannot know
the host's IP address, so the port reports only the addressing your callbacks
serve, and the stack builds the port's `MAC_Address` from `IP_Address` and
`BACnet_IP_UDP_Port`. See
[Network Port](https://bacnetstack.com/documentation/data-links/bacnet-ip/network-port/)
on bacnetstack.com.

## Who serves what: a representative object

The single most common question when reading this file is "who answers this
property?" For **Analog Output 1 ("Chartreuse")** - one of the two object
shapes a controller adds over a monitor (the other is the Elevator Group's
write path) - the whole picture:

| Property | Served by | How |
|---|---|---|
| `Object_Identifier` | **stack** | generated from the object you added |
| `Object_Type` | **stack** | generated |
| `Property_List` | **stack** | generated |
| `Status_Flags` | **stack** | generated |
| `Event_State` | **stack**, sort of | no intrinsic alarming on this object, so nothing serves it - it reads `normal` only because that is the enumeration's zero value and the stack substitutes a datatype default |
| `Out_Of_Service` | **you** | `GetPropertyBool` - matched on object type only |
| `Object_Name` | **you** | `GetPropertyCharString` |
| `Units` | **you** | `GetPropertyEnumerated` |
| `Present_Value` | **stack**, computed | resolved from the highest-priority non-null `Priority_Array` slot, or `Relinquish_Default` if all are null |
| `Priority_Array` | **you**, per slot | `GetPropertyReal` (is-slot-set query is `GetPropertyBool`) answers each of the 16 array indices |
| `Relinquish_Default` | **you** | `GetPropertyReal` |
| `Current_Command_Priority` | **stack** | computed from the `Priority_Array` |
| WriteProperty of `Present_Value` | **you** | `SetPropertyReal` stores the value at the written priority; `SetPropertyNull` relinquishes a slot |

Every object, not just this one, is in [docs/PICS.md](docs/PICS.md).

## The Relinquish_Default trap

The sharpest illustration of the silent-failure pattern above. A commandable
object needs BOTH the `ReadPrioritySlot` case AND the
`PROPERTY_IDENTIFIER_RELINQUISH_DEFAULT` case in **every** Get callback branch
that serves it. For example, leave the `Relinquish_Default` case out of Binary
Output 1 ("Fuchsia")'s `GetPropertyEnumerated` branch (keeping the array-slot
and `Polarity` cases): the build is clean - zero warnings - and the other two
outputs (Analog, Multi-State) read back fine, but Binary Output 1 answers
`read-access-denied` on **both** `Relinquish_Default` **and** `Present_Value`:
the stack cannot resolve a commandable object's `Present_Value` from an
all-null `Priority_Array` without a servable `Relinquish_Default`.

**So when you copy this pattern to a new object, diff every `Get` callback
branch against the existing three (Real/Enumerated/UnsignedInteger) property
by property, not just by eye.** A zero-warning build proves nothing about which
properties a new branch actually serves.

## Reviewing your device

After you have changed anything, review it against the conformance statement
rather than against "it looked fine in the explorer":

1. Regenerate [docs/PICS.md](docs/PICS.md) after editing `docs/objects.json`
   (see [Keeping the PICS honest](#keeping-the-pics-honest) below). A ⚠ row is
   a required property nothing serves.
2. Read **every** property listed for **every** object with a BACnet client,
   and compare the value against the PICS. `tests/run_wire_tests.py` reads them
   all and fails on any that does not return a value (README "Wire Tests") -
   keep it passing, then check the values yourself. `"Object <type>,<instance>"`, `no-units`, `0`, and
   `value-not-initialized`/`read-access-denied` are the shapes a missed
   callback takes.
3. Diff a new object of a type against the existing one of that type. Anything
   that differs and shouldn't is a callback that matched on instance.
4. **The commandable outputs**: WriteProperty each output's `Present_Value` at a priority,
   confirm the readback; relinquish (WriteProperty NULL) and confirm it falls
   back to `Relinquish_Default`; write an out-of-range value to Binary Output
   (anything but 0/1) or Multi-State Output (0 or >3) and confirm
   `value-out-of-range`.
5. **The elevator objects**: run `tests/landing_call_test.py` and
   `tests/landing_call_failure_test.py`. By hand: WriteProperty a landing call
   to `Landing_Call_Control` (raw `09 06 19 04` = floor 6, down; before any write
   it reads floor 0, direction `none`), watch it appear in Maroon's
   `Landing_Calls`, the car's `Car_Position` climb to 6, and the call clear; a
   call for floor 9 must be refused.
6. Confirm services this profile does **not** implement are still rejected
   (AE-CRL-B is not claimed, although Crimson's `Recipient_List` is writable).

### Keeping the PICS honest

`docs/PICS.md` is partly generated. `docs/objects.json` describes each object
and who serves which property; the series tool regenerates the object tables
from it plus the CAS BACnet Stack's property profiles (a reference the series
tool vendors):

```bash
python tools/gen-objects-properties.py BACnetProfileExample-B-EC-CPP            # rewrite
python tools/gen-objects-properties.py BACnetProfileExample-B-EC-CPP --check    # fail if stale
```

(That tool lives in the example-series repository, not in this one. If you
only have this repository, edit the generated block by hand and keep it
matching the callbacks in `main.cpp`.)

When you add an object or a property to `main.cpp`, update `docs/objects.json`
in the same change and regenerate. The `app` list is what the callbacks serve;
`accepted` is for a required property you deliberately leave to the stack's
default, and each one needs a justification. Anything required, not in `app`
and not in `accepted`, comes out as a ⚠ row - that is a defect, not a feature.

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| On start-up the app prints a wall of red `Error:` lines but the device works | **Expected - this is not your bug.** Two benign sources, both from the stack's own debug logging: (1) the device receives its **own** broadcast I-Am and logs a decode cascade (*"Services is not supported service=[0]"* ... *"Failed to process the incoming NPDU"*) - any BACnet/IP device that listens for broadcasts hears itself; (2) a one-time *"UUID has not been set. A UUID must be set for the BACnetSC device to start."* - the stack starts a BACnet/SC datalink these IP-only examples never configure. It appears once and does not spam. On a healthy start-up roughly half the output is these lines. More: [Troubleshooting](https://bacnetstack.com/documentation/getting-started/troubleshooting/) and [debug logging](https://bacnetstack.com/documentation/using-the-stack/debug-logging/) on bacnetstack.com. |
| CMake error: *"CAS BACnet Stack adapter not found under: ..."* | Submodules not initialized. Run `git submodule update --init --recursive` (or pass `-D CAS_STACK_DIR=...`). |
| `CASBACnetStackDLL.h: No such file or directory` | Same - submodules not checked out. |
| Windows: *"No CMAKE_CXX_COMPILER could be found"* | Install Visual Studio with the "Desktop development with C++" workload, then re-run from a fresh terminal. |
| First build seems stuck for minutes | Normal - it's compiling ~600 stack files. Only the first build is slow. |
| App prints *"Failed to bind UDP port 47808"* | Another BACnet program is already using 47808. Stop it, or run with `--port <n>`. |
| Client sends Who-Is but sees no I-Am | Firewall is blocking UDP 47808, or the client and device are on different subnets (Who-Is is a broadcast). Allow the port; test on the same subnet first. |
| WriteProperty to a commandable output returns an error instead of the expected `value-out-of-range` | Confirm you're writing to `Present_Value` on Chartreuse/Fuchsia/Indigo, not another property, and that the value is decodable as the object's datatype (Real for Chartreuse, 0/1 for Fuchsia, an Unsigned state for Indigo). |
| `Landing_Call_Control` write succeeds but `Landing_Calls` is empty | The car may already have served it: a call clears the moment the car stops at its floor (a call for the floor the car stands at clears at once). Read `Landing_Call_Control` - the last accepted call - or watch `Car_Position`. |
| WriteProperty of `Landing_Call_Control` answers `write-access-denied` | The group cannot serve the call: the floor or destination is outside 1-8, the destination is the call's own floor, or the direction is not up, down or up-and-down. The console's `REFUSED` line says which. The callback has no error code, so the stack answers `write-access-denied` rather than `value-out-of-range` (`TODO.md` item 1). |
| A landing call is in `Landing_Calls` but the car does not move | The car is faulted: read Mauve's `Fault_Signals` / `Reliability`. A faulted car is assigned no calls (`Assigned_Landing_Calls` empty) until its door closes. |
| Replies show an unexpected device instance or vendor | Another BACnet device is already answering on this host/port. On Linux/macOS two processes can share the port and both reply; on Windows the example asks for `SO_EXCLUSIVEADDRUSE` (`common/SimpleUDP.cpp`) so this shows up as a bind failure instead. Stop the other device, or use `--port`. |
