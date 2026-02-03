# Roadmap

This project has one ongoing target: a standalone label print bridge that provides:
- AirPrint printing from iPhone Find Printer
- A local HTTPS /print endpoint for n8n HTTP POST
- Plug and play support for a supported list of label printers
- Strong security, reliability, and recovery
- WiFi provisioning via QR + captive portal, plus Ethernet support
- Factory reset and safe remote support access

Work areas (build in this order)
1 provisioning
2 printing core
3 airprint
4 local api
5 management and health
6 connectivity and remote support
7 licensing
8 packaging and scale

Definition of done
- Fresh OS -> provision WiFi -> plug printer -> AirPrint works and prints 4x6 correctly
- n8n can POST a 4x6 PDF or PS to /print and it prints fast
- Power loss, internet loss, printer unplug all recover automatically
- Factory reset wipes WiFi, tokens, queues, and returns to provisioning mode
