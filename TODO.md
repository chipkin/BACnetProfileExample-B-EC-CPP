# TODO - known gaps

At v1.3.1, CAS BACnet Stack `6.x` @ `1e7dffe2b` (6.0.23). Re-check every entry
whenever the stack version changes.

Everything B-EC requires works: a landing call written over BACnet is served by
the simulated car, a call the group cannot serve is refused, and a faulted car
holds its calls until it recovers - each is a Wire Test (`tests/README.md`).
No Wire Test check is a `[KNOWN GAP]` today.

## 1. A refused landing call cannot name its error

Tracked by the stack team as stack #3966.

`BACnetStack_RegisterCallbackSetElevatorGroupLandingCallControl`'s callback has
no `errorCode` out-parameter, unlike every `SetProperty*` callback. When it
returns false - here, a call the group cannot serve - the client gets
**PROPERTY / WRITE_ACCESS_DENIED** (class 2, code 40). 135-2024 cl. 15.9.1.3.1
names PROPERTY / VALUE_OUT_OF_RANGE for a value outside the range the property
can take; WRITE_ACCESS_DENIED reads as "this property is not writable", which
is false. The call is still refused and nothing registers
(`tests/landing_call_failure_test.py` checks for an Error, not its code), and
the console says why it was refused.

## Not done

- **Not yet covered by the Wire Tests:** Analog Input 1's COV, time
  synchronization, ReinitializeDevice, and the demo Who-Is (README Verify steps
  4 and 6-8). Check them by hand with a BACnet client.
- **A written `Recipient_List` is lost at restart.** Notification Class 1's
  `Recipient_List` is writable, but the list lives only in memory and returns to
  the standard default (local broadcast) when the example restarts (cl. 12.21.8).
- **Analog Input 1's `Out_Of_Service` is read-only.** A test tool therefore
  cannot drive that input to exercise COV, event or DeviceCommunicationControl
  scenarios; use the `up` / `down` keys on the console instead.
- **`ReinitializeDevice` STARTBACKUP / STARTRESTORE are not supported**; they
  answer Error (SERVICES, OPTIONAL_FUNCTIONALITY_NOT_SUPPORTED). COLDSTART and
  WARMSTART are supported.
- **Operator-driven conformance rows stay manual** (AE-N-I-B, AE-ACK-B and
  DM-DDB-A steps that need a person to press a key).
