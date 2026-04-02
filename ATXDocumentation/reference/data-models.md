# Data Models Reference

## Overview

The application uses a single Microsoft Access database (`Agenda.mdb`) with one primary table called `Agenda`. The data model is accessed through the VB6 Data Control using DAO 3.51 (Jet engine).

## Database: Agenda.mdb

### Table: Agenda

The `Agenda` table stores contact information. Field definitions are inferred from the data-bound controls in `frmAgendaMDB.frm`:

| Field Name | Portuguese Label | Inferred Type | Max Length | Nullable | Notes |
|---|---|---|---|---|---|
| Código | Código | AutoNumber/Text | 50 | No | Primary key, auto-incremented in code (`txtFields(10).Text + 1`) |
| Nome | Nome | Text | 50 | No* | Required by validation in `cmdAdd_Click` |
| Sobrenome | Sobrenome | Text | 50 | No* | Required by validation in `cmdAdd_Click` |
| Endereço | Endereço | Text | 50 | No* | Required by validation |
| Bairro | Bairro | Text | 50 | No* | Required by validation |
| CEP | CEP | Text | 50 | No* | Required by validation |
| Cidade | Cidade | Text | 50 | No* | Required by validation |
| UF | UF | Text | 50 | No* | Required by validation |
| Telefone | Telefone | Text | 50 | No* | Required by validation |
| E-Mail | E-Mail | Text | 50 | No* | Required by validation |
| Foto | Foto | Text | — | Yes | Stores file path to photo image (e.g., `C:\photos\contact.jpg`) |

> \* Validation is enforced at the application level in `cmdAdd_Click()`, not at the database level.

### Data Access Pattern

```
┌──────────────────────┐
│    frmAgenda (UI)     │
│   ┌───────────────┐   │
│   │  Data1 Control│   │
│   │  (VB.Data)    │   │
│   └───────┬───────┘   │
│           │ DAO 3.51  │
└───────────┼───────────┘
            │
   ┌────────▼────────┐
   │   Jet Engine     │
   │   (DAO350.DLL)   │
   └────────┬────────┘
            │
   ┌────────▼────────┐
   │   Agenda.mdb     │
   │  ┌────────────┐  │
   │  │ Agenda tbl │  │
   │  └────────────┘  │
   └──────────────────┘
```

### Record Operations

| Operation | Method | Source Location |
|---|---|---|
| **Create** | `Data1.Recordset.AddNew` followed by `Data1.UpdateRecord` | `cmdAdd_Click()` in frmAgendaMDB.frm |
| **Read** | Data-bound controls automatically display current record | Data1 control binding |
| **Update** | `Data1.UpdateRecord` + `Data1.Recordset.Bookmark = Data1.Recordset.LastModified` | `cmdUpdate_Click()` |
| **Delete** | `Data1.Recordset.Delete` + `Data1.Refresh` + `Data1.Recordset.MoveLast` | `cmdDelete_Click()` |
| **Search** | `Data1.Recordset.FindFirst criterio` / `FindNext criterio` | `chameleonButton1_Click()` |
| **Navigate** | Data1 control's built-in navigation buttons | Data1 control |
| **Refresh** | `Data1.Refresh` | `cmdRefresh_Click()` |

### Key Field: Código (Record ID)

The `Código` field serves as the record identifier. It is:
- Displayed in `Label4` (large font) and `txtFields(10)` (hidden)
- Auto-incremented in code: `codigo = txtFields(10).Text + 1`
- Not a true database AutoNumber — it is managed by application logic
- Locked from manual editing in the UI (`txtFields(10).Locked = True`)

### Photo Storage Model

Photos are stored as **file paths** in the `Foto` field, not as binary blobs:
- Path stored: e.g., `C:\photos\contact.jpg`
- Supported formats: `*.bmp`, `*.jpg`, `*.gif` (defined in CommonDialog filter)
- Display: `Image1.Picture = LoadPicture(txtFields(9).Text)`
- "No photo" value: `"Sem foto"` text string

### Search Criteria Model

Search is performed using DAO `FindFirst`/`FindNext` with a string criteria:
```vb
criterio = Combo1.Text & "=" & "'" & crit.Text & "'"
' Example: Nome='JOHN'
```

Available search fields (populated in `Form_Load` and `Find.Form_Load`):
- Nome, Sobrenome, Endereço, Bairro, CEP, Cidade, UF, Telefone, E-Mail

### Chat Communication Data Model (frmChatCliente)

The chat uses a simple text-based protocol over Winsock (TCP port 23):

```
Message Format:
  [CRLF]========[Nickname] - IP: [LocalIP][CRLF][MessageText]

Example:
  ========Diego - IP: 192.168.1.100
  Hello everyone!
```

## Cross-References

- [Program Structure](program-structure.md)
- [Interfaces](interfaces.md)
- [Architecture Dependencies](../architecture/dependencies.md)
- [Dependency Analysis](../analysis/dependency-analysis.md)
