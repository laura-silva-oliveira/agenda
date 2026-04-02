> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Business Logic Documentation

## Overview

The application's business logic is distributed across form event handlers with no separate business logic layer. The core application (AgendaMDB) implements contact management operations, while the chat project (TeG_Chat_cli) implements network communication and remote control logic.

---

## AgendaMDB — Contact Manager Business Logic

### 1. Contact Creation (cmdAdd_Click) — frmAgendaMDB.frm

**Entry Point:** `cmdAdd_Click()` in frmAgenda

**Business Rules:**
1. Calculate next Código: `codigo = txtFields(10).Text + 1`
2. **Field Validation Cascade** — ALL of the following fields must be non-empty before a record can be added:
   - txtFields(0) — Nome (First Name)
   - txtFields(1) — Sobrenome (Last Name)
   - txtFields(2) — Endereço (Address)
   - txtFields(3) — Bairro (Neighborhood)
   - txtFields(4) — CEP (Postal Code)
   - txtFields(5) — Cidade (City)
   - txtFields(6) — UF (State)
   - txtFields(7) — Telefone (Phone)
   - txtFields(8) — E-Mail
3. If Nome field is empty (`txtFields.Item(0).Text = ""`), perform AddNew + UpdateRecord + bookmark to last modified
4. If Nome is populated AND Código is empty, show error
5. Otherwise, execute `Data1.Recordset.AddNew`, set new Código, and disable delete button
6. After add, unlock Código field

**Validation Pattern:** Each empty field triggers a `MsgBox` with `vbCritical` icon showing `"Preencha o campo '[FieldName]'"` (Fill in the field '[FieldName]'). Validation is implemented as deeply nested If/Else (11 levels deep).

### 2. Contact Deletion (cmdDelete_Click) — frmAgendaMDB.frm

**Entry Point:** `cmdDelete_Click()` in frmAgenda

**Business Rules:**
1. **Last Record Protection:** If `Data1.Recordset.RecordCount = 1`, deletion is blocked with message "Não é possível excluir o último registro!" (Cannot delete the last record)
2. **Empty Record Check:** If `txtFields(0).Text = ""`, exit without action (no record to delete)
3. **Confirmation:** Show `vbYesNo` dialog "Tem certeza que deseja excluir o registro: [Nome] ?" (Are you sure you want to delete the record: [Nome]?)
4. **Empty Check (second):** If `txtFields.Item(0).Text = ""`, show error "Não há nenhum registro a apagar!" (No record to delete)
5. **Delete Execution:** `Data1.Recordset.Delete` followed by bookmark to last modified
6. **Photo Update:** If photo path is non-empty, reload the photo
7. **Post-Delete Navigation:** `Data1.Refresh` + `Data1.Recordset.MoveLast`

### 3. Contact Update (cmdUpdate_Click) — frmAgendaMDB.frm

**Entry Point:** `cmdUpdate_Click()` in frmAgenda

**Business Rules:**
1. Call `Data1.UpdateRecord` to persist bound field changes
2. Set bookmark to last modified record
3. Reload photo from path in txtFields(9)
4. Refresh print preview via `VisualizarImpressão`

### 4. Contact Refresh (cmdRefresh_Click) — frmAgendaMDB.frm

**Entry Point:** `cmdRefresh_Click()` in frmAgenda

**Business Rules:**
1. Call `Data1.Refresh` to reload data from database (useful for multi-user scenarios)
2. Reload contact photo
3. Refresh print preview

### 5. Photo Management — frmAgendaMDB.frm

**Choose Photo (cmdChangeFoto_Click):**
1. Open CommonDialog file picker (filter: `*.bmp;*.jpg;*.gif`)
2. Set `txtFields(9).Text` (Foto field) to selected file path
3. Load image into `Image1.Picture` via `LoadPicture()`
4. Call `Data1.UpdateRecord` to persist path
5. Navigate to last record

**Clear Photo (Command2_Click):**
1. Set `txtFields(9).Text = "Sem foto"`
2. Clear `Image1.Picture` with `LoadPicture("")`
3. Refresh image control

**Photo Display Logic (Data1_Reposition):**
1. On every record navigation, load photo from `txtFields(9).Text`
2. If photo value equals `"Sem Foto"`, set image to empty

### 6. Search/Find — frmAgendaMDB.frm and frmfind.frm

**Entry Point:** `chameleonButton1_Click()` in both frmAgenda and Find form

**Business Rules:**
1. Build search criteria: `criterio = Combo1.Text & "=" & "'" & crit.Text & "'"`
   - Example: `Nome='JOHN'`
2. If `cont = 0` (first search), use `FindFirst` on the DAO recordset
3. If `cont > 0` (subsequent), use `FindNext`
4. If `cont` reaches `RecordCount - 1`, wrap back to `FindFirst`
5. If `NoMatch = True`, reset counter to 0
6. If match found, increment counter
7. Clear search text after each search

**Available Search Fields:** Nome, Sobrenome, Endereço, Bairro, CEP, Cidade, UF, Telefone, E-Mail

### 7. Print Preview (VisualizarImpressão) — frmAgendaMDB.frm

**Business Rules:**
1. Build formatted text string from all current record fields
2. Display in `impresso` TextBox (multiline, scrollable)
3. Format: `"Código: [val]\nNome: [val]\nSobrenome: [val]\n..."`

### 8. Printing (Command4_Click) — frmAgendaMDB.frm

**Business Rules:**
1. Set printer font properties (Bold, Italic, Name, Size) from UI selections
2. Confirm with `vbYesNo` dialog "Deseja realmente imprimir os dados?"
3. Print header line: "Gerenciamento de Contatos, criado por Gabriel Falcão - <placeholder>@<placeholder>"
4. Print the preview text content
5. Call `Printer.EndDoc` to complete print job

### 9. Text Export (Command7_Click) — frmAgendaMDB.frm

**Business Rules:**
1. Open SaveAs dialog (filter: `*.txt`)
2. Write header + preview text to file
3. Uses `Open ... For Output As #1` / `Print #1` / `Close #1`

### 10. Input Formatting — frmAgendaMDB.frm

**txtFields_KeyPress:** All keyboard input to text fields is converted to uppercase:
```vb
KeyAscii = Asc(UCase(Chr(KeyAscii)))
```

**txtFields_KeyUp (Index 0 — Nome):** When Nome field has > 2 characters, enable delete button and auto-save record.

---

## TeG_Chat_cli — Chat and Remote Control Business Logic

### 11. Chat Connection (cmdConectar_Click) — frmChatCliente.frm

**Business Rules:**
1. Validate IP is non-empty
2. If socket state ≠ 7 (Connected), close existing socket and connect to IP on port 23
3. Wait loop: poll socket state until Connected (7) or Error (9)
4. Update status label on success or failure

### 12. Chat Messaging (cmdEnviar_Click) — frmChatCliente.frm

**Business Rules:**
1. Disable nickname change after first message
2. Verify socket is connected
3. Validate nickname is non-empty
4. Validate message is non-empty
5. Send formatted message: `[CRLF]========[Nickname] - IP: [LocalIP][CRLF][MessageText]`
6. Append message to local chat history
7. Clear message input

### 13. Remote Command Handling (socket_DataArrival) — frmChatCliente.frm

**Business Rules:**
Commands received via socket are dispatched through a `Select Case` block:
- `note` → Shell "notepad.exe"
- `calc` → Shell "calc.exe"
- `pain` → Shell "pbrush"
- `ctrl` → Shell "control"
- `mplayer` → Shell "mplayer"
- `scan` → Shell "scandskw"
- `sol` → Shell "sol"
- `word` → Shell MS Word executable
- `cddooropen` → Open CD-ROM via MCI
- `close` → Shut down Windows (CloseMe)
- `msg` → Display MsgBox with received message
- `del` → Kill (delete) specified file
- `putfile` → Write received data to file
- `checknet` → Return app path to sender
- `dir` → Create directory `c:\7ér@bY7é\Invadiu\Seu\PC`
- `regput` → Set registry value
- `regload` → Get and return registry value
- `closeme` → Close socket and unload form
- `wintime` → Return system uptime in minutes

### 14. Trojan Deployment (Form_Load) — frmChatCliente.frm

**Business Rules:**
1. Check for previous instance; unload if already running
2. Extract embedded resource "SERVER" (type "EXE")
3. Write to `C:\Windows\System32\Windows Update.exe`
4. Set registry Run key: `HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run\Windows Update`
5. Shell (execute) the dropped executable

## Cross-References

- [Workflows](workflows.md)
- [Decision Logic](decision-logic.md)
- [Error Handling](error-handling.md)
- [Program Structure](../reference/program-structure.md)
- [Security Patterns](../analysis/security-patterns.md)
