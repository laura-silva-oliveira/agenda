# Outdated Components Analysis

## Runtime and Language

### Visual Basic 6.0 Runtime — **High Severity**

| Attribute | Value |
|---|---|
| Current Version | 6.0 (SP6) |
| EOL Date | April 8, 2008 (mainstream support); extended support also ended |
| Latest Alternative | VB.NET / .NET 8+ |
| Impact | The entire codebase cannot be maintained, patched, or deployed on modern systems without compatibility layers |

**Details:**
- The VB6 IDE does not install on modern Windows versions (Windows 10/11)
- The VB6 runtime (msvbvm60.dll) ships with Windows for backward compatibility but receives no updates
- No 64-bit version exists
- Microsoft's official guidance is to migrate to .NET

### VB6 IDE — **High Severity**

| Attribute | Value |
|---|---|
| Last Release | 1998 (VB6 SP6 in 2004) |
| Status | Completely unsupported; does not install on modern Windows |
| Alternative | Visual Studio with VB.NET or C# |

## Data Access Libraries

### Microsoft DAO 3.51 Object Library — **High Severity**

| Attribute | Value |
|---|---|
| Current Version in Use | 3.51 (DAO350.DLL) |
| Status | Superseded; replaced by ADO, then ADO.NET |
| Referenced In | AgendaMDB.vbp, TeG_Chat_cli.vbp |
| Migration Path | ADO.NET with SQL Server / PostgreSQL / SQLite |

**Details:**
- DAO (Data Access Objects) was the original data access layer for VB and Access
- Superseded by ADO (ActiveX Data Objects) in the late 1990s
- Both DAO and ADO were replaced by ADO.NET in the .NET Framework
- The Jet Engine underlying DAO has known security vulnerabilities

### Microsoft ActiveX Data Objects 2.0 — **High Severity**

| Attribute | Value |
|---|---|
| Current Version in Use | 2.0 (msado20.tlb) |
| Status | Outdated; latest classic ADO is 2.8; superseded by ADO.NET |
| Referenced In | AgendaMDB.vbp |
| Usage | Referenced but not actively used in application code |

### Microsoft Access / Jet Database Engine — **High Severity**

| Attribute | Value |
|---|---|
| Current Version in Use | Jet 3.5/4.0 |
| Status | Legacy; replaced by SQL Server Express, SQLite, or Access Database Engine (ACE) |
| File | Agenda.mdb |
| Migration Path | SQLite, PostgreSQL, SQL Server Express |

**Concerns:**
- No concurrent access safety (single-file database)
- Known security vulnerabilities in Jet Engine
- File corruption risk with improper shutdown
- No stored procedures, triggers, or advanced features
- Maximum database size: 2 GB

## ActiveX (OCX) Controls

### ChameleonButton.ocx — **Medium Severity**

| Attribute | Value |
|---|---|
| Version | 1.0 |
| GUID | `{EDE6871F-B292-4B86-B602-523B7F4DC820}` |
| Status | Third-party legacy control; no longer maintained or available |
| Used In | frmAgendaMDB.frm, frmAbout.frm, frmfind.frm |
| Migration Path | Standard WinForms buttons or HTML/CSS buttons in web app |

### comdlg32.ocx (Microsoft Common Dialog) — **Medium Severity**

| Attribute | Value |
|---|---|
| Version | 1.2 |
| GUID | `{F9043C88-F6F2-101A-A3C9-08002B2F49FB}` |
| Status | Legacy Microsoft OCX; not distributed with modern Windows |
| Used In | frmAgendaMDB.frm, frmChatCliente.frm |
| Migration Path | .NET OpenFileDialog / SaveFileDialog; HTML `<input type="file">` |

### mswinsck.ocx (Microsoft Winsock Control) — **Medium Severity**

| Attribute | Value |
|---|---|
| Version | 1.0 |
| GUID | `{248DD890-BB45-11CF-9ABC-0080C7E7B78D}` |
| Status | Legacy OCX; no longer distributed by Microsoft |
| Used In | frmChatCliente.frm, Form1.frm |
| Migration Path | System.Net.Sockets (.NET), ws/socket.io (Node.js), asyncio (Python) |

## Unreferenced OCX Files

| File | Status | Notes |
|---|---|---|
| `Botão_Colorido.ocx` | Present but unused | Not referenced in any .vbp file |
| `BrasilToolOCX.ocx` | Present but unused | Not referenced in any .vbp file |

## Win32 API Usage — **Medium Severity**

The codebase makes direct Win32 API calls which are:
- Windows-specific (no cross-platform portability)
- Subject to behavioral changes across Windows versions
- Using some Win9x-era APIs (`RegisterServiceProcess` — only works on Windows 9x)

## Cross-References

- [Technical Debt Report](../technical-debt-report.md)
- [Summary](summary.md)
- [Architecture Dependencies](../architecture/dependencies.md)
- [Remediation Plan](remediation-plan.md)
