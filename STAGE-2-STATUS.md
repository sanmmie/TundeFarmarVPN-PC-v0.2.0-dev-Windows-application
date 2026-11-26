# Stage 2 engineering status

## Implemented in this milestone

- Integration wrapper for the official WireGuard for Windows executable.
- Detection of an existing WireGuard installation.
- Basic `.conf` structure checks before service installation.
- Explicit install/remove commands for WireGuard tunnel services.
- Unit tests for configuration structure checks.

## Not implemented — do not infer otherwise

- TundeFarmarVPN Windows Service or authenticated IPC.
- Windows Filtering Platform (WFP) kill switch.
- Boot-time fail-closed protection.
- Automatic tunnel recovery or gateway failover.
- AmneziaWG.
- VPN gateway fleet, accounts-free provisioning, or exit locations.
- DNS leak protection, IPv6 leak protection, or independent leak-test results.
- Desktop GUI.

The WireGuard commands invoke the official WireGuard for Windows executable. They require an administrator-elevated terminal for service installation/removal. The application does not install WireGuard itself.

## Test commands

```powershell
go test ./...
go vet ./...
go build -o .\bin\tundefarmar.exe .\cmd\tundefarmar
.\bin\tundefarmar.exe wireguard-detect
.\bin\tundefarmar.exe wireguard-config-check .\path\to\profile.conf
```

Only use a VPN profile from a provider or server you trust. A successful structure check does not prove the keys, endpoint, routing, or server are valid.

## Safety gate before kill-switch work

Implement WFP in a disposable Windows VM with console access and a tested rollback path. Do not deploy a default-deny policy on a daily-use machine during development. A defective policy can cut off network access.
