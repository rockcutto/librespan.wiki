LibreSpan is a provider-independent XMPP messenger. You can use an existing XMPP service or deploy your own communication infrastructure.

The following components can be deployed independently:

## XMPP Server

[ejabberd](https://github.com/processone/ejabberd) provides the foundation for messaging, group chats, message archives, account management and federation.

## LibreSpan Push Gateway

A self-hosted gateway for delivering encrypted wake-up notifications through Web Push, with support for compatible FCM and UnifiedPush transports.

- [Push Gateway](https://github.com/rockcutto/xmpp-admin/tree/main/push-gateway)

## XMPP Admin

A lightweight web administration panel with native invitation management, registered accounts, active sessions, online rooms, infrastructure health and optional Push monitoring.

It also provides a modular setup wizard for deploying a new ejabberd server or extending an existing installation.

- [XMPP Admin](https://github.com/rockcutto/xmpp-admin)
- [Server Deployment Guide](https://github.com/rockcutto/xmpp-admin/blob/main/docs/SERVER-STACK.md)

All components are optional. LibreSpan does not require project-operated infrastructure or a specific XMPP provider.

**Status:** The server deployment toolkit and Push Gateway are currently pre-release software.