# Interfaces Reference

## Overview

As a VB6 application using the RAD (Rapid Application Development) pattern, the interfaces in this codebase are primarily defined through form-level public methods, data control bindings, and Winsock socket communication protocols. There are no formal COM interfaces or abstract class definitions.

## Public Interfaces

### frmAgenda (frmAgendaMDB.frm)

#### Data Control Interface
The primary data interface is exposed through the `Data1` control, which is publicly accessible from other forms.

```vb
' Accessible as: frmAgenda.Data1.Recordset
' RecordSource: "Agenda" (table name in Agenda.mdb)
' Connect: "Access"
' RecordsetType: 1 (Dynaset)
```

**Consumed by**: `frmfind.frm` (`Find` form) accesses `frmAgenda.Data1.Recordset.FindFirst` and `frmAgenda.Data1.Recordset.FindNext`.

#### Public Function

```vb
Function FileExists(filename As String) As Integer
```
- **Input**: Full file path as string
- **Returns**: `True` (-1) if file exists, `False` (0) otherwise
- **Error Handling**: `On Error Resume Next` — returns False on any error

### frmAbout (frmAbout.frm)

No public interface. Standalone dialog invoked via `frmAbout.Show`.

### Find (frmfind.frm)

No public interface. Consumes `frmAgenda.Data1.Recordset` directly (tight coupling).

### frmChatCliente (frmChatCliente.frm)

#### Public Methods

```vb
Public Sub ShowMeInTaskList()
' Calls RegisterServiceProcess to show process in Windows task list
```

```vb
Public Sub CloseMe()
' Shuts down Windows by calling RUNDLL.EXE user.exe,exitwindows
```

```vb
Public Sub CreateNewDirectory(NewDirectory As String)
' Creates a directory structure using Win32 CreateDirectory API
```

```vb
Public Function GetCaption(lhWnd As Long) As String
' Returns the window caption text for a given window handle
```

```vb
Public Function DLHFindWin(frm As Form, WinTitle As String, CaseSensitive As Boolean) As Long
' Finds a window by title, returns window handle (hWnd) or 0
```

#### Socket Communication Protocol (Port 23)

The Winsock-based protocol uses simple text commands:

| Command String | Direction | Action on Target |
|---|---|---|
| `note` | Client → Server | Open Notepad |
| `calc` | Client → Server | Open Calculator |
| `pain` | Client → Server | Open Paint (pbrush) |
| `ctrl` | Client → Server | Open Control Panel |
| `mplayer` | Client → Server | Open Media Player |
| `scan` | Client → Server | Open Scandisk |
| `sol` | Client → Server | Open Solitaire |
| `word` | Client → Server | Open MS Word |
| `close` | Client → Server | Shut down Windows |
| `cddooropen` | Client → Server | Open CD-ROM drive |
| `dir` | Client → Server | Create directory on target |
| `msg` | Client → Server | Display message box (followed by message text) |
| `del` | Client → Server | Delete file (followed by file path) |
| `putfile` | Client → Server | Write file to target (followed by filename + data) |
| `checknet` | Client → Server | Return app path and EXE name |
| `regput` | Client → Server | Set registry value (followed by subkey, entry, value) |
| `regload` | Client → Server | Get registry value (followed by subkey, entry) |
| `closeme` | Client → Server | Close server and disconnect |
| `wintime` | Client → Server | Return system uptime |

### Form1 (Form1.frm)

#### Winsock Interface (`w2` control)

Form1 acts as the **controller/attacker** that sends the above command strings to the target. It connects to an IP on port 23 via `w2.Connect txtip.Text, 23`.

## Data Binding Interface

The VB6 Data Control (`Data1`) provides the binding interface between UI controls and the Access database:

```
Data1 (VB.Data)
├── Connect = "Access"
├── DatabaseName = "Agenda.mdb"  (or "C:\Agenda\Agenda.mdb")
├── RecordSource = "Agenda"      (table name)
├── RecordsetType = 1            (Dynaset)
│
└── Bound Controls:
    ├── txtFields(0)  ←→ Nome
    ├── txtFields(1)  ←→ Sobrenome
    ├── txtFields(2)  ←→ Endereço
    ├── txtFields(3)  ←→ Bairro
    ├── txtFields(4)  ←→ CEP
    ├── txtFields(5)  ←→ Cidade
    ├── txtFields(6)  ←→ UF
    ├── txtFields(7)  ←→ Telefone
    ├── txtFields(8)  ←→ E-Mail
    ├── txtFields(9)  ←→ Foto
    ├── txtFields(10) ←→ Código
    └── Label4        ←→ Código (display)
```

## Cross-References

- [Program Structure](program-structure.md)
- [Data Models](data-models.md)
- [Architecture Components](../architecture/components.md)
- [Security Patterns](../analysis/security-patterns.md)
