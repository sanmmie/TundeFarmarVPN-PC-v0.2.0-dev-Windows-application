# TundeFarmarVPN PC — Stage 2 development build

This is an early Windows development build. It can detect and invoke the official WireGuard for Windows executable to install/remove a tunnel service, and it can perform a basic structural check on a WireGuard profile.

It is NOT a complete consumer VPN. It does not provide VPN servers, an always-on kill switch, a TundeFarmarVPN Windows service, automatic failover, AmneziaWG, DNS/IPv6 leak protection, or a graphical interface. Do not rely on it as a privacy or security product.

Commands (run from an elevated PowerShell window where indicated):

```powershell
.\TundeFarmar.exe help
.\TundeFarmar.exe wireguard-detect
.\TundeFarmar.exe wireguard-config-check C:\path\to\profile.conf
# Admin required; installs a tunnel service through official WireGuard for Windows:
.\TundeFarmar.exe wireguard-install C:\path\to\profile.conf
# Admin required; removes a tunnel service by tunnel name:
.\TundeFarmar.exe wireguard-remove <tunnel-name>
```

Only use profiles from a VPN provider or server you trust. A structural check does not validate cryptographic keys, endpoint reachability, routing, or server identity.
