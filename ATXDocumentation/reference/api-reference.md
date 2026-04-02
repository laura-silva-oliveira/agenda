# API Reference

## Overview

This VB6 application does not expose formal APIs. This document catalogs the internal interfaces, Win32 API declarations, and the Winsock command protocol that serve as the application's programmatic interfaces.

## Internal Form APIs

### frmAgenda

| Member | Type | Access | Description |
|---|---|---|---|
| `Data1` | VB.Data | Public (default) | DAO Data Control bound to Agenda.mdb |
| `Data1.Recordset` | DAO.Recordset | Public | Dynaset recordset for the Agenda table |
| `FileExists(filename As String)` | Function → Integer | Public | Returns True if file exists, False otherwise |
| `txtFields(Index)` | TextBox array | Public (default) | Data-bound text fields (0-10) |

### frmChatCliente

| Member | Type | Access | Description |
|---|---|---|---|
| `ShowMeInTaskList()` | Sub | Public | Shows process in Windows task list |
| `CloseMe()` | Sub | Public | Shuts down Windows |
| `CreateNewDirectory(NewDirectory)` | Sub | Public | Creates directory tree using Win32 API |
| `GetCaption(lhWnd As Long)` | Function → String | Public | Returns window caption text |
| `DLHFindWin(frm, WinTitle, CaseSensitive)` | Function → Long | Public | Finds window by title, returns hWnd |

## Win32 API Declarations

See [Interfaces Reference](interfaces.md) and [Architecture Dependencies](../architecture/dependencies.md) for the complete Win32 API listing.

## Winsock Command Protocol

See [Winsock Protocol Documentation](../specialized/winsock-protocol.md) for the complete TCP command reference.

## Cross-References

- [Interfaces](interfaces.md)
- [Program Structure](program-structure.md)
- [Winsock Protocol](../specialized/winsock-protocol.md)
