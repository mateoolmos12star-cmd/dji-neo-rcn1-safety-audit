# Attribution

## Upstream Neo 2 client

The Neo 2 client source, protocol implementation, and `neo2_control` package
in this repository are from the upstream project
[smichea/dji-neo2-lan-client](https://github.com/smichea/dji-neo2-lan-client),
originally developed by Sébastien Michea and distributed under the MIT
license. See [LICENSE](LICENSE) for the applicable terms.

## Independent RC-N1 research

Harrison Mateo Olmos Forero independently conducted the RC-N1 hardware
investigation, Linux USB communication analysis, stick-channel mapping and
calibration, and developed a separate adapter, safety gate and offline tests.
This research is distinct from the upstream Neo 2 client.

The RC-N1 adapter, bridge, safety gate and RC-N1-specific tests are not
included in this repository. A separate prototype used the upstream
`virtual_joystick()` serializer to check packet encoding in memory. It does not
send packets to the Neo 2: integration with the Neo 2 network transport has
not been implemented or validated.

## Protocol research reference

The DUML framing, reliable UDP transport structure, and initial BLE UUID leads
were informed by Leonardo Silva's MIT-licensed `lslv1243/neo-control` research:

https://github.com/lslv1243/neo-control

Those public protocol structures are research references, not evidence that
DJI Neo 1 commands are valid for DJI Neo 2. Selected Neo 2 flight commands in
the upstream client remain experimental; documented validation is limited to
the trials described in `docs/VALIDATION.md`.
