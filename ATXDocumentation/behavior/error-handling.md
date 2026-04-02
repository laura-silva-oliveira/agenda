> ⚠️ **Early Access**: Behavior documentation is in early access. Please review critically.

# Error Handling Documentation

## Overview

The codebase exhibits three distinct error handling patterns, with `On Error Resume Next` being the dominant (and most problematic) approach.

---

## Pattern 1: On Error Resume Next (Error Suppression)

**Prevalence:** Used in the vast majority of procedures across all forms.

**Behavior:** Suppresses all runtime errors — execution continues on the next line after any error occurs. The error information is available via the `Err` object but is never checked.

### Occurrences in frmAgenda (frmAgendaMDB.frm)

| Procedure | Error Handling | Concerns |
|---|---|---|
| `FileExists()` | `On Error Resume Next` | Used correctly here — checks `Err` object after Dir$() call |
| `chameleonButton1_Click()` | `On Error Resume Next` | Silently ignores FindFirst/FindNext failures |
| `cmdAdd_Click()` | `On Error Resume Next` | Silently ignores AddNew/UpdateRecord failures — could cause data loss |
| `cmdChangeFoto_Click()` | `On Error Resume Next` | Silently ignores file dialog cancellation and LoadPicture failures |
| `cmdDelete_Click()` | `On Error Resume Next` | Silently ignores Delete/Bookmark failures |
| `cmdRefresh_Click()` | `On Error Resume Next` | Silently ignores Refresh failures |
| `cmdUpdate_Click()` | `On Error Resume Next` | Silently ignores UpdateRecord failures — could cause data loss |
| `cmdClose_Click()` | `On Error Resume Next` | Silently ignores MsgBox/Unload failures |
| `Command2_Click()` | `On Error Resume Next` | Silently ignores LoadPicture failures |
| `Data1_Error()` | `On Error Resume Next` | Error handler itself suppresses errors |
| `Data1_Reposition()` | `On Error Resume Next` | Silently ignores navigation errors |
| `Data1_Validate()` | `On Error Resume Next` | Silently ignores validation errors |
| `Form_Activate()` | `On Error Resume Next` | Silently ignores load failures |
| `Form_Load()` | `On Error Resume Next` | Silently ignores initialization failures |
| `txtFields_KeyUp()` | `On Error Resume Next` | Silently ignores UpdateRecord failures on keyup |

### Occurrences in frmChatCliente (frmChatCliente.frm)

| Procedure | Error Handling |
|---|---|
| `HideMeFromTaskList()` | `On Error Resume Next` |
| `ShowMeInTaskList()` | `On Error Resume Next` |
| `CloseMe()` | `On Error Resume Next` |
| `cmdConectar_Click()` | `On Error Resume Next` |
| `cmdDesconectar_Click()` | `On Error Resume Next` |
| `cmdEnviar_Click()` | `On Error Resume Next` |
| `cmdSair_Click()` | `On Error Resume Next` |
| `cmdSobre_Click()` | `On Error Resume Next` |
| `Form_Load()` | `On Error Resume Next` |
| `Form_QueryUnload()` | `On Error Resume Next` |
| `Form_MouseMove()` | `On Error Resume Next` |
| `Form_Resize()` | `On Error Resume Next` |
| `mnuAbout_Click()` | `On Error Resume Next` |
| `mnuOptions_Click()` | `On Error Resume Next` |
| `txtPapo_Change()` | `On Error Resume Next` |
| `socket_DataArrival()` | `On Error Resume Next` |

### Correctly Used

Only one instance uses `On Error Resume Next` correctly:

```vb
Function FileExists(filename As String) As Integer
    On Error Resume Next
    x% = Len(Dir$(filename))
    If err Or x% = 0 Then FileExists = False Else FileExists = True
End Function
```

Here, the error is explicitly checked after the potentially-failing operation.

---

## Pattern 2: On Error GoTo (Structured Error Handling)

**Prevalence:** Used in a few procedures, primarily in Form1.frm.

### Occurrences in frmAgenda (frmAgendaMDB.frm)

| Procedure | Label | Behavior |
|---|---|---|
| `Command4_Click()` | `err:` | Sets `Me.Caption = err.Description` and exits |
| `Command7_Click()` | `err:` | Exits sub silently on error |

### Occurrences in Form1 (Form1.frm)

| Procedure | Label | Behavior |
|---|---|---|
| `cmdcalc_Click()` | `err_cmdcalc_Click:` | Shows MsgBox with error details + calls `LogErr` |
| `cmdchecknet_Click()` | `err_cmdchecknet_Click:` | Shows MsgBox with error details + calls `LogErr` |
| `cmdnote_Click()` | `err_cmdnote_Click:` | Shows MsgBox with error details + calls `LogErr` |
| `cmdpaint_Click()` | `err_cmdpaint_Click:` | Shows MsgBox with error details + calls `LogErr` |
| `Command1_Click()` | `err_Command1_Click:` | Calls `LogErr` |
| `Command2_Click()` | `err_Command2_Click:` | Shows MsgBox with error details + calls `LogErr` |
| `w2_Connect()` | `err_w2_Connect:` | Calls `LogErr` |
| `w2_DataArrival()` | `err_w2_DataArrival:` | Shows MsgBox with error details + calls `LogErr` |

**Notable Bug:** In many of these, the `Exit Sub` before the error label means the error handler may also execute during normal flow since there is sometimes a missing `Exit Sub`.

---

## Pattern 3: Data Control Error Event (Data1_Error)

**Location:** `Data1_Error()` in frmAgendaMDB.frm

```vb
Private Sub Data1_Error(DataErr As Integer, Response As Integer)
    On Error Resume Next
    MsgBox "Data error event hit err:" & Error$(DataErr)
    Response = 0  ' throw away the error
End Sub
```

This is the VB6 Data Control's built-in error event. When a data operation fails, VB6 fires this event. The implementation:
1. Suppresses its own errors with `On Error Resume Next`
2. Shows a generic error message
3. Sets `Response = 0` to suppress the error (throw it away)

---

## Pattern 4: LogErr Subroutine (Form1.frm)

**Location:** `LogErr()` in Form1.frm

```vb
Private Sub LogErr()
    If err.Number <> 0 Then
        log.log.Text = log.log.Text & Time & vbCrLf & _
            "Ocorreu o Erro: " & err.Description & vbCrLf & _
            "Causado por: " & err.Source & vbCrLf & _
            "Nº do Erro: " & err.Number & vbCrLf & _
            "===============" & vbCrLf
    End If
End Sub
```

This is the most sophisticated error handling in the codebase. It:
1. Checks if an error actually occurred (`err.Number <> 0`)
2. Logs the error details (time, description, source, number) to a persistent log form
3. Is called from error handlers in Form1's procedures

---

## Error Recovery Patterns

| Scenario | Recovery | Location |
|---|---|---|
| Database path not found | Falls back to local `Agenda.mdb` | `Form_Load()` |
| Photo file not found | Error suppressed; image stays empty | `LoadPicture()` calls |
| Socket connection fails | Status label updated; socket closed | `cmdConectar_Click()` |
| Socket send fails | Error suppressed | Various send procedures |
| Last record deletion | Blocked with error message | `cmdDelete_Click()` |
| Print failure | Caption set to error description | `Command4_Click()` |
| File save failure | Error suppressed | `Command7_Click()` |

## Risk Assessment

| Risk | Impact | Description |
|---|---|---|
| Silent data loss | **High** | `cmdAdd_Click` and `cmdUpdate_Click` suppress database operation failures |
| Inconsistent UI state | **Medium** | Errors during `Data1_Reposition` are suppressed, potentially showing stale data |
| Undetectable failures | **High** | Pervasive `On Error Resume Next` makes it impossible to know when operations fail |
| Missing error context | **Medium** | Most error handlers provide no useful diagnostic information |

## Cross-References

- [Business Logic](business-logic.md)
- [Decision Logic](decision-logic.md)
- [Code Metrics](../analysis/code-metrics.md)
- [Technical Debt Summary](../technical-debt/summary.md)
