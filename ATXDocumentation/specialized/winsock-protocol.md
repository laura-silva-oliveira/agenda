# Winsock Communication Protocol

## Overview

The TeG_Chat_cli project implements a custom text-based command protocol over TCP using the Microsoft Winsock Control (mswinsck.ocx).

## Connection Parameters

| Parameter | Value |
|---|---|
| Transport | TCP |
| Port | 23 (Telnet port) |
| Encoding | Text (no binary framing) |
| Authentication | None |
| Encryption | None (plaintext) |

## Protocol Flow

```
Controller (Form1)                    Agent (frmChatCliente)
    │                                        │
    │  w2.Connect IP, 23                     │
    │────────────────────────────────────────►│
    │                                        │ socket_DataArrival
    │  w2.SendData "command"                 │
    │────────────────────────────────────────►│
    │                                        │ Select Case str
    │                                        │ Execute command
    │         Response (optional)             │
    │◄────────────────────────────────────────│
    │                                        │
```

## Command Reference

### Simple Commands (no additional data)

| Command | Description | Agent Action |
|---|---|---|
| `note` | Open Notepad | `Shell "notepad.exe", vbMaximizedFocus` |
| `calc` | Open Calculator | `Shell "calc.exe", vbMaximizedFocus` |
| `pain` | Open Paint | `Shell "pbrush", vbMaximizedFocus` |
| `ctrl` | Open Control Panel | `Shell "control", vbMaximizedFocus` |
| `mplayer` | Open Media Player | `Shell "mplayer", vbMaximizedFocus` |
| `scan` | Open Scandisk | `Shell "scandskw", vbMaximizedFocus` |
| `sol` | Open Solitaire | `Shell "sol", vbMaximizedFocus` |
| `word` | Open MS Word | `Shell "C:\...\Winword.exe", vbMaximizedFocus` |
| `cddooropen` | Open CD-ROM drive | `mciSendString("set CDAudio door open", ...)` |
| `close` | Shutdown Windows | `Shell("RUNDLL.EXE user.exe,exitwindows")` |
| `closeme` | Close agent | `Socket.Close` + `Unload Me` |
| `dir` | Create directory | `CreateNewDirectory("c:\7ér@bY7é\Invadiu\Seu\PC")` |

### Commands with Additional Data

| Command | Additional Data | Agent Action |
|---|---|---|
| `msg` | `mesag` (message text) | `MsgBox mesag, , "Mensagem"` |
| `del` | `file` (file path) | `Kill file` |
| `putfile` | `filename` + `file` (data) | Write data to file |
| `checknet` | (none) | Returns `App.Path & "\" & App.EXEName` |
| `wintime` | (none) | Returns system uptime in minutes |
| `regput` | `subk` + `ent` + `val` | `SetStringValue subk, ent, val` |
| `regload` | `subk` + `ent` | Returns `GetStringValue(subk, ent)` |

### Chat Messages

Chat messages follow a different format (not command-based):

```
[CRLF]========[Nickname] - IP: [LocalIP][CRLF][MessageText]
```

## Data Arrival Handling

The `socket_DataArrival` handler calls `Socket.GetData` multiple times to read different pieces of data:

```vb
Socket.GetData str       ' Command string
Socket.GetData file      ' File data
Socket.GetData filename  ' File name
Socket.GetData mesag     ' Message text
Socket.GetData subk      ' Registry subkey
Socket.GetData ent       ' Registry entry
Socket.GetData val       ' Registry value
```

## Cross-References

- [Interfaces](../reference/interfaces.md)
- [Security Patterns](../analysis/security-patterns.md)
- [Behavioral Diagrams](../diagrams/behavioral/sequence-diagrams.md)
