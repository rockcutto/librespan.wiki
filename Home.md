# LibreSpan

**LibreSpan** is a modern Android XMPP messenger derived from Conversations through the AnotherIM line. It keeps compatibility with standard XMPP infrastructure while focusing on stronger local data protection, a clearer user experience, and predictable client behavior.

> Current status: **beta 0.9**. The project is actively evolving, so some features and UI details may change.

## What makes LibreSpan different

- OMEMO message encryption.
- Protected local text and media storage through the Secure Content Store.
- App Lock and High Security mode.
- Jingle/WebRTC audio and video calls.
- Images, video, audio, files, and voice messages.
- MAM, HTTP Upload, Stream Management, and UnifiedPush.
- Modern MUC/channel handling.
- XMPP feature support without locking the user to one provider.

## LibreSpan does not require a separate network

LibreSpan does not use a closed proprietary messaging protocol and does not require a special LibreSpan account.

You sign in with a normal XMPP JID:

```text
user@example.org
```

You can use a compatible XMPP server of your choice. Available features depend on what the selected server supports.

## Start here

- [Getting Started](Getting-Started)
- [Security Model](Security-Model)
- [Secure Content Store](Secure-Content-Store)
- [XMPP & XEP Support](XMPP-and-XEP-Support)
- [Build & Reproducibility](Build-and-Reproducibility)
- [FAQ & Known Limitations](FAQ-and-Known-Limitations)
- [Development Status](Development-Status)

## Security

LibreSpan separates several protection layers:

1. TLS protects the connection to the XMPP server.
2. OMEMO provides end-to-end encryption for supported messages.
3. Secure Content Store protects local text and media storage.
4. App Lock restricts access to the application UI.
5. High Security strengthens protection of local key material.

See [Security Model](Security-Model) for details.

## Compatibility

LibreSpan is designed for the standard XMPP ecosystem. It can communicate with other compatible XMPP clients when both sides support the required protocols and extensions.

## Source code and licensing

The application is distributed as free software. The main Android application is distributed under **GNU GPLv3**, while some independently authored files may carry their own compatible file-level licenses and SPDX markers.

See `LICENSE`, `NOTICE`, `SECURITY.md`, and the provenance/licensing documentation in the repository for details.

## Important boundary

LibreSpan can strengthen local data protection, but it cannot make a compromised operating system trustworthy. Root-level malware, OS vulnerabilities, or physical control of an already unlocked device may fall outside the application's protection model.
