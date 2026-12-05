Safe Talk

Private conversations. Direct connections. Your privacy matters.

Safe Talk is a privacy-focused Android communication app designed around end-to-end encrypted messaging and peer-to-peer communication.

It uses modern cryptographic techniques to protect message exchanges, while WebRTC enables real-time voice and video communication between connected users.

Features

- End-to-End Encryption: Encrypted communication using X25519 key exchange, HKDF-SHA256, and AES-GCM.
- Peer-to-Peer Messaging: Exchange messages through WebRTC DataChannels.
- Voice & Video Calls: Real-time communication powered by WebRTC.
- Secure Invitations: High-entropy, 256-bit invitation tokens for connecting peers.
- Safety Phrase Verification: Compare a shared safety phrase to help detect man-in-the-middle attacks.
- Replay Protection: Reject previously accepted or out-of-order encrypted packets.
- Temporary Signaling: Workers handle connection setup and signaling rather than storing chat messages.
- TURN Support: Relay connectivity for messaging when direct peer-to-peer connections are unavailable.

Privacy-Focused Architecture

Safe Talk is designed to minimize reliance on centralized message storage. Its signaling infrastructure facilitates peer discovery and connection establishment, while encrypted communication takes place between connected devices.

Project Goal

The goal of Safe Talk is to provide a straightforward, privacy-focused communication experience with encrypted messaging and real-time calling, while keeping users in control of their conversations.

Safe Talk — Communication without unnecessary exposure.
