# Roadmap

## Milestone 0 — Foundation (current)
- [x] Go module and CLI
- [x] Configuration validation
- [x] Gateway ranking policy
- [x] Recovery decision policy
- [x] Platform adapter contracts
- [ ] Windows service host
- [ ] Real WireGuardNT adapter
- [ ] WFP enforcement adapter

## Milestone 1 — Windows security core
- Implement a Windows service with service recovery actions.
- Authenticate local IPC; reject unprivileged policy changes.
- Integrate the official WireGuard for Windows tunnel service/manager through documented interfaces.
- Build WFP policy in a disposable VM, starting with audit-only validation.
- Verify policy persistence across reboot, sleep/resume, network changes, and service crash.

## Milestone 2 — Resilience
- Probe endpoint reachability and tunnel health independently.
- Refresh DNS endpoints without writing query history to disk.
- Implement bounded retry/backoff and gateway failover.
- Keep the firewall armed until a valid tunnel handshake and route verification succeed.

## Milestone 3 — Desktop UI
- Wails + Svelte.
- Three states only: connected, reconnecting, disconnected.
- GUI is an IPC client; it never owns the tunnel lifecycle.

## Milestone 4 — Linux port
- Kernel WireGuard, nftables, systemd.
- Equivalent boot-time fail-closed tests.

## Milestone 5 — Release
- AmneziaWG integration after primary engine is stable.
- Reproducible builds, signing, SBOM, dependency audit.
- Publish test methodology and measured recovery/leak results.
