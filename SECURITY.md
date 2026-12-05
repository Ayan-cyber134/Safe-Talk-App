# Security Policy

Safe Talk takes communication privacy and application security seriously.

This document explains the security features, responsible disclosure process, and precautions users should follow when using the application.

## Security Features

### End-to-End Encryption

Safe Talk is designed to protect supported message contents using encryption between communicating devices.

Its cryptographic components include:

- **X25519** – Public-key agreement.
- **HKDF-SHA256** – Cryptographic key derivation.
- **AES-256-GCM** – Authenticated encryption.

The signaling service coordinates connections and is not intended to receive plaintext chat messages.

### Peer-to-Peer Communication

Safe Talk uses WebRTC to establish connections between devices.

Where network conditions permit, communication can take place directly between peers. Some connections may require a relay service.

### Invitation Security

Connections use private invitations to allow participants to join a session.

Users should:
- Share invitations only with their intended recipient.
- Never post invitations publicly.
- Avoid forwarding invitations to unknown people.
- Create a new invitation if an existing one may have been exposed.

### Safety Phrase Verification

When available, Safe Talk displays a safety phrase intended to help participants detect possible connection interception.

Both participants should independently compare their phrases through a trusted channel.

A matching phrase is meaningful only when both participants actually compare it.

## User Security Recommendations

To improve your security:

1. Download Safe Talk only from an official release source.
2. Keep the application updated.
3. Use a device protected by a secure screen lock.
4. Avoid installing modified or unofficial APKs.
5. Never share private invitations with strangers.
6. Independently verify safety phrases.
7. Keep your Android operating system updated.
8. Do not share screenshots containing sensitive connection information.

## Known Security Limitations

No application can guarantee complete protection against every attack.

Users should understand the following limitations:

- Encryption does not automatically verify a person's real-world identity.
- Anyone who obtains a valid bearer invitation may be able to attempt to join its session.
- TURN relay credentials may be reused while valid if exposed.
- Network attacks can interrupt connections.
- Metadata such as connection timing and network information may still be exposed.
- A compromised device can expose information before encryption or after decryption.
- Application obfuscation does not prevent all reverse engineering.
- Rate limiting cannot guarantee protection against large-scale distributed denial-of-service attacks.

## Reporting a Vulnerability

We welcome responsible security reports.

If you discover a security vulnerability, please report it through the official Safe Talk security contact or repository issue process.

When reporting a vulnerability, include:

- A clear description of the issue.
- Steps to reproduce it.
- The affected application version.
- The affected Android version.
- Relevant logs or screenshots with sensitive information removed.
- A suggested mitigation, if known.

## Responsible Disclosure

Please follow responsible disclosure practices:

- Do not exploit vulnerabilities against other users.
- Do not access other people's private conversations.
- Do not publicly disclose an unpatched vulnerability.
- Give the maintainers reasonable time to investigate and fix the issue.
- Avoid actions that disrupt the service or expose user data.

## Security Updates

Security fixes and improvements may be included in application updates.

Users should install updates from the official distribution source and avoid outdated or unofficial builds.

## Scope

This policy covers security issues affecting:

- Safe Talk Android application.
- Encryption and key exchange.
- Invitation and room security.
- WebRTC communication.
- Signaling infrastructure.
- Privacy-sensitive application behavior.

## Final Notice

Safe Talk is an actively developing privacy-focused application.

Its security should not be considered independently audited or guaranteed unless a specific independent audit has been completed and published.

Protect your device, keep invitations private, and verify the people you communicate with.
