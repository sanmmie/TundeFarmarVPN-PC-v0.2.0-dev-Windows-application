# Windows implementation notes

- Target Windows 10/11 x64 initially.
- Use a dedicated Windows Service for tunnel and firewall lifecycle.
- The service must start automatically and recover after failure.
- Keep the GUI unprivileged; use authenticated local IPC.
- Use Windows Filtering Platform for policy enforcement. Do not rely on GUI state or route changes alone.
- Prefer the official WireGuard for Windows distribution and supported management interfaces. Do not bundle unverified drivers.
- Store private material using DPAPI or Windows Credential Manager; never store plaintext keys in JSON.
- Installer and uninstaller must preserve fail-closed behavior and clearly explain the consequences of removing the service.

## WFP engineering gate

Do not deploy default-deny filters to a daily-use machine during development. Implement and validate in a disposable VM first. Test rollback and recovery with console access. A faulty policy can cut off remote administration and network access.

## Boot-order acceptance

The firewall guardian must be armed before ordinary outbound traffic is permitted. The service must not briefly open the network while waiting for the GUI, user login, DNS, or tunnel process.
