# Verify SDK and API integration

When document images come from a Microblink Verify SDK, the SDK and your
server share one verification request. The SDK produces the capture payload
and a baseline `configuration`. Your server, which holds the API credentials,
owns the final `configuration` it sends to `POST /api/v3/verify`. The SDK does
not sign `configuration`, so your server can change it without failing the SDK
payload integrity check. Images, `consent`, and `traceId` are signed and must
reach the API unchanged.

Request format, image limits, and the other endpoints are described in
[API integration](api-integration.md).

## Injection-attack settings

Injection-attack sensitivities are verification settings in `configuration`:

```json
{
    "verification": {
        "settings": {
            "untrustedContentSensitivity": "Level5",
            "sdkIntegritySensitivity": "Level5",
            "untrustedDeviceSensitivity": "Disabled"
        }
    }
}
```

Each of `untrustedContentSensitivity`, `sdkIntegritySensitivity`, and
`untrustedDeviceSensitivity` accepts `Disabled` or `Level1` through `Level10`.
An omitted setting uses `Level5`. `Disabled` skips the check, which is then
reported as `NotPerformed`. `configurationUsed.verification.settings` always
returns the three values that were applied.

These checks run only when the request carries a real SDK payload that matches
its images. A server-supplied image without that payload does not evaluate
them.

## Results

The response groups the results under
`verification.checks.injectionAttackCheck`. `sdkPayloadIntegrityCheck` reports
whether the SDK payload still matches its signature. The three semantic checks
are tiered: each has `result` and `passesAtOrBelowSensitivity`. All four leaves
are present. A leaf that was not evaluated is `NotPerformed`, and its
sensitivity boundary is `NotApplicable`.

A failed injection-attack check behaves like any other failed check: it appears
in `verification.failedChecks`, makes `injectionAttackCheck` `Fail`, and the
verdict is `Reject`.
