*Last updated: December 20, 2026*

## Current Development Status

LibreSpan 0.9.x remains the public beta series.

| Version | Status |
|---|---|
| 0.9.5 | Latest public release |
| 0.9.6 | Release candidate — feature freeze |

LibreSpan 0.9.5 is available through GitHub Releases and F-Droid.

Development of 0.9.6 has entered the release stabilization phase. New feature development is frozen while real-device testing and regression validation continue.

- [GitHub Releases](https://github.com/rockcutto/librespan/releases)
- [F-Droid](https://f-droid.org/packages/com.librespan/)
- [Release candidate branch](https://github.com/rockcutto/librespan/tree/fix/096-bug)

## Current Capabilities

- OMEMO end-to-end encryption.
- Secure Content Store with protected message and media storage.
- App Lock and optional High Security mode.
- Local message search.
- Audio and video calls via Jingle/WebRTC.
- Multi-user chats (MUC).
- Message Archive Management (MAM).
- HTTP File Upload.
- UnifiedPush notifications.
- XMPP Stream Management.
- Stanza and occupant identifiers.
- Message retraction and moderation.
- Account creation via invitations.
- Integrated chat media gallery.
- Modern, customizable Android interface.

## LibreSpan 0.9.6

### Security

- Strict inbound XMPP XML Security Layer enabled by default.
- XML structure validation and resource limits.
- Regression tests for malformed XML and connection lifecycle isolation.
- Dedicated XML fuzzing infrastructure.
- XML security observation and diagnostics.
- Upstream XML and TLS security fixes.
- Updated Bouncy Castle cryptographic library.
- Improvements to Secure Content Store reliability and recovery.

### Synchronization and Reliability

- More resilient MAM and MUC history recovery.
- Improved message identity verification and deduplication.
- Safer handling of archived message corrections.
- Improved recovery after interrupted connections.
- Automatic background history recovery bounded to the last five days.
- Older history remains accessible through manual scrolling.
- More efficient protected content persistence.
- Reduced overhead from background UI updates.

### Privacy and Usability

- Local ignore list for individual group chat participants.
- Optional removal of known tracking parameters from web links.
- Compact visual representation of long URLs.
- Selection of supported external camera applications.
- Improved outgoing media album handling.
- More consistent interface spacing, transitions and unread indicators.
- Unified developer diagnostics interface.

## Priorities

- Security and data integrity.
- Crash prevention and regression fixes.
- Compatibility with different XMPP servers and clients.
- Reliable message delivery and history synchronization.
- Call and notification reliability.
- Performance and interface consistency.
- Documentation and translations.


## Future Development

Potential workstreams beyond the 0.9.x series include:

- OMEMO 2 support.
- Adoption of newer XMPP extensions.
- Further security and privacy improvements.
- Networking and performance improvements.
- Continued interface refinement.
- Independent security review and expanded technical documentation.

These are development directions, not release commitments.


## How to Contribute

Contributions are welcome in the following areas:

- Reproducible bug reports.
- Testing on different Android devices.
- XMPP server and client interoperability testing.
- Security research and code review.
- Documentation and localization.

Please include the application version, Android version and steps to reproduce the issue when submitting a bug report.

- [Issue Tracker](https://github.com/rockcutto/librespan/issues)
- [Weblate Translations](https://hosted.weblate.org/projects/librespan/)

---

[Home](Home) · [Security](Security-Model) · [XMPP/XEPs](XMPP-and-XEP-Support) · [Build](Build-and-Reproducibility) · [FAQ](FAQ-and-Known-Limitations)

LibreSpan — open-source XMPP for Android.