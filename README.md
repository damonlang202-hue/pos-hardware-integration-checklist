# POS Hardware Pre-Deployment Integration Checklist (ISV & Rollout Guide)

A practical, vendor-neutral bench verification checklist maintained by the engineering team at **[Shenzhen PENPOS Technology](https://www.penpostech.com/)** for POS software developers (ISVs), retail IT teams, and regional hardware distributors preparing multi-store rollouts.

> Need to generate a matched lane BOM in 60 seconds? Use our free browser tool: **[POS Hardware Lane Configurator & Compatibility Checker](https://www.penpostech.com/pos-hardware-configurator/)** (no signup required).

## 1. Host Terminal & OS Validation
- Confirm target OS image before sample shipment: **Windows** (Intel J6412 / Core i3 / i5), **Android** (RK3568 / Android 11–14), or **Linux / Web Kiosk**.
- Validate dual-display resolution, touch mapping, and customer-facing screen rotation on your live POS build.
- Lock motherboard revision, display panel, and I/O port layout on your approved pilot unit before committing to batch replenishment.
- Reference hubs: [POS Terminal Manufacturer](https://www.penpostech.com/pos-terminal-manufacturer/) · [Dual-Screen POS Systems](https://www.penpostech.com/dual-screen-pos-system/)

## 2. 80mm Thermal Receipt & Label Printer Checks
- Confirm command set (**ESC/POS** for receipts; **TSPL / ESC/POS** for barcode labels) and regional character code pages.
- Test USB vs. Ethernet (LAN) reconnection behavior after power cycling—critical for QSR and kitchen environments.
- Verify auto-cutter behavior on your actual thermal paper roll thickness and confirm front-output splash protection for beverage counters.
- Reference hub: [Thermal Receipt & Label Printer OEM](https://www.penpostech.com/thermal-printer-manufacturer/)

## 3. RJ11 Cash Drawer Voltage Alignment (12V vs. 24V)
- Most commercial 80mm thermal printers drive a **24V** pulse through the RJ11 drawer kick port, while compact terminals or legacy counters may expect **12V**.
- Always confirm solenoid voltage and RJ11 pinout on your bench sample before bulk shipping to prevent coil overheating or stuck drawers on installation day.

## 4. Self-Service Kiosks & Kitchen Display Systems (KDS)
- **Kiosks**: Verify front-access 80mm paper roll loading, 2D QR scanner read angle on smartphone screens, and card-reader payment bracket cutout drawings on one pilot unit. ([Self-Service Kiosk OEM Hub](https://www.penpostech.com/self-service-kiosk-manufacturer/))
- **KDS**: Prefer fanless sealed industrial panel PCs with VESA mounting to resist kitchen grease and heat, paired with a LAN backup kitchen printer. ([KDS Hardware Hub](https://www.penpostech.com/kitchen-display-system-hardware/))

## 5. Regional Power & Legal-for-Trade Compliance
- Confirm exact AC plug and voltage standard (110V North America, 230V EU Schuko, UK Type-G, GCC, SEA, or AU/NZ) on the sample PO.
- For grocery/deli checkout scales, verify local legal-for-trade metrology requirements before export.

## Downloadable PDF Checklist
Download the printable acceptance checklist PDF: **[PENPOS POS Hardware Sample Acceptance Checklist (PDF)](https://www.penpostech.com/wp-content/uploads/2026/11/penpos-pos-hardware-sample-acceptance-checklist.pdf)**

## Interactive BOM & Compatibility Tool
Configure a complete lane hardware bill of materials (terminal, 80mm thermal printer, 2D scanner, RJ11 cash drawer, kiosk, and KDS) online: **[PENPOS POS Hardware Lane Configurator](https://www.penpostech.com/pos-hardware-configurator/)**

## Interactive POS Engineering & Procurement Q&A Guides (2026)

- [OEM POS Hardware for Odoo POS, Loyverse & Web-Based POS: ESC/POS, OPOS & Android SDK Guide](https://www.penpostech.com/pos-hardware-odoo-loyverse-web-pos-integration-guide/) — Software-to-hardware compatibility matrix for cloud, Android, and browser POS platforms (USB/LAN/Bluetooth ESC/POS, HID vs. Virtual COM scanners, silent printing).
- [12V vs 24V RJ11 Cash Drawer & RS232 Serial Wiring Guide for 80mm POS Thermal Printers](https://www.penpostech.com/12v-vs-24v-rj11-cash-drawer-rs232-wiring-guide/) — Voltage matching (24V desktop 80mm printer DK ports vs. 12V solenoids), ESC/POS drawer-kick commands, and native DB9 RS232 ports for scales and fiscal printers.
- [Windows 11 IoT Enterprise LTSC vs. Windows 11 Pro vs. Android for Multi-Store POS Rollouts](https://www.penpostech.com/windows-11-iot-ltsc-vs-win11-pro-vs-android-pos-guide/) — OS stability, Unified Write Filter (UWF) lockdown, fiscal driver support, and ARM vs. Intel x86 tradeoffs for retail chains.
- [Folding POS Stands & Export Cartons: How Importers Cut Air-Freight Volumetric Weight (CBM)](https://www.penpostech.com/folding-pos-stand-air-freight-volumetric-weight-cbm-guide/) — How folding stands, detachable VESA mounts, and custom EPE foam cartons reduce DHL/air-freight chargeable volumetric weight.
