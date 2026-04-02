# Dependency Analysis

## Internal Dependency Map

```
┌─────────────────────────────────────────────────────────────────┐
│                    AgendaMDB Project                             │
│                                                                  │
│  frmAgenda ─────────► frmAbout          (Command1_Click)        │
│      │                                                           │
│      │  Data1.Recordset                                          │
│      │       ▲                                                   │
│      │       │                                                   │
│  frmfind ────┘   (chameleonButton1_Click accesses               │
│                    frmAgenda.Data1.Recordset.FindFirst)          │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    TeG_Chat_cli Project                          │
│                                                                  │
│  frmChatCliente ───► frmAbout          (cmdSobre_Click)         │
│       │          ───► frmOptions       (mnuOptions_Click)       │
│       │                  ⚠️ MISSING                              │
│       │                                                          │
│  Form1 ──────────► log form           (LogErr, Form_Load)       │
│                       ⚠️ MISSING                                 │
│       ──────────► CCaptionlessWindowMover class                  │
│                       ⚠️ MISSING                                 │
└─────────────────────────────────────────────────────────────────┘
```

## External Dependency Map

### AgendaMDB Project

```
frmAgendaMDB.frm
├── COM References
│   ├── stdole2.tlb (OLE Automation 2.0)
│   ├── DAO350.DLL (Microsoft DAO 3.51)  ──► Jet Engine ──► Agenda.mdb
│   └── msado20.tlb (Microsoft ADO 2.0)  [Referenced but not used in code]
│
├── ActiveX OCX Controls
│   ├── ChameleonButton.ocx v1.0  (14 button instances)
│   └── comdlg32.ocx v1.2         (2 dialog instances: cd, savetxt)
│
└── Runtime
    ├── msvbvm60.dll (VB6 Runtime)
    └── Windows COM infrastructure
```

### TeG_Chat_cli Project

```
frmChatCliente.frm + Form1.frm
├── COM References
│   ├── stdole2.tlb (OLE Automation 2.0)
│   └── DAO350.DLL (Microsoft DAO 3.51)  [Referenced but not used in chat code]
│
├── ActiveX OCX Controls
│   ├── mswinsck.ocx v1.0   (Winsock: Socket in frmChatCliente, w2 in Form1)
│   └── COMDLG32.OCX v1.2   [Referenced in .vbp but not used in code]
│
├── Win32 API (frmChatCliente)
│   ├── user32.dll: GetActiveWindow, GetWindowText, GetWindowTextLength, GetNextWindow
│   ├── shell32.dll: ShellExecute, Shell_NotifyIcon
│   ├── kernel32.dll: CreateDirectory, RegisterServiceProcess, GetTickCount
│   └── winmm.dll: mciSendString (CD-ROM control)
│
└── Runtime
    ├── msvbvm60.dll (VB6 Runtime)
    └── Windows COM infrastructure
```

## Dependency Health Assessment

| Dependency | Health | Status | Risk |
|---|---|---|---|
| VB6 Runtime (msvbvm60.dll) | 🔴 Critical | EOL since 2008 | No security updates |
| DAO 3.51 (DAO350.DLL) | 🔴 Critical | Obsolete | Superseded by ADO.NET |
| ADO 2.0 (msado20.tlb) | 🟡 Warning | Outdated | Current is ADO.NET |
| Jet Engine | 🔴 Critical | Known vulnerabilities | No patches |
| ChameleonButton.ocx | 🟡 Warning | Unavailable | Third-party; no source |
| comdlg32.ocx | 🟡 Warning | Legacy | Not in modern Windows |
| mswinsck.ocx | 🟡 Warning | Legacy | Not in modern Windows |
| stdole2.tlb | 🟢 OK | Ships with Windows | Part of COM infrastructure |
| Win32 APIs | 🟡 Warning | Stable but platform-locked | RegisterServiceProcess is Win9x-only |

## Transitive Dependencies

```
Application
└── DAO 3.51
    └── Jet Engine (msjet35.dll / msjet40.dll)
        └── Windows File System (for .mdb file access)
            └── Agenda.mdb

Application
└── Winsock Control (mswinsck.ocx)
    └── Windows Sockets API (ws2_32.dll)
        └── TCP/IP Stack
```

## Cross-References

- [Architecture Dependencies](../architecture/dependencies.md)
- [Code Metrics](code-metrics.md)
- [Outdated Components](../technical-debt/outdated-components.md)
- [Security Patterns](security-patterns.md)
