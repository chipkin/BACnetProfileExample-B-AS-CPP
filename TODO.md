# TODO - known gaps

At v1.1.1, CAS BACnet Stack `6.x` @ `1e7dffe2b` (6.0.23). Re-check every entry
whenever the stack version changes.

**This is a Blocked Example.** What a B-AS is for, issuing access tokens to
authorization clients (AA-AS-B, ANSI/ASHRAE 135-2024 Annex L.14.1, Clause 17),
needs item 1. It is a part of the stack that is not on its public API yet;
contact Chipkin if you need B-AS. The README's Blocked Example note describes
what the example does today.

## 1. AuthRequest cannot be executed (AA-AS-B)

Tracked by the stack team as stack #2043 (still open at 6.1.2).

- **What:** AuthRequest is not in the stack's public API yet, and neither is a
  way to configure the access policies a request is checked against (L.14.1
  also requires a persistent database of those policies and a user interface to
  configure them). `BACnetStack_SetServiceEnabled` refuses to enable
  AuthRequest, so `Protocol_Services_Supported` does not list it, and a
  client's AuthRequest is answered with a Reject (`unrecognized-service`).
- **No workaround in this repository:** the example uses only the stack's
  public API.
- **When it is fixed:** configure an access policy in the example, answer an
  AuthRequest with a token for a client the policy allows, add the Access User /
  Access Rights / Access Credential objects Clause 17 defines, add a Wire Test
  with a Python authorization client (and a client outside the policy, which
  must get an Error, not a token), claim AA-AS-B and remove the Blocked Example
  note.
