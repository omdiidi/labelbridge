# Printer Support

This file stays high level until specific printer models are provided.

Planned approach
- Support only a defined list of printer models
- Each supported model gets a driver module that handles:
  - detection (USB vendor and product IDs)
  - driver install (filter and PPD or native language path)
  - queue creation and defaults (4x6)
  - validation test

Add models only when user provides explicit printer info.
