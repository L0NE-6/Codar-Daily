# Changelog

## v1.0.1 - 2026-12-29

- Activity center: claim `free-model` / `invite-model` free-model campaigns after
  the daily sign-in (claim mode; skipped with `--status`).
- Outbound fingerprint: account-side requests to `api.kuaipaper.com` now use
  `User-Agent: Go-http-client/2.0` (official sidecar is HTTP/2); activity-side
  requests to `api.claw.speedai.com` keep `Go-http-client/1.1`.
- Tests cover the split UA and activity claim flows; 32 offline tests pass.

## v1.0.0 - 2026-11-24

- Initial independent Codar daily check-in runner.
- Multi-account token and cookie inputs.
- Strict server-side status readback before reporting success.
- JSONL per-account output and summary.
- GitHub Actions tests, scheduled claim, and report artifact.
- Offline unittest coverage for authentication, status, claim, readback,
  isolation, redaction, and configuration paths.
