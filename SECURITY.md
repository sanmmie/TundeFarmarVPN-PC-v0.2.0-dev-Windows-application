# Security policy

## Current security status

The initial repository is a non-networking scaffold. It does not establish a VPN tunnel or enforce a firewall policy. Do not use it to protect sensitive traffic.

## Reporting

Please report vulnerabilities privately to the project maintainer before public disclosure. Do not include private keys, live VPN configurations, personal traffic captures, or other sensitive user data in reports.

## Required security properties before production

- WFP policy installed by a privileged service, not the GUI.
- Fail-closed behavior on service crash, tunnel loss, reboot, upgrade, and uninstall.
- Explicitly scoped endpoint exceptions; no broad outbound allow rules.
- Authenticated local IPC with strict caller authorization.
- Private keys protected using Windows DPAPI or an equivalent OS credential facility.
- No persistent connection, DNS, destination, or handshake logs.
- Reproducible builds and dependency review.
- Independent leak tests on physical and virtual network interfaces.
