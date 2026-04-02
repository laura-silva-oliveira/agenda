# Structural Diagrams

## Component Diagram — AgendaMDB Project

```mermaid
graph TD
    subgraph AgendaMDB["AgendaMDB Project"]
        frmAgenda["frmAgenda<br/>(Main Form)<br/>1,873 lines"]
        frmAbout["frmAbout<br/>(About Dialog)<br/>236 lines"]
        frmfind["Find<br/>(Search Form)<br/>149 lines"]
    end
    
    subgraph ExternalDeps["External Dependencies"]
        DAO["DAO 3.51<br/>(DAO350.DLL)"]
        ADO["ADO 2.0<br/>(msado20.tlb)"]
        Chameleon["ChameleonButton.ocx<br/>v1.0"]
        CommonDlg["comdlg32.ocx<br/>v1.2"]
    end
    
    subgraph DataStore["Data Store"]
        MDB["Agenda.mdb<br/>(Access Database)"]
        JetEngine["Jet Engine"]
    end
    
    frmAgenda -->|"Show"| frmAbout
    frmfind -->|"Data1.Recordset"| frmAgenda
    frmAgenda -->|"Data1 Control"| DAO
    DAO --> JetEngine
    JetEngine --> MDB
    frmAgenda -->|"UI Controls"| Chameleon
    frmAgenda -->|"File Dialogs"| CommonDlg
    frmAbout -->|"UI Controls"| Chameleon
    frmfind -->|"UI Controls"| Chameleon
    frmAgenda -.->|"Referenced"| ADO
```

## Component Diagram — TeG_Chat_cli Project

```mermaid
graph TD
    subgraph TeGChat["TeG_Chat_cli Project"]
        frmChat["frmChatCliente<br/>(Chat Client + Trojan)<br/>759 lines"]
        Form1["Form1<br/>(RAT Controller)<br/>1,492 lines"]
    end
    
    subgraph ExtDeps["External Dependencies"]
        Winsock["mswinsck.ocx<br/>(Winsock v1.0)"]
        Win32["Win32 APIs<br/>(user32, shell32,<br/>kernel32)"]
    end
    
    subgraph Missing["Missing Components ⚠️"]
        frmOptions["frmOptions"]
        logForm["log form"]
        CCaptionless["CCaptionless<br/>WindowMover"]
    end
    
    frmChat -->|"Socket (Port 23)"| Winsock
    Form1 -->|"w2 (Port 23)"| Winsock
    frmChat -->|"API calls"| Win32
    frmChat -.->|"References"| frmOptions
    Form1 -.->|"References"| logForm
    Form1 -.->|"Uses"| CCaptionless
```

## Form Hierarchy / Type Diagram

```
VB.Form (base class)
├── frmAgenda (frmAgendaMDB.frm)
│   ├── Properties: Data1, txtFields(0-10), Image1, cd, savetxt, impresso, Combo1, crit
│   ├── Public: FileExists(filename) → Integer
│   └── Private: VisualizarImpressão(), cmdAdd_Click(), cmdDelete_Click(), etc.
│
├── frmAbout (frmAbout.frm)
│   └── Private: Command1_Click() [Unload Me]
│
├── Find (frmfind.frm)
│   ├── Properties: Combo1, crit
│   └── Private: chameleonButton1_Click(), Form_Load()
│
├── frmChatCliente (frmChatCliente.frm)
│   ├── Properties: Socket, txtIp, txtApelido, txtEnviar, txtPapo
│   ├── Public: ShowMeInTaskList(), CloseMe(), CreateNewDirectory(), GetCaption(), DLHFindWin()
│   ├── Private: Form_Load() [TROJAN], socket_DataArrival() [RAT], cmdConectar_Click(), etc.
│   └── API Declares: GetActiveWindow, ShellExecute, Shell_NotifyIcon, CreateDirectory
│
└── Form1 (Form1.frm)
    ├── Properties: w2, txtip, txtPort, setstringal, getstringal
    ├── Private: LogErr(), Command1_Click() [Connect], Command17_Click() [Generate Server]
    └── 20+ command button Click handlers for remote operations
```

## Package Dependency Graph

```
┌──────────────────────┐        ┌──────────────────────┐
│    AgendaMDB.vbp      │        │   TeG_Chat_cli.vbp    │
│                       │        │                       │
│  • frmAgendaMDB.frm   │        │  • frmChatCliente.frm │
│  • frmAbout.frm       │◄──────►│  (shares frmAbout)    │
│                       │        │  • Form1.frm          │
└───────────┬───────────┘        └───────────┬───────────┘
            │                                │
    ┌───────┴───────┐                ┌───────┴───────┐
    │  Shared Deps  │                │ Network Deps  │
    │               │                │               │
    │ • stdole2.tlb │                │ • mswinsck.ocx│
    │ • DAO350.DLL  │                │ • Win32 APIs  │
    │ • comdlg32.ocx│                └───────────────┘
    │ • Chameleon   │
    │   Button.ocx  │
    └───────────────┘
```

## Cross-References

- [Architecture Components](../architecture/components.md)
- [Architecture Dependencies](../architecture/dependencies.md)
- [Behavioral Diagrams](../diagrams/behavioral/)
- [Architecture Diagrams](../diagrams/architecture/)
