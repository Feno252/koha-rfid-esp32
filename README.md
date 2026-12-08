# RFID Library Traceability for Koha (ESP32 + PN5180)

An open-source, low-cost RFID desk station that automates book loans, returns and inventory in a university library by integrating with [Koha](https://koha-community.org/) through the SIP2 protocol.

> **Project status: design and planning stage.** The research, requirements, architecture and work plan are complete. Development starts in **March 2027**. This repository does not contain working firmware yet; see the [Roadmap](#roadmap).

## Background

The library of the Universidad de Defensa de Honduras (UDH), located in El Ocotal, serves more than 2,000 students. Today a single staff member handles shelving, inventory, user service and loans. Loans are recorded in paper logbooks, and student identity is checked by eye on the physical ID card. This causes delays, human error and no real-time traceability of the collection.

UDH already runs Koha as its integrated library system, but it has no RFID hardware or automated loan process. Commercial RFID library systems are proprietary and hard for many institutions in the region to adopt.

## Goal

Design, build and validate a desk-based RFID station that:

- Identifies the borrower by reading the UID of the existing RFID student ID card.
- Identifies each book by an ISO 15693 tag.
- Registers loans and returns in Koha in real time.
- Speeds up inventory by reading items in batches.
- Is built with widely available hardware and free software, so other libraries using Koha can reproduce it.

Out of scope for the first version: anti-theft gate and handheld inventory reader (planned as future extensions).

## System architecture

```
 Student ID card ─┐
                  ├─► ESP32 + PN5180 ──Wi-Fi 2.4 GHz──► Middleware ──SIP2 (port 6001)──► Koha
 Book RFID tag  ──┘   (desk station)    MQTT/WebSocket   (Python / Node.js,             (existing
                                                          runs on the Koha VM)            server)
```

| # | Component | Description |
|---|-----------|-------------|
| 1 | **RFID tags** | NXP ICODE SLIX2 (ISO 15693) on every book. Barcode + ISO 28560 data model + AFI. |
| 2 | **Student ID card** | UID of the institutional RFID card is read to validate identity. |
| 3 | **Reader station** | ESP32 + PN5180 module (SPI). Reads, writes and verifies tags. |
| 4 | **Middleware** | Python/Node.js service on the Koha virtual machine. Process logic and SIP2 queue. |
| 5 | **Koha integration** | SIP2 (port 6001) and REST API for loans, returns and inventory. |
| 6 | **Local network** | Wi-Fi 2.4 GHz. MQTT or WebSocket between the station and the middleware. |

### SIP2 messages used

| Message | Purpose |
|---------|---------|
| `11` | Checkout (loan) |
| `09` | Check-in (return) |
| `17` | Item information |

## Hardware

| Item | Specification | Qty | Function |
|------|---------------|-----|----------|
| PN5180 module | ISO 15693 / 14443, SPI, 3.3 V | 1 + 1 spare | RF communication |
| ESP32 | Wi-Fi 2.4 GHz, SPI, ESP-IDF | 1 + 1 spare | Control and network link |
| HF antenna | 13.56 MHz, suited to a book surface | 1 | Read range |
| SLIX2 tags | HF, adhesive, ISO 15693 | ~1,800 | Item identification |
| Power supply | 5 V / 2 A, stable | 1 | Power |
| Enclosure + indicators | Plastic, LED and buzzer | 1 | Desk use |

## Software

- **Firmware:** ESP-IDF, using the `jef-sure/pn5180` component (ISO 15693 and ISO 14443 support).
- **Middleware:** Python or Node.js. Receives events over MQTT/WebSocket, applies the loan logic and sends SIP2 messages to Koha.
- **Koha:** version 26.05, SIP2 enabled with `koha-sip --enable <instance>` and configured in `SIPconfig.xml`.
- **Inventory:** the middleware generates a barcode file for Koha's *Tools > Inventory*.

## Roadmap

The work plan covers 14 weeks, starting in March 2027.

| Weeks | Activity | Status |
|-------|----------|--------|
| 1-2 | Requirements, design and parts ordering | Planned |
| 3-4 | Phase 1: desk station and tag reading | Planned |
| 5-6 | Phase 2: barcode and AFI writing, SIP2 setup in Koha | Planned |
| 7-8 | Phase 3: inventory (file for Koha's inventory tool) | Planned |
| 9-11 | Phase 4: loans and returns over SIP2 | Planned |
| 10-12 | Pilot with 150 tags and adjustments | Planned |
| 11-14 | Tagging of 1,500 items | Planned |
| 12-14 | Documentation, staff training and final evaluation | Planned |

## Research design

Mixed approach (quantitative and qualitative) with a pre-experimental design and a pilot test. The plan is to measure loan and return times and process efficiency before and after the RFID station, using a semi-structured interview with the librarian, a user survey, structured observation and technical measurements (read distance, read success rate). Sample: 150 students, non-probabilistic convenience sampling.

## Repository layout (planned)

```
.
├── docs/          Architecture, design decisions, user and maintenance guides
├── hardware/      Bill of materials, wiring diagrams, enclosure files
├── firmware/      ESP32 firmware (ESP-IDF)
├── middleware/    SIP2 bridge service
├── tests/         Test cases and pilot results
└── ROADMAP.md
```

Folders will be added as each phase starts.

## Contributing

Ideas, questions and feedback are welcome through issues, especially from people who have worked with Koha, SIP2, ISO 15693 or ISO 28560. Once development starts, contribution guidelines will be added.

## Authors

- Anderson Josué Bonilla Velásquez
- Josué David Ávila Rodríguez

Final-year project for the degree of Military Engineer in Mechatronics, Universidad de Defensa de Honduras, 2026-2027.

## License

Released under the MIT License. See `LICENSE`.
