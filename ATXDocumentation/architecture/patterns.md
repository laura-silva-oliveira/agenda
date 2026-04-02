# Architectural Patterns

## Identified Patterns

### 1. RAD (Rapid Application Development) with Data-Bound Controls

**Where:** `frmAgendaMDB.frm` (frmAgenda)

The contact manager follows the classic VB6 RAD pattern:
- **VB.Data control** (`Data1`) acts as both data source and navigation mechanism
- **TextBox controls** are declaratively bound to database fields via `DataSource` and `DataField` properties
- **Automatic synchronization**: Moving the data control's record pointer automatically updates all bound UI fields
- **Minimal code**: CRUD operations require very little custom code due to automatic binding

**Benefits:** Extremely rapid development; minimal boilerplate code for basic data operations.
**Drawbacks:** Tight coupling between UI and data layer; no business logic layer; difficult to unit test.

### 2. Event-Driven Programming

**Where:** All forms

All application logic is triggered by UI events:
- `cmdAdd_Click()`, `cmdDelete_Click()`, `cmdUpdate_Click()` — button click events
- `Data1_Reposition()`, `Data1_Validate()` — data control events
- `Form_Load()`, `Form_Activate()` — form lifecycle events
- `socket_DataArrival()` — network data arrival event
- `txtFields_KeyPress()`, `txtFields_KeyUp()` — keyboard events

There is no separation between UI event handling and business logic — all logic is embedded directly in event handlers.

### 3. Client-Server Communication (Command Pattern via Winsock)

**Where:** `frmChatCliente.frm`, `Form1.frm`

The chat/remote-control functionality implements a text-based command protocol over TCP:

```
Controller (Form1)  ────[TCP Port 23]───►  Agent (frmChatCliente)
     │                                           │
     │  SendData "calc"                          │
     ├──────────────────────────────────────────►│
     │                                     Shell "calc.exe"
     │                                           │
     │  SendData "msg"                           │
     │  SendData "Hello"                         │
     ├──────────────────────────────────────────►│
     │                                     MsgBox "Hello"
```

This loosely resembles the **Command Pattern**, where:
- The controller sends command strings (e.g., `"calc"`, `"del"`, `"close"`)
- The agent receives and dispatches to the appropriate action via `Select Case`
- Some commands include additional data parameters sent in subsequent `SendData` calls

### 4. Form-as-Module Pattern

**Where:** All forms

VB6's default pattern where forms serve as both UI definition and code module:
- No separate class modules for business logic
- No Model-View-Controller separation
- All state is stored in form-level variables
- Forms reference each other directly (e.g., `frmAgenda.Data1.Recordset`)

### 5. Control Array Pattern

**Where:** `frmAgendaMDB.frm`

The `txtFields` control array uses indices 0-10 to manage all contact fields:
- `txtFields(0)` = Nome, `txtFields(1)` = Sobrenome, etc.
- Enables shared event handlers: `txtFields_KeyPress(Index As Integer, ...)`
- Allows iterative validation in `cmdAdd_Click()` using field indices

This was a common VB6 pattern for managing groups of similar controls.

### 6. Error Suppression Pattern (Anti-Pattern)

**Where:** Almost every procedure

Pervasive use of `On Error Resume Next` to suppress all runtime errors:

```vb
Private Sub cmdRefresh_Click()
    On Error Resume Next        ' Suppress ALL errors
    Data1.Refresh
    Image1.Picture = LoadPicture(txtFields(9).Text)
    VisualizarImpressão
End Sub
```

This is an **anti-pattern** that:
- Silently ignores errors, making debugging extremely difficult
- Can lead to data corruption or inconsistent state
- Masks underlying issues that should be handled explicitly

### 7. System Tray Integration Pattern

**Where:** `frmChatCliente.frm`

Uses `Shell_NotifyIcon` Win32 API for system tray icon when minimized:
- `Form_Resize` adds tray icon and hides form when minimized
- `Form_MouseMove` handles tray icon click events to restore the form
- Uses Windows message constants (WM_LBUTTONDBLCLK, WM_RBUTTONUP, etc.)

This was the standard VB6 approach for system tray applications before .NET's `NotifyIcon` component.

## Anti-Patterns Identified

| Anti-Pattern | Location | Description |
|---|---|---|
| **God Form** | frmAgenda, frmChatCliente | Single forms handling all responsibilities (UI, business logic, data access, error handling) |
| **Error Suppression** | All forms | `On Error Resume Next` used universally to suppress errors |
| **Tight Coupling** | frmfind → frmAgenda | Search form directly accesses main form's Data control |
| **Hardcoded Paths** | frmAgenda, frmChatCliente | `C:\Agenda\Agenda.mdb`, `C:\Windows\System32\Windows Update.exe` |
| **Magic Numbers** | frmChatCliente | Socket state checks (`If Socket.State <> 7`, `If Socket.State = 9`) |
| **Deeply Nested Conditionals** | cmdAdd_Click | 11 levels of nested If/Else for field validation |
| **Missing Components** | TeG_Chat_cli | References to frmOptions, log form, CCaptionlessWindowMover not in repository |

## Cross-References

- [System Overview](system-overview.md)
- [Components](components.md)
- [Code Metrics](../analysis/code-metrics.md)
- [Technical Debt Summary](../technical-debt/summary.md)
