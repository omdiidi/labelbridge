# Architecture

Goals
- AirPrint works from iPhone Find Printer
- Local HTTPS /print endpoint for n8n
- Supported printer list, plug and play drivers
- Secure, reliable, fast, reconnects after failures
- Ethernet supported
- Factory reset and tamper resistance
- Standalone, no dependency on a personal server

Monorepo modules
- device-os: base OS decisions, hardening, first boot
- provisioning: WiFi QR setup portal, captive portal, ethernet rules, reset flow
- printing: CUPS queues, driver modules, auto detect by USB IDs, 4x6 defaults
- airprint: Avahi service publishing, naming, media defaults validation
- api: local HTTPS print service for PDF and PS
- connectivity: outbound remote support channel and reconnect logic
- management: status UI, logs, health checks, update path
- licensing: subscription enforcement for premium features, grace periods
- ci: build pipelines and release artifacts

Build stages
1 foundation
2 printing core
3 airprint
4 local api
5 connectivity and support
6 licensing
7 packaging and scale
