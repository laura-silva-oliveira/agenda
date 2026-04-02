# System Architecture Overview

## High-Level Architecture

The repository contains **two separate VB6 desktop applications** that share a few components (notably `frmAbout`). They have distinct purposes and architectural concerns:

```
┌─────────────────────────────────────────────────────────┐
│                    Repository: Agenda                     │
│                                                           │
│  ┌──────────────────────┐  ┌────────────────────────────┐│
│  │   AgendaMDB Project   │  │   TeG_Chat_cli Project     ││
│  │   (Contact Manager)   │  │   (Chat + Remote Control)  ││
│  │                       │  │                            ││
│  │  ┌─────────────────┐  │  │  ┌───────────────────────┐││
│  │  │   frmAgenda     │  │  │  │  frmChatCliente       │││
│  │  │   (Main Form)   │  │  │  │  (Chat Client +       │││
│  │  │   ┌──────────┐  │  │  │  │   Trojan Server)      │││
│  │  │   │ Data1    │──┼──┼──┼──┤                       │││
│  │  │   │ (DAO)    │  │  │  │  │  ┌─────────────────┐  │││
│  │  │   └──────────┘  │  │  │  │  │ Winsock (TCP)   │  │││
│  │  └─────────────────┘  │  │  │  └─────────────────┘  │││
│  │                       │  │  └───────────────────────┘││
│  │  ┌─────────────────┐  │  │                            ││
│  │  │   frmAbout      │◄─┼──┤  ┌───────────────────────┐││
│  │  │   (About Dlg)   │  │  │  │  Form1               │││
│  │  └─────────────────┘  │  │  │  (Attacker/Invasor    │││
│  │                       │  │  │   Remote Control UI)  │││
│  │  ┌─────────────────┐  │  │  │  ┌─────────────────┐  │││
│  │  │   Find          │  │  │  │  │ Winsock w2 (TCP)│  │││
│  │  │   (Search Form) │  │  │  │  └─────────────────┘  │││
│  │  └─────────────────┘  │  │  └───────────────────────┘││
│  └──────────────────────┘  └────────────────────────────┘│
│             │                                             │
│    ┌────────▼────────┐                                    │
│    │   Agenda.mdb     │                                    │
│    │   (Access DB)    │                                    │
│    └──────────────────┘                                    │
└─────────────────────────────────────────────────────────┘
```

## Technology Stack

| Layer | Technology | Version |
|---|---|---|
| **Language** | Visual Basic 6.0 | 6.0 (SP6) |
| **IDE** | VB6 IDE | EOL since 2008 |
| **Runtime** | VB6 Runtime (msvbvm60.dll) | 6.0 |
| **Data Access** | DAO (Data Access Objects) | 3.51 |
| **Data Access (alt)** | ADO (ActiveX Data Objects) | 2.0 (referenced but not actively used in code) |
| **Database** | Microsoft Access (Jet Engine) | Jet 3.5/4.0 |
| **Networking** | Microsoft Winsock Control (mswinsck.ocx) | 1.0 |
| **UI Controls** | ChameleonButton OCX | 1.0 |
| **Dialogs** | Microsoft Common Dialog (comdlg32.ocx) | 1.2 |
| **Platform** | Windows 32-bit | Windows 9x/XP era |

## Deployment Model

Both applications are compiled to standalone Windows executables:
- `Gerenciamento de Contatos.exe` — Contact manager
- `TeG - Cliente.exe` — Chat client

The applications require:
- VB6 runtime DLLs installed on the system
- OCX controls registered in the Windows registry
- `Agenda.mdb` file accessible (either at `C:\Agenda\` or in the application directory)
- For the chat functionality: network connectivity on TCP port 23

## Key Architectural Decisions

1. **Data-Bound Controls**: The contact manager uses VB6's Data Control for automatic UI-database binding, reducing boilerplate code but creating tight coupling
2. **Shared About Form**: `frmAbout` is shared between both projects (same physical file)
3. **No Separation of Concerns**: Business logic, UI logic, and data access are all co-located in form modules
4. **Socket-Based Communication**: The chat/remote-control uses raw TCP sockets via Winsock control with a custom text-based command protocol
5. **Single-Threaded**: Both applications use single-threaded apartment model

## Cross-References

- [Components](components.md)
- [Dependencies](dependencies.md)
- [Patterns](patterns.md)
- [Project Overview](../project-overview.md)
- [Technical Debt Report](../technical-debt-report.md)
