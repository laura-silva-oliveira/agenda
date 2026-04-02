> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Workflows Documentation

## Overview

This document describes the application-level workflows representing core business operations. Build, test, lint, and CI/CD workflows are excluded.

---

## Workflow 1: Contact Creation

**Entry Point:** `cmdAdd_Click()` in `frmAgendaMDB.frm`

```
User clicks "Novo" (New)
        │
        ▼
Calculate next Código
(txtFields(10).Text + 1)
        │
        ▼
┌─────────────────────────────┐
│  Validate Nome (0) non-empty │
│  If empty → MsgBox error     │
│  Else ↓                      │
│  Validate Sobrenome (1)      │
│  If empty → MsgBox error     │
│  Else ↓                      │
│  Validate Endereço (2)       │
│  ... (continue for fields    │
│       3 through 8)           │
│  Else ↓                      │
│  All fields valid            │
└─────────────┬───────────────┘
              │
              ▼
    ┌─────────────────┐
    │ Is Nome empty?  │──Yes──► AddNew + UpdateRecord
    │ (second check)  │         + Bookmark LastModified
    └────────┬────────┘         + AddNew again
             │ No
             ▼
    ┌──────────────────┐
    │ Is Código empty? │──Yes──► MsgBox error
    └────────┬─────────┘
             │ No
             ▼
    Data1.Recordset.AddNew
    Set txtFields(10) = new código
    Set Label4 = new código
    Disable delete button
              │
              ▼
    Unlock Código field
    [Workflow Complete]
```

---

## Workflow 2: Contact Deletion

**Entry Point:** `cmdDelete_Click()` in `frmAgendaMDB.frm`

```
User clicks "Excluir" (Delete)
        │
        ▼
┌──────────────────────────┐
│ RecordCount = 1?         │──Yes──► MsgBox "Cannot delete last record"
│ (last record protection) │         [Workflow Aborted]
└──────────┬───────────────┘
           │ No
           ▼
┌──────────────────────┐
│ Nome field empty?    │──Yes──► Exit Sub (nothing to delete)
└──────────┬───────────┘
           │ No
           ▼
MsgBox "Are you sure?"
(vbYesNo)
     │
     ├──No──► [Workflow Aborted]
     │
     ▼ Yes
┌──────────────────────┐
│ Nome Item(0) empty?  │──Yes──► MsgBox "No record to delete"
└──────────┬───────────┘
           │ No
           ▼
    Data1.Recordset.Delete
    Bookmark = LastModified
    Load photo if exists
           │
           ▼
    Data1.Refresh
    Data1.Recordset.MoveLast
    [Workflow Complete]
```

---

## Workflow 3: Contact Search

**Entry Point:** `chameleonButton1_Click()` in `frmAgendaMDB.frm` (also duplicated in `frmfind.frm`)

```
User enters search text + selects field
User clicks "Localizar" (Find)
        │
        ▼
Build criteria string:
  [FieldName]='[SearchText]'
  e.g., Nome='JOÃO'
        │
        ▼
┌─────────────────────┐
│ Is cont = 0?        │──Yes──► FindFirst(criteria)
│ (first search)      │
└──────────┬──────────┘
           │ No
           ▼
    FindNext(criteria)
           │
           ▼
┌──────────────────────────────┐
│ cont = RecordCount - 1?     │──Yes──► FindFirst(criteria)
│ (wrapped around all records) │         (restart from beginning)
└──────────┬───────────────────┘
           │ No
           ▼
┌──────────────────┐
│ NoMatch = True?  │──Yes──► Reset cont = 0
└──────────┬───────┘
           │ No (match found)
           ▼
    Increment cont
    Data control navigates to match
    Clear search text
    [Workflow Complete]
```

---

## Workflow 4: Photo Selection and Display

**Entry Point:** `cmdChangeFoto_Click()` in `frmAgendaMDB.frm`

```
User clicks "Escolher Foto" (Choose Photo)
        │
        ▼
CommonDialog.ShowOpen
(filter: *.bmp;*.jpg;*.gif)
        │
        ▼
┌──────────────────────┐
│ User selected file?  │──No──► [Workflow Aborted - Error suppressed]
└──────────┬───────────┘
           │ Yes
           ▼
Set txtFields(9).Text = filename
Load Image1.Picture = LoadPicture(path)
Data1.UpdateRecord
Data1.Recordset.MoveLast
[Workflow Complete]
```

**Automatic Photo Loading (Data1_Reposition):**
```
Record navigation occurs
        │
        ▼
Load Image1.Picture from txtFields(9).Text
        │
        ▼
┌────────────────────────┐
│ Photo = "Sem Foto"?    │──Yes──► Set Image1.Picture = Empty
└──────────┬─────────────┘
           │ No
           ▼
Photo displayed
Refresh print preview
[Complete]
```

---

## Workflow 5: Print Contact Data

**Entry Point:** `Command4_Click()` in `frmAgendaMDB.frm`

```
User clicks "Imprimir" (Print)
        │
        ▼
Set Printer.Font properties:
  - Bold = option1.Value
  - Italic = option2.Value
  - Name = cmbFonte.Text
  - Size = cmbTamanho.Text
        │
        ▼
MsgBox "Deseja realmente imprimir?"
(vbYesNo)
     │
     ├──No──► [Workflow Aborted]
     │
     ▼ Yes
Printer.Print header + impresso.Text
Printer.EndDoc
[Workflow Complete]
```

---

## Workflow 6: Chat Connection and Messaging

**Entry Point:** `cmdConectar_Click()` and `cmdEnviar_Click()` in `frmChatCliente.frm`

```
=== Connection ===

User enters IP, clicks "Conectar"
        │
        ▼
┌────────────────────┐
│ IP field empty?    │──Yes──► Show "Enter server IP"
└────────┬───────────┘
         │ No
         ▼
┌────────────────────────┐
│ Socket.State ≠ 7?      │──No──► Already connected
│ (not already connected) │
└────────┬───────────────┘
         │ Yes
         ▼
Socket.Close (reset)
Socket.Connect IP, Port 23
         │
         ▼
  ┌──── Polling Loop ────┐
  │  If State = 7 → GOTO │──► Connected: Update status
  │  If State = 9 → GOTO │──► Error: Update status, close
  │  DoEvents             │
  └───────────────────────┘

=== Messaging ===

User types message, clicks "Enviar"
        │
        ▼
Disable nickname editing
        │
        ▼
┌──────────────────────┐
│ Socket connected?    │──No──► MsgBox "Not connected"
└────────┬─────────────┘
         │ Yes
         ▼
┌──────────────────┐
│ Nickname empty?  │──Yes──► Show "Choose a nickname"
└────────┬─────────┘
         │ No
         ▼
┌──────────────────┐
│ Message empty?   │──Yes──► Show "Type something to send"
└────────┬─────────┘
         │ No
         ▼
Socket.SendData formatted message
Append to txtPapo (chat history)
Clear txtEnviar
[Workflow Complete]
```

---

## Workflow 7: Application Initialization

**Entry Point:** `Form_Load()` in `frmAgendaMDB.frm`

```
Application starts → frmAgenda loads
        │
        ▼
Populate Combo1 with field names
(Nome, Sobrenome, Endereço, ...)
        │
        ▼
┌──────────────────────────────┐
│ File exists C:\Agenda\       │
│ Agenda.mdb?                  │──Yes──► Data1.DatabaseName = C:\Agenda\Agenda.mdb
└──────────┬───────────────────┘
           │ No
           ▼
Data1.DatabaseName = "Agenda.mdb" (local)
           │
           ▼
Load photo if txtFields(9) non-empty
Bookmark = LastModified
Unlock Código field
           │
           ▼
Enable/Disable delete based on Nome
           │
           ▼
Populate font list (Screen.Fonts)
Populate font size list (6 to 72)
[Initialization Complete]
```

## Cross-References

- [Business Logic](business-logic.md)
- [Decision Logic](decision-logic.md)
- [Error Handling](error-handling.md)
- [Behavioral Diagrams](../diagrams/behavioral/)
