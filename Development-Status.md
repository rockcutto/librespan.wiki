LibreSpan 0.9.x is the current beta line. The latest release is 0.9.1

The primary goal of this phase is to stabilize the public Android client, validate compatibility with real XMPP servers, and remove blockers before a stable release.

## Already in the current line

- OMEMO.
- Secure Content Store.
- Protected text/media paths.
- App Lock.
- High Security.
- MAM.
- HTTP Upload.
- UnifiedPush.
- Stream Management.
- Jingle/WebRTC calls.
- MUC.
- XEP-0359 stanza IDs.
- XEP-0424 message retraction.
- XEP-0425 message moderation.
- XEP-0421 occupant IDs.
- XEP-0401 account-creation invites.

## Focus before stable release

Priority goes to:

1. crash/blocker fixes;
2. security regressions;
3. interoperability;
4. data-integrity issues;
5. call reliability;
6. MUC/MAM correctness;
7. UI polish when it does not increase stability risk.

## After 0.9

Separate post-release workstreams may include:

- OMEMO 2;
- rich media based on newer XMPP/XEP mechanisms;
- additional security hardening;
- further local transport and networking improvements;
- deeper documentation and independent review.

## Why there are no dates

The roadmap is not a promise of a release date.

Priorities may change when:

- a security blocker is discovered;
- a data-loss issue appears;
- interoperability breaks;
- a server implementation exposes a new edge case;
- F-Droid or Android introduces a mandatory requirement.

## How to help

Useful contributions include:

- reproducible bug reports;
- testing across Android devices;
- testing different XMPP servers;
- interoperability testing with other XMPP clients;
- security review;
- code review;
- documentation;
- translations.

When opening an issue, include the LibreSpan version, Android version, and the smallest reproducible scenario.
