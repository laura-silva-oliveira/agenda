# Dependencies Documentation

## External Dependencies

### COM/Type Library References

| Dependency | GUID | Version | File | Used By |
|---|---|---|---|---|
| OLE Automation | `{00020430-...}` | 2.0 | stdole2.tlb | Both projects |
| Microsoft DAO 3.51 Object Library | `{00025E01-...}` | 4.0 | DAO350.DLL | Both projects |
| Microsoft ActiveX Data Objects 2.0 | `{00000200-...}` | 2.0 | msado20.tlb | AgendaMDB only |

### ActiveX OCX Controls

| Control | ProgID / GUID | Version | File | Used By | Purpose |
|---|---|---|---|---|---|
| ChameleonButton | `{EDE6871F-B292-4B86-B602-523B7F4DC820}` | 1.0 | ChameleonButton.ocx | AgendaMDB (frmAgenda, frmAbout, frmfind) | Styled push buttons |
| Microsoft Common Dialog | `{F9043C88-F6F2-101A-A3C9-08002B2F49FB}` | 1.2 | comdlg32.ocx | Both projects | File open/save dialogs |
| Microsoft Winsock Control | `{248DD890-BB45-11CF-9ABC-0080C7E7B78D}` | 1.0 | mswinsck.ocx | TeG_Chat_cli (frmChatCliente, Form1) | TCP socket communication |

### Unreferenced OCX Files in Repository

| File | Status |
|---|---|
| `Botão_Colorido.ocx` | Present in repository but NOT referenced by either .vbp file |
| `BrasilToolOCX.ocx` | Present in repository but NOT referenced by either .vbp file |

### Win32 API Dependencies (frmChatCliente.frm)

| API Function | DLL | Purpose |
|---|---|---|
| `GetActiveWindow` | user32.dll | Get active window handle |
| `ShellExecute` (ShellExecuteA) | shell32.dll | Execute files and URLs |
| `Shell_NotifyIcon` (Shell_NotifyIconA) | shell32.dll | System tray icon management |
| `CreateDirectory` (CreateDirectoryA) | kernel32.dll | Create directories |
| `RegisterServiceProcess` | kernel32.dll | Hide/show process in task list (Win9x) |
| `GetWindowText` | user32.dll | Get window caption (declared via usage) |
| `GetWindowTextLength` | user32.dll | Get window caption length |
| `GetNextWindow` | user32.dll | Enumerate windows |
| `GetTickCount` | kernel32.dll | System uptime |
| `mciSendString` | winmm.dll | Multimedia control (CD-ROM) |

### Win32 API Dependencies (Form1.frm)

| API Function | DLL | Purpose |
|---|---|---|
| CCaptionlessWindowMover class | (internal) | Drag form without title bar |

### Runtime Dependencies

| Component | Version | Purpose |
|---|---|---|
| VB6 Runtime (msvbvm60.dll) | 6.0 | Core VB6 runtime |
| Microsoft Jet Engine | 3.5/4.0 | Access database engine |
| Windows COM/OLE infrastructure | — | ActiveX control hosting |

## Internal Dependencies

### Form-to-Form Dependencies

```
frmAgenda ──► frmAbout          (Command1_Click: frmAbout.Show)
frmfind   ──► frmAgenda         (chameleonButton1_Click: frmAgenda.Data1.Recordset)
frmChatCliente ──► frmAbout     (cmdSobre_Click: frmAbout.Show)
frmChatCliente ──► frmOptions   (mnuOptions_Click: frmOptions.Show — form NOT in repository)
Form1     ──► log               (LogErr, Form_Load: log.Show — form NOT in repository)
```

### Data Binding Dependencies

```
Data1 (VB.Data control)
  │
  ├── DatabaseName: "Agenda.mdb" or "C:\Agenda\Agenda.mdb"
  ├── RecordSource: "Agenda" (table name)
  ├── Connect: "Access"
  │
  └── Bound Controls:
      ├── txtFields(0-10)  ←→  [Nome, Sobrenome, Endereço, ...]
      └── Label4           ←→  Código
```

### Missing Dependencies (referenced but not in repository)

| Component | Referenced In | Reference |
|---|---|---|
| `frmOptions` | frmChatCliente.frm | `frmOptions.Show` / `Unload frmOptions` |
| `log` (form) | Form1.frm | `log.Show`, `log.log.Text`, `Unload log` |
| `CCaptionlessWindowMover` (class) | Form1.frm | `New CCaptionlessWindowMover` |
| `GetIPAddress` (function) | frmChatCliente.frm | `Text1.Text = GetIPAddress` |
| `SetStringValue` (function) | frmChatCliente.frm | Registry write operations |
| `GetStringValue` (function) | frmChatCliente.frm | Registry read operations |

> These missing components suggest the TeG_Chat_cli project is incomplete in this repository, or the components exist in a separate module/class file not included.

## Dependency Graph

```
AgendaMDB.vbp
├── frmAgendaMDB.frm (frmAgenda)
│   ├── DAO350.DLL (DAO 3.51)
│   ├── msado20.tlb (ADO 2.0) [referenced but not actively used]
│   ├── ChameleonButton.ocx
│   ├── comdlg32.ocx
│   ├── Agenda.mdb
│   └── frmAbout.frm
├── frmAbout.frm
│   └── ChameleonButton.ocx
└── [frmfind.frm - present but not in .vbp]
    ├── ChameleonButton.ocx
    └── frmAgenda.Data1 (runtime dependency)

TeG_Chat_cli.vbp
├── frmChatCliente.frm
│   ├── mswinsck.ocx
│   ├── DAO350.DLL [referenced but not actively used in chat code]
│   ├── COMDLG32.OCX
│   ├── user32.dll, shell32.dll, kernel32.dll (Win32 API)
│   ├── frmAbout [shared]
│   └── frmOptions [MISSING]
└── [Form1.frm - not listed in .vbp, but present]
    ├── mswinsck.ocx
    ├── CCaptionlessWindowMover [MISSING class]
    └── log [MISSING form]
```

## Criticality Assessment

| Dependency | Criticality | Risk | Notes |
|---|---|---|---|
| VB6 Runtime | **Critical** | High | EOL since 2008; entire application depends on it |
| DAO 3.51 / Jet Engine | **Critical** | High | Core data access for contact manager |
| Agenda.mdb | **Critical** | Medium | Single database file, no backup/recovery mechanisms |
| ChameleonButton.ocx | **High** | Medium | Custom 3rd-party control; no source code available |
| comdlg32.ocx | **Medium** | Low | Standard Microsoft control; widely available |
| mswinsck.ocx | **High** | High | Required for all network functionality; legacy control |
| ADO 2.0 | **Low** | Low | Referenced but not actively used in code |
| Win32 APIs | **High** | Medium | Deep OS integration; platform-specific |

## Cross-References

- [System Overview](system-overview.md)
- [Components](components.md)
- [Dependency Analysis](../analysis/dependency-analysis.md)
- [Outdated Components](../technical-debt/outdated-components.md)
- [Technical Debt Report](../technical-debt-report.md)
