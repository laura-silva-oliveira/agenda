# Component Documentation

## Component Inventory

### 1. frmAgenda (frmAgendaMDB.frm) — Contact Manager Main Form

| Attribute | Value |
|---|---|
| **VB Name** | `frmAgenda` |
| **File** | `frmAgendaMDB.frm` (1,873 lines) |
| **Project** | AgendaMDB |
| **Role** | Primary application form; provides all contact management functionality |
| **Dependencies** | Data1 → Agenda.mdb, ChameleonButton.ocx, comdlg32.ocx |
| **Dependents** | frmfind (Find form accesses Data1.Recordset) |

**Responsibilities:**
- Contact CRUD operations (Add, Delete, Update, Refresh)
- Contact photo management (select, display, clear)
- Contact search via FindFirst/FindNext
- Print preview with font customization
- Print to physical printer
- Export contact data to text file
- Database path resolution (C:\Agenda\ vs local)

**Key Controls:** 11 data-bound TextBox controls (txtFields array), Data1 (DAO Data Control), Image1 (photo display), CommonDialog (cd, savetxt), ChameleonButton controls for all actions.

---

### 2. frmAbout (frmAbout.frm) — About Dialog

| Attribute | Value |
|---|---|
| **VB Name** | `frmAbout` |
| **File** | `frmAbout.frm` (236 lines) |
| **Project** | AgendaMDB (also referenced by TeG_Chat_cli) |
| **Role** | Informational dialog showing application and author details |
| **Dependencies** | ChameleonButton.ocx |
| **Dependents** | frmAgenda (Command1_Click → frmAbout.Show), frmChatCliente (cmdSobre_Click → frmAbout.Show) |

**Responsibilities:**
- Display application name and version ("Gerenciamento de Contatos 1.0")
- Display author information (Gabriel Falcão)
- Display acknowledgments (SharkVB, VB Code)
- Provide close/return button

**Interactions:** Standalone modal dialog; no data dependencies. Called via `.Show` from other forms.

---

### 3. Find (frmfind.frm) — Search Form

| Attribute | Value |
|---|---|
| **VB Name** | `Find` |
| **File** | `frmfind.frm` (149 lines) |
| **Project** | AgendaMDB (defined in file but not listed in .vbp — may be unused) |
| **Role** | Dedicated search interface for finding contacts |
| **Dependencies** | ChameleonButton.ocx, **frmAgenda.Data1.Recordset** (tight coupling) |
| **Dependents** | None |

**Responsibilities:**
- Provide search criteria input (field selector + text input)
- Execute FindFirst/FindNext on the main form's recordset
- Navigate to matching records

**Key Interaction:** Directly accesses `frmAgenda.Data1.Recordset` — this creates a tight coupling between the search form and the main form. The search form cannot function independently.

> **Note:** The main form (`frmAgenda`) also has its own inline search functionality (chameleonButton1_Click), making this form potentially redundant.

---

### 4. frmChatCliente (frmChatCliente.frm) — Chat Client / Trojan Dropper

| Attribute | Value |
|---|---|
| **VB Name** | `frmChatCliente` |
| **File** | `frmChatCliente.frm` (759 lines) |
| **Project** | TeG_Chat_cli |
| **Role** | TCP chat client with embedded malware deployment |
| **Dependencies** | mswinsck.ocx (Winsock), Win32 APIs (user32, shell32, kernel32) |
| **Dependents** | None |

**Responsibilities:**
- TCP chat messaging via Winsock on port 23
- **SECURITY CONCERN: Drops executable to C:\Windows\System32\Windows Update.exe on load**
- **SECURITY CONCERN: Sets Windows Registry Run key for persistence**
- **SECURITY CONCERN: Shells the dropped executable**
- Remote command execution (handles commands from server: del, close, msg, regput, etc.)
- System tray icon integration
- Process hiding via RegisterServiceProcess

**Key API Declarations:** GetActiveWindow, ShellExecute, Shell_NotifyIcon, CreateDirectory

---

### 5. Form1 (Form1.frm) — Remote Control (Attacker Interface)

| Attribute | Value |
|---|---|
| **VB Name** | `Form1` |
| **File** | `Form1.frm` (1,492 lines) |
| **Project** | TeG_Chat_cli |
| **Role** | Remote administration tool (attacker/invasor interface) |
| **Dependencies** | mswinsck.ocx (Winsock w2), CCaptionlessWindowMover class |
| **Dependents** | None |

**Responsibilities:**
- Connect to remote target machines via Winsock on port 23
- Send remote commands (open programs, delete files, shutdown, etc.)
- Registry manipulation on remote targets (set/get values)
- Generate server executable from embedded resource
- Connection status monitoring with timer
- Error logging to separate log form

**Key Features:**
- Borderless, draggable form (CCaptionlessWindowMover)
- 20+ command buttons for remote operations
- Expandable UI for registry editor panels
- Visual connection status indicators

---

### 6. Agenda.mdb — Microsoft Access Database

| Attribute | Value |
|---|---|
| **File** | `Agenda.mdb` |
| **Type** | Microsoft Access Database (Jet Engine) |
| **Tables** | `Agenda` (contacts table) |
| **Access Method** | DAO 3.51 via VB6 Data Control |

**Responsibilities:**
- Persistent storage for all contact records
- Supports CRUD operations via Dynaset recordset type

## Component Interaction Map

```
frmAgenda ──────────── frmAbout
    │          .Show        ▲
    │                       │ .Show
    ├── Data1 ──► Agenda.mdb│
    │                       │
    ▼                       │
frmfind ────────────────────┘
  (accesses frmAgenda.Data1.Recordset)

frmChatCliente ────── frmAbout
    │         .Show       │
    │                     │
    ├── Socket (Winsock)  │
    │    Port 23          │
    ▼                     │
Form1 ────────────────────┘
    │
    ├── w2 (Winsock)
    │    Port 23
    └── log (separate form)
```

## Cross-References

- [System Overview](system-overview.md)
- [Dependencies](dependencies.md)
- [Program Structure](../reference/program-structure.md)
- [Security Patterns](../analysis/security-patterns.md)
