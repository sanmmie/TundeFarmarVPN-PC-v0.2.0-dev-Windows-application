# Threat model

## Assets
- User traffic confidentiality and integrity.
- WireGuard private keys and tunnel configuration.
- Correct enforcement of the kill-switch policy.
- Integrity of gateway metadata and update artifacts.

## Threats
- Tunnel process crash or hang.
- Network change, NAT rebinding, DNS endpoint change.
- Gateway outage or malicious gateway.
- GUI crash or user-session logout.
- Unprivileged local process attempting to alter policy.
- Malicious or compromised update/package.

## Design requirements
- Firewall policy is independent of GUI and tunnel process.
- Fail closed when tunnel health cannot be proven.
- Only the current tunnel endpoint and required local control traffic may bypass the tunnel.
- Private keys never appear in logs, command-line arguments, crash reports, or UI diagnostics.
- Gateway registry and updates must be authenticated and integrity-protected.
- Do not promise anonymity: VPNs move trust from the local network to the VPN operator and exit network.

## Out of scope for the first scaffold
- Protection against a compromised OS or administrator.
- Protection against browser fingerprinting, account tracking, malware, or endpoint compromise.
- Guaranteed access on networks that block all supported tunnel transports.
