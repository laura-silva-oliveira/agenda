# Architecture Diagrams

## System Context Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        SYSTEM BOUNDARY                           │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │              Contact Manager Application                 │    │
│  │              (AgendaMDB - "Gerenciamento de Contatos")   │    │
│  │                                                          │    │
│  │  ┌────────────┐  ┌──────────┐  ┌────────────┐          │    │
│  │  │ frmAgenda  │  │ frmAbout │  │   Find     │          │    │
│  │  │ (Main UI)  │──│ (About)  │  │ (Search)   │          │    │
│  │  └─────┬──────┘  └──────────┘  └─────┬──────┘          │    │
│  │        │                              │                  │    │
│  │        └──────────┬───────────────────┘                  │    │
│  │                   │                                      │    │
│  │            ┌──────▼──────┐                               │    │
│  │            │  Agenda.mdb │                               │    │
│  │            │ (Access DB) │                               │    │
│  │            └─────────────┘                               │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │              Chat / Remote Control Application           │    │
│  │              (TeG_Chat_cli)                              │    │
│  │                                                          │    │
│  │  ┌──────────────┐         ┌──────────────┐             │    │
│  │  │frmChatCliente│◄──TCP──►│   Form1      │             │    │
│  │  │(Agent/Server)│  Port 23│ (Controller)  │             │    │
│  │  └──────────────┘         └──────────────┘             │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
          │                              │
          ▼                              ▼
   ┌─────────────┐              ┌────────────────┐
   │    User     │              │  Network/       │
   │ (Operator)  │              │  Remote Host    │
   └─────────────┘              └────────────────┘
```

## Integration Patterns — Winsock Communication

```
    ┌──────────────────┐                   ┌──────────────────┐
    │    Form1          │                   │ frmChatCliente    │
    │   (Controller)    │                   │   (Agent)         │
    │                   │                   │                   │
    │  ┌─────────────┐ │   TCP Port 23     │ ┌─────────────┐  │
    │  │ Winsock w2  │─┼───────────────────┼─│ Socket      │  │
    │  │             │ │  Command: "calc"   │ │             │  │
    │  │  SendData   │─┼──────────────────►│ │  GetData    │  │
    │  │             │ │                   │ │             │  │
    │  │             │ │  Response: path   │ │  SendData   │  │
    │  │  GetData    │◄┼───────────────────┼─│             │  │
    │  └─────────────┘ │                   │ └─────────────┘  │
    │                   │                   │                   │
    │ Remote Commands:  │                   │ Command Handler:  │
    │ • note            │                   │ Select Case str   │
    │ • calc            │                   │ • Shell "calc"    │
    │ • del + filename  │                   │ • Kill file       │
    │ • msg + message   │                   │ • MsgBox mesag    │
    │ • close           │                   │ • ExitWindows     │
    │ • regput + data   │                   │ • SetStringValue  │
    │ • regload + data  │                   │ • GetStringValue  │
    │ • closeme         │                   │ • Unload form     │
    └──────────────────┘                   └──────────────────┘
```

## Data Flow Diagram — Contact Manager

```
                    ┌───────────────────────┐
                    │       User            │
                    └───────┬───────────────┘
                            │
                    ┌───────▼───────────────┐
                    │    frmAgenda (UI)      │
                    │                        │
                    │  txtFields(0-10)       │
                    │  Image1 (photo)        │
                    │  impresso (preview)    │
                    │  crit + Combo1 (search)│
                    └───┬──────────┬────────┘
                        │          │
              ┌─────────▼──┐  ┌───▼──────────────┐
              │ Data1      │  │ CommonDialog      │
              │ (VB.Data)  │  │ (cd / savetxt)    │
              │            │  │                    │
              │ DAO 3.51   │  │ • Open photo file  │
              └─────┬──────┘  │ • Save text file   │
                    │         └────────────────────┘
              ┌─────▼──────┐
              │ Jet Engine │
              │            │
              └─────┬──────┘
                    │
              ┌─────▼──────┐
              │ Agenda.mdb │
              │            │
              │ ┌────────┐ │
              │ │ Agenda │ │
              │ │ (table)│ │
              │ └────────┘ │
              └────────────┘

Data Flow:
  User Input → txtFields → Data1 (DAO) → Jet Engine → Agenda.mdb
  Agenda.mdb → Jet Engine → Data1 → txtFields → User Display
  User → CommonDialog → File System (photo / text export)
  txtFields → VisualizarImpressão → impresso → Printer
```

## Security Boundary Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    TRUSTED ZONE                              │
│                    (Contact Manager Only)                     │
│                                                              │
│  ┌──────────────┐   ┌──────────┐   ┌──────────────┐       │
│  │   frmAgenda  │   │ frmAbout │   │    Find      │       │
│  │              │   │          │   │              │       │
│  └──────┬───────┘   └──────────┘   └──────────────┘       │
│         │                                                    │
│    ┌────▼────┐                                              │
│    │Agenda.mdb│  (Local file access only)                   │
│    └─────────┘                                              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    ⚠️ UNTRUSTED ZONE                         │
│                    (Chat / Remote Control)                    │
│                                                              │
│  ┌──────────────────┐         ┌──────────────────┐         │
│  │  frmChatCliente   │◄─TCP──►│     Form1         │         │
│  │                   │Port 23 │                   │         │
│  │  • File writes    │ No Auth│  • File writes     │         │
│  │  • Registry mods  │ No TLS│  • Remote commands  │         │
│  │  • Shell exec     │        │  • Server generator│         │
│  │  • System shutdown│        │                   │         │
│  └──────────────────┘         └──────────────────┘         │
│                                                              │
│  NETWORK EXPOSURE: TCP Port 23 (plaintext, unauthenticated) │
└─────────────────────────────────────────────────────────────┘
```

## Cross-References

- [System Overview](../architecture/system-overview.md)
- [Structural Diagrams](../diagrams/structural/component-diagrams.md)
- [Behavioral Diagrams](../diagrams/behavioral/sequence-diagrams.md)
- [Security Patterns](../analysis/security-patterns.md)
