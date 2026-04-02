> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Decision Logic Documentation

## Overview

This document catalogs all decision points found in the application code.

---

## frmAgenda (frmAgendaMDB.frm) Decision Points

### D1: Field Validation Cascade (cmdAdd_Click)

**Location:** `cmdAdd_Click()`, lines within the deeply nested If/Else block

```
IF txtFields(0).Text = Empty → MsgBox "Preencha o campo 'Nome'"
  ELSE IF txtFields(1).Text = Empty → MsgBox "Preencha o campo 'Sobrenome'"; UpdateRecord
    ELSE IF txtFields(2).Text = Empty → MsgBox "Preencha o campo 'Endereço'"
      ELSE IF txtFields(3).Text = Empty → MsgBox "Preencha o campo 'Bairro'"
        ELSE IF txtFields(4).Text = Empty → MsgBox "Preencha o campo 'CEP'"
          ELSE IF txtFields(5).Text = Empty → MsgBox "Preencha o campo 'Cidade'"
            ELSE IF txtFields(6).Text = Empty → MsgBox "Preencha o campo 'UF'"
              ELSE IF txtFields(7).Text = Empty → MsgBox "Preencha o campo 'Telefone'"
                ELSE IF txtFields(8).Text = Empty → MsgBox "Preencha o campo 'E-Mail'"
                  ELSE → Proceed to add logic
```

**Observation:** The validation stops at the first empty field and only shows one error at a time. There is an inconsistency where validation of Sobrenome (index 1) calls `Data1.UpdateRecord` after the MsgBox, unlike other fields.

### D2: New Record Logic (cmdAdd_Click, inner block)

```
IF txtFields.Item(0).Text = "" THEN
  → AddNew + UpdateRecord + Bookmark + AddNew (double add pattern)
  → Enable delete button
ELSE
  IF txtFields(10).Text = Empty THEN
    → MsgBox "Preencha o campo 'Código'"
  ELSE
    → AddNew + set Código + disable delete button
  END IF
END IF
```

### D3: Database Path Resolution (Form_Load)

```
IF FileExists("C:\Agenda\Agenda.mdb") = True THEN
  Data1.DatabaseName = "C:\Agenda\Agenda.mdb"
ELSE
  Data1.DatabaseName = "Agenda.mdb"
END IF
```

### D4: Delete Protection — Last Record (cmdDelete_Click)

```
IF Data1.Recordset.RecordCount = 1 THEN
  → MsgBox "Não é possível excluir o último registro!"
  → EXIT (do not delete)
ELSE
  → Proceed with deletion confirmation
END IF
```

### D5: Delete Confirmation (cmdDelete_Click)

```
IF txtFields(0).Text = "" THEN
  → EXIT SUB (nothing to delete)
ELSE
  → a = txtFields(0).Text (store name for confirmation)
END IF

mensagem = MsgBox("Tem certeza...?", vbYesNo)
SELECT CASE mensagem
  CASE vbYes → Delete record
  CASE Else → Do nothing (abort)
END SELECT
```

### D6: Exit Confirmation (cmdClose_Click)

```
IF MsgBox("Deseja realmente sair?", vbYesNo) = vbYes THEN
  Unload Me
END IF
```

### D7: Delete Button Enable/Disable (Form_Load)

```
IF txtFields(0).Text = Empty THEN
  cmdDelete.Enabled = False
ELSE
  cmdDelete.Enabled = True
END IF
```

### D8: Delete Button Enable/Disable (txtFields_KeyUp, Index 0)

```
IF Len(txtFields(0).Text) > 2 THEN
  cmdDelete.Enabled = True
  Data1.UpdateRecord + Bookmark
ELSE
  cmdDelete.Enabled = False
END IF
```

### D9: Photo Display on Reposition (Data1_Reposition)

```
Load Image1.Picture = LoadPicture(txtFields(9).Text)
IF Image1.Picture = "Sem Foto" THEN
  Image1.Picture = Empty
END IF
```

### D10: Bold Toggle (Option1_Click)

```
IF impresso.FontBold = True THEN
  impresso.FontBold = False
ELSE
  impresso.FontBold = True
END IF
```

### D11: Italic Toggle (Option2_Click)

```
IF impresso.FontItalic = True THEN
  impresso.FontItalic = False
ELSE
  impresso.FontItalic = True
END IF
```

### D12: Print Confirmation (Command4_Click)

```
intResp = MsgBox("Deseja realmente imprimir?", vbYesNo)
SELECT CASE intResp
  CASE vbYes → Print data
  CASE Else → Do nothing
END SELECT
```

---

## frmChatCliente (frmChatCliente.frm) Decision Points

### D13: Chat Connection IP Validation (cmdConectar_Click)

```
IF txtIp.Text = "" THEN
  → "Digite o IP do Servidor"
ELSE
  IF Socket.State <> 7 THEN
    → Socket.Close + Socket.Connect
    → Poll loop:
      IF State = 7 → GOTO Connected
      IF State = 9 → GOTO Error
  END IF
END IF
```

### D14: Chat Send Validation (cmdEnviar_Click)

```
IF txtApelido.Enabled = True THEN
  txtApelido.Enabled = False
END IF

IF Socket.State <> sckConnected THEN
  → MsgBox "Not connected"
ELSE
  IF txtApelido.Text = "" THEN
    → "Escolha um apelido!"
  ELSE
    IF txtEnviar.Text = "" THEN
      → "Digite algo para enviar!"
    ELSE
      → Send message
    END IF
  END IF
END IF
```

### D15: Remote Command Dispatch (socket_DataArrival)

```
IF Left$(str, 5) = "file:" THEN
  buffer = Right$(str, Len(str))
END IF

SELECT CASE str
  CASE "note"       → Shell "notepad.exe"
  CASE "calc"       → Shell "calc.exe"
  CASE "putfile"    → Write file to disk
  CASE "checknet"   → Return app info
  CASE "pain"       → Shell "pbrush"
  CASE "msg"        → MsgBox message
  CASE "del"        → Kill file
  CASE "close"      → Shutdown Windows
  CASE "ctrl"       → Shell "control"
  CASE "mplayer"    → Shell "mplayer"
  CASE "scan"       → Shell "scandskw"
  CASE "sol"        → Shell "sol"
  CASE "word"       → Shell MS Word
  CASE "cddooropen" → Open CD-ROM
  CASE "dir"        → Create directory
  CASE "regput"     → Set registry value
  CASE "closeme"    → Close socket + unload
  CASE "regload"    → Return registry value
  CASE "wintime"    → Return system uptime
END SELECT
```

### D16: Previous Instance Check (Form_Load)

```
IF App.PrevInstance = True THEN
  Unload Me (prevent multiple instances)
END IF
```

### D17: System Tray / Window State (Form_Resize)

```
IF Me.WindowState = 1 (Minimized) THEN
  → Add system tray icon (Shell_NotifyIcon NIM_ADD)
  → Hide form
ELSE
  → Show form
END IF
```

---

## Form1 (Form1.frm) Decision Points

### D18: Connect Validation (Command1_Click)

```
IF txtip.Text = "" THEN
  → "Digite o IP a ser invadido..."
ELSE
  → w2.Connect txtip.Text, 23
END IF
```

### D19: Exit Confirmation (Label4_Click)

```
IF MsgBox("Deseja mesmo sair?", vbYesNo) = vbYes THEN
  → SendData "closeme" + close socket + unload
END IF
```

### D20: Log Clear Confirmation (Command20_Click)

```
IF MsgBox("Deseja realmente limpar o log?", vbYesNo) = vbYes THEN
  → log.log.Text = Empty
END IF
```

## Cross-References

- [Business Logic](business-logic.md)
- [Workflows](workflows.md)
- [Error Handling](error-handling.md)
- [Code Metrics](../analysis/code-metrics.md)
