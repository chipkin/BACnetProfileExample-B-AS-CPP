# B-AS Wire Tests

Tests that drive the running example over BACnet/IP from outside it. B-AS is a
**Blocked Example** (stack #2043): what it is for, answering AuthRequest with
access tokens, cannot be done through the stack's public API, so there is
nothing to test for it yet. What is tested is the rest of the profile, the way a
client discovering the device sees it: every property every object lists must
read as a value. They are written against the series' shared
harness in [`../wiretest/`](../wiretest/README.md) (vendored, like `common/`);
everything specific to this example is here. Python 3 standard library only -
nothing to `pip install`.

## Running

Build the example (README "Build"), then from the repository root:

```bash
python3 tests/run_wire_tests.py --exe build/BACnetExampleBAS
```

On Windows, `--exe build\Release\BACnetExampleBAS.exe`. It ends with
`ALL WIRE TESTS PASSED` (exit 0) or the scripts that failed. `--port` (default
47823) is the UDP port the test starts the device on. It takes a few seconds.
CI (`.github/workflows/release.yml`) runs it on Linux after the smoke test.

## The setup

```
test client (127.0.0.1, ephemeral UDP port)  - the client
    |  BACnet/IP, unicast
BACnetExampleBAS  UDP --port                 - Device 389023
```

The client is a Python BACnet client (`wiretest.Client`), never another example's
binary. It plays a BACnet client such as Chipkin BACnet Explorer.

## `discovery_test.py` - every listed property reads as a value

The same discovery test every example in the series has; only the device
instance, executable name and port differ.

1. **Who-Is** (for 389023, unicast) -> the device's I-Am.
2. **Device `Object_List`** names exactly the Device, Analog Input 1, Binary
   Input 1, Multi-state Input 1 and Network Port 1. This is the control: a walk
   over nothing would pass.
3. For each object, **`Property_List`** reads, and a ReadProperty of every
   property it lists - plus `Object_Identifier`, `Object_Name`, `Object_Type`
   and `Property_List`, which cl. 12.1.1.4.1 leaves out of the list - returns a
   ComplexACK. An Error, Reject, Abort or no answer prints an `[UNREADABLE]` line
   and fails the check. 135-2024 cl. 12.1.1.4.1: Property_List holds "one
   property identifier for each property that exists within the object".
4. Network Port 1's **`IP_DNS_Server` (406)**, **`FD_BBMD_Address` (418)** and
   **`FD_Subscription_Lifetime` (419)** are each listed and read as a value.

## `dcc_test.py` - DeviceCommunicationControl with `--dcc-password`

The device is started with `--dcc-password olive`.

1. The console says a password is required, and does not print it.
2. **When it fails:** `disable-initiation` with a wrong password, and with none,
   -> SECURITY / `password-failure`; the deprecated plain `disable` with the right
   password -> SERVICES / `service-request-denied` (Protocol_Revision 30). The
   device still answers a ReadProperty.
3. `disable-initiation` with the right password -> SimpleACK; the device keeps
   answering ReadProperty and Who-Is (it stops initiating, not answering - and it
   initiates nothing after its start-up I-Am, so there is nothing to watch stop).
4. `enable` with the right password -> SimpleACK.
5. Started without `--dcc-password`, a request with no password is accepted.

## Results

Run 2026-10-15, stack `6.x` @ `64b2cfac5` (6.0.23):

| Platform | Build | Result |
|---|---|---|
| Windows | STATIC (msbuild `ReleaseLib|x64`, VS 18) | 11/11 - PASS, 78 reads |
| Linux (WSL Ubuntu 22.04) | STATIC (`projects/linux` makefile) | 11/11 - PASS, 78 reads |
