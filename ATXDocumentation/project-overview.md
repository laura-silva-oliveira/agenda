# Project Overview — Agenda (Gerenciamento de Contatos)

## Project Summary

This repository contains two Visual Basic 6 (VB6) desktop applications sharing a common codebase:

1. **Gerenciamento de Contatos (AgendaMDB)** — A contact management application backed by a Microsoft Access database (`Agenda.mdb`).
2. **TeG Chat Client (TeG_Chat_cli)** — A TCP chat client application with embedded remote-control (trojan) functionality.

| Attribute | Value |
|---|---|
| **Language** | Visual Basic 6.0 |
| **Project Files** | `AgendaMDB.vbp`, `TeG_Chat_cli.vbp` |
| **Total Source Lines** | ~4,594 |
| **Forms** | 5 (frmAgendaMDB, frmAbout, frmfind, frmChatCliente, Form1) |
| **Data Store** | Microsoft Access MDB (`Agenda.mdb`) |
| **Primary Author** | Gabriel Falcão |
| **Version** | 1.0 |

## Project 1: AgendaMDB — Contact Manager

| Property | Value |
|---|---|
| **Project File** | `AgendaMDB.vbp` |
| **Title** | Gerenciamento de Contatos |
| **Executable** | `Gerenciamento de Contatos.exe` |
| **Startup Form** | `frmAgenda` (defined in `frmAgendaMDB.frm`) |
| **VB Project Name** | `Agenda` |
| **Threading** | Single-threaded (MaxNumberOfThreads=1) |

### Forms in AgendaMDB

| Form File | VB Name | Purpose | Lines |
|---|---|---|---|
| `frmAgendaMDB.frm` | `frmAgenda` | Main contact management form with CRUD, search, photo, print | 1,873 |
| `frmAbout.frm` | `frmAbout` | About dialog showing author/credits | 236 |
| `frmfind.frm` | `Find` | Standalone search/find form (not currently loaded by main project) | 149 |

### External Dependencies (AgendaMDB)

| Dependency | Version | Type |
|---|---|---|
| Microsoft DAO 3.51 Object Library | 4.0 (#4.0 in GUID ref) | COM Reference (DAO350.DLL) |
| Microsoft ActiveX Data Objects 2.0 Library | 2.0 | COM Reference (msado20.tlb) |
| OLE Automation (stdole2.tlb) | 2.0 | COM Reference |
| ChameleonButton.ocx | 1.0 | ActiveX OCX Control |
| comdlg32.ocx (CommonDialog) | 1.2 | ActiveX OCX Control |

## Project 2: TeG_Chat_cli — Chat Client

| Property | Value |
|---|---|
| **Project File** | `TeG_Chat_cli.vbp` |
| **Title** | TeG_Chat_cli |
| **Executable** | `TeG - Cliente.exe` |
| **Startup** | `Sub Main` |
| **VB Project Name** | `TeG_Chat_cli` |
| **Company** | "7ér@bY7é Hacker Underground Things Corp." |
| **Threading** | Single-threaded (MaxNumberOfThreads=1) |
| **Compilation** | Native code, optimized for speed |

### Forms in TeG_Chat_cli

| Form File | VB Name | Purpose | Lines |
|---|---|---|---|
| `frmChatCliente.frm` | `frmChatCliente` | Chat client UI with embedded trojan server deployment | 759 |
| `Form1.frm` | `Form1` | Remote control (invasor/attacker) interface | 1,492 |

### External Dependencies (TeG_Chat_cli)

| Dependency | Version | Type |
|---|---|---|
| OLE Automation (stdole2.tlb) | 2.0 | COM Reference |
| Microsoft DAO 3.51 Object Library | 4.0 | COM Reference (DAO350.DLL) |
| mswinsck.ocx (Microsoft Winsock) | 1.0 | ActiveX OCX Control |
| COMDLG32.OCX (CommonDialog) | 1.2 | ActiveX OCX Control |

## Data Store

- **File**: `Agenda.mdb` (Microsoft Access database)
- **Table**: `Agenda`
- **Connection**: VB6 Data Control bound via DAO/Jet engine
- **Path Resolution**: Checks `C:\Agenda\Agenda.mdb` first, falls back to local `Agenda.mdb`

## Data Model (Contact Fields)

| Field Name | Portuguese Label | Type | Max Length | Data-Bound Index |
|---|---|---|---|---|
| Nome | Nome | Text | 50 | txtFields(0) |
| Sobrenome | Sobrenome | Text | 50 | txtFields(1) |
| Endereço | Endereço | Text | 50 | txtFields(2) |
| Bairro | Bairro | Text | 50 | txtFields(3) |
| CEP | CEP | Text | 50 | txtFields(4) |
| Cidade | Cidade | Text | 50 | txtFields(5) |
| UF | UF | Text | 50 | txtFields(6) |
| Telefone | Telefone | Text | 50 | txtFields(7) |
| E-Mail | E-Mail | Text | 50 | txtFields(8) |
| Foto | Foto | Text | — | txtFields(9) (Locked, stores file path) |
| Código | Código | Text/Auto | 50 | txtFields(10) (Hidden, auto-incremented) |

## Other Files in Repository

| File | Purpose |
|---|---|
| `Agenda.mdb` | Microsoft Access database |
| `AgendaMDB.PDM` | Physical Data Model file |
| `Botão_Colorido.ocx` | Custom OCX control (present but not referenced in project files) |
| `BrasilToolOCX.ocx` | Custom OCX control (present but not referenced in project files) |
| `ChameleonButton.ocx` / `.oca` | Custom button OCX control (used by AgendaMDB) |
| `File.bin` | Binary resource file |
| `Icone.ico` | Application icon |
| `MSSCCPRJ.SCC` | Source code control project file |
| `config` | Configuration file |
| `*.frx` | VB6 binary form resource files |
| `*.log` | VB6 IDE log files |
| `printer.psd` | Photoshop image file (UI asset) |
| `temp.log` | Temporary log file |
| `Gabriel Falcão.jpg` | Author photo |
| `Gerenciamento de Contatos.exe` / `agenda.exe` | Pre-compiled executables |

## Cross-References

- [Architecture Overview](architecture/system-overview.md)
- [Component Details](architecture/components.md)
- [Dependencies](architecture/dependencies.md)
- [Data Models](reference/data-models.md)
- [Program Structure](reference/program-structure.md)
- [Technical Debt Report](technical-debt-report.md)
