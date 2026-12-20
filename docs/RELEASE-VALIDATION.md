# Public snapshot validation — 2026-11-04

Publication checks use the exported source and a fresh Python 3.13.16 virtual
environment, with the optional 3D dependency installed over HTTPS from public
commit `e14ec1702e934d473c3327bcaaeeafba061bc127` of `spatial-capture-3d`.

- Focused Python suite: **256 passed** in 15.40 seconds. Coverage includes
  anonymized BLE addresses, btsnoop fixtures, camera/flight connection,
  incident/recovery handling, operator pages, CLI, video publishing and the
  public plaintext log analyzer.
- Home-server integration tests: **5 passed**.
- Complete current suite collection: **3,272 tests**, no collection errors.
  The complete client suite was not run to completion for this release.
- The Python wheel builds and installs successfully in a new environment,
  including its optional public 3D dependency. Both CLIs and packaged HTML
  resources are available from the installed packages outside the checkout.
- Installed-wheel simulation scenarios: normal, control loss, ACK loss,
  telemetry loss and link loss. These are virtual-time checks, not flights.
- The candidate OpenDeviceDB record validates against upstream schema blob
  `868e42201e27f0aee791a79f61eddf45851d9da6`; it is not submitted by this release.
- Snapshot secret-scan findings were reviewed as hashes, packet vectors,
  synthetic identifiers and deliberately invalid test credentials. No live
  credential was identified in that review; future changes need their own review.

## Earlier checks and correction

An initial sequential exploratory run was interrupted after 404 passes.
A subsequent exploratory whole-suite run was interrupted after 1,864 passes
and one collection error: the log analyzer still imported the omitted SDK
log decoder. The public analyzer now reads plaintext only and rejects
encrypted SDK logs before writing reports. Its five focused tests pass,
including that rejection. Final collection and the focused suite above pass.
These interrupted runs do not establish full-suite success.

The independent 3D snapshot has its own complete Python result:
**334 passed, 4 skipped**, plus **5 JavaScript tests passed**. Optional native
GPU runtimes and physical calibration are not qualified by publication checks.
No device connection or aircraft operation was performed for this release.

## Update validation — 2026-11-10

543 targeted tests pass against this repository's `src/` with Python 3. They
cover the owner, controller, flight channel, connection, web page, programs,
sessions, proximity and translation profile. The full suite was not
qualified. During publication, no aircraft was operated, and the files were
scanned for private device addresses and domains.

## Review update — 2026-12-19

- Offline flight/WLM regression tests: **78 passed** across
  `test_flight_channel.py`, `test_flight_wlm_preflight.py` and
  `test_wlm_link.py`.
- Full-suite collection found **2,970 tests** and **8 collection errors**
  because optional modules `numpy` and `spatial_capture` are not installed in
  the current environment. The full suite was not run.
- No device or aircraft was connected for these checks. The review and
  remaining coverage are summarized in
  [the RC-N1 / Neo 2 audit](RCN1-NEO2-CONTINUIDAD.md).

## Post-publication verification — 2026-12-20

- `.venv/bin/python -m pytest -q tests/test_flight_wlm_preflight.py`:
  **24 passed, 0 failed, 0 skipped** in 0.19 seconds.
- `.venv/bin/python -m pytest -q tests/test_flight_channel.py tests/test_wlm_link.py tests/test_wlm_camera_reconnect.py`:
  **80 passed, 0 failed, 0 skipped** in 5.10 seconds.
- Across these two non-overlapping test commands: **104 passed, 0 failed,
  0 skipped**. The tests use simulated links and localhost fixtures; no RC-N1
  or Neo 2 was connected and no flight command was transmitted.
- The full suite was not run or recollected during this check. The previous
  2026-12-19 collection recorded 2,970 tests and 8 collection errors due to
  missing optional `numpy` and `spatial_capture` dependencies.
- The new stale-peer WLM test rejects pending ordinary control and a LAND
  whose deadline has expired. It does not isolate whether a still-valid LAND
  is permitted after the peer becomes stale. Same-generation peer recovery is
  now covered by an offline regression test. See the
  [RC-N1 / Neo 2 audit](RCN1-NEO2-CONTINUIDAD.md) for details and limits.
