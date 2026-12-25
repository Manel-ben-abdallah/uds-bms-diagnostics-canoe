# UDS diagnostics for an EV battery management system

![UDS ISO 14229](https://img.shields.io/badge/-UDS_ISO_14229-3b5bdb?style=flat) ![CAN](https://img.shields.io/badge/-CAN-3b5bdb?style=flat) ![CAPL](https://img.shields.io/badge/-CAPL-3b5bdb?style=flat) ![CANoe](https://img.shields.io/badge/-CANoe-3b5bdb?style=flat) ![CANdelaStudio](https://img.shields.io/badge/-CANdelaStudio-3b5bdb?style=flat) ![CANdb++](https://img.shields.io/badge/-CANdb++-3b5bdb?style=flat)

🇬🇧 English · [🇫🇷 Version française](#-version-française)

**Context** — ENISo engineering project — team of 2

Two simulated ECUs (tester and BMS) talking UDS over CAN in CANoe, with a supervision dashboard.

> The source code of this team project is not in this repository yet.

### Problem
Read and write battery data and raise threshold faults through standard automotive diagnostics (ISO 14229).

### Architecture
![architecture](docs/architecture.svg?v=da641c69)

`Tester ECU (client)` → `CAN bus (PowerTrain.dbc)` → `BMS ECU (server)` → `DIDs & DTCs (CDD)` → `Panel dashboard + alerts`

### My contribution
- UDS services 0x22 (ReadDataByIdentifier) and 0x2E (WriteDataByIdentifier) in CAPL
- CDD database in CANdelaStudio: 7 DIDs and 7 threshold DTCs (e.g. > 45 °C, > 300 A)
- CANoe Panel Designer dashboard with alerts and test scenarios

### Tech stack
`UDS ISO 14229` · `CAN` · `CAPL` · `CANoe` · `CANdelaStudio` · `CANdb++`

---

## 🇫🇷 Version française

### Diagnostic UDS du BMS d'un véhicule électrique

**Contexte** — Projet ENISo — équipe de 2

Deux ECU simulés (testeur et BMS) qui dialoguent en UDS sur CAN dans CANoe, avec un tableau de bord de supervision.

> Le code source de ce projet d'équipe n'est pas encore dans ce dépôt.

### Problème
Lire et écrire les données batterie et lever des défauts à seuils via le diagnostic automobile standard (ISO 14229).

### Architecture
![architecture](docs/architecture.svg?v=da641c69)

`Tester ECU (client)` → `CAN bus (PowerTrain.dbc)` → `BMS ECU (server)` → `DIDs & DTCs (CDD)` → `Panel dashboard + alerts`

### Ma contribution
- Services UDS 0x22 (ReadDataByIdentifier) et 0x2E (WriteDataByIdentifier) en CAPL
- Base CDD sous CANdelaStudio : 7 DIDs et 7 DTCs à seuils (ex. > 45 °C, > 300 A)
- Tableau de bord CANoe Panel Designer avec alertes et scénarios de test

### Technologies
`UDS ISO 14229` · `CAN` · `CAPL` · `CANoe` · `CANdelaStudio` · `CANdb++`

---

**Manel BEN ABDALLAH** · [LinkedIn](https://www.linkedin.com/in/manel-ben-abdallah) · manelbenabdallah.pro@gmail.com
