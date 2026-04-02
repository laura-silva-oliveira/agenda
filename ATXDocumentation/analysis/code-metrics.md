# Code Metrics

## Summary

| Metric | Value |
|---|---|
| **Total Source Lines** | 4,594 |
| **Source Files** | 7 (5 .frm, 2 .vbp) |
| **Forms** | 5 |
| **Class Modules** | 0 |
| **Standard Modules** | 0 |
| **Projects** | 2 |

## Lines Per File

| File | Type | Lines | % of Total |
|---|---|---|---|
| `frmAgendaMDB.frm` | Form | 1,873 | 40.8% |
| `Form1.frm` | Form | 1,492 | 32.5% |
| `frmChatCliente.frm` | Form | 759 | 16.5% |
| `frmAbout.frm` | Form | 236 | 5.1% |
| `frmfind.frm` | Form | 149 | 3.2% |
| `AgendaMDB.vbp` | Project | 41 | 0.9% |
| `TeG_Chat_cli.vbp` | Project | 41 | 0.9% |
| **Total** | | **4,591** | **100%** |

## Lines Breakdown by Type (Estimated)

| Line Type | Approx. Lines | Notes |
|---|---|---|
| Form designer markup (controls) | ~2,800 | VB6 control property definitions |
| VBA code (procedures) | ~1,500 | Executable code |
| Comments | ~100 | Inline comments (mostly in Portuguese) |
| Blank lines | ~150 | Formatting whitespace |
| Project file configuration | ~44 | VBP/VBW project settings |

## Control Counts Per Form

| Form | Controls | Data-Bound Controls | Custom OCX Controls |
|---|---|---|---|
| frmAgenda (frmAgendaMDB.frm) | ~53 | 12 (11 TextBox + 1 Label) | ~14 ChameleonButtons, 2 CommonDialogs |
| frmAbout (frmAbout.frm) | ~11 | 0 | 1 ChameleonButton |
| Find (frmfind.frm) | ~5 | 0 | 1 ChameleonButton |
| frmChatCliente (frmChatCliente.frm) | ~14 | 0 | 1 Winsock |
| Form1 (Form1.frm) | ~49 | 0 | 1 Winsock, 1 Timer |

## Procedure Metrics

### frmAgenda (frmAgendaMDB.frm)

| Procedure | Approx. Lines | Complexity | Notes |
|---|---|---|---|
| `cmdAdd_Click()` | 45 | High (11 nested levels) | Most complex procedure in codebase |
| `cmdDelete_Click()` | 25 | Medium | Multiple conditional branches |
| `Form_Load()` | 25 | Medium | Initialization with loops |
| `chameleonButton1_Click()` | 15 | Medium | Search with FindFirst/FindNext |
| `Data1_Validate()` | 15 | Low | Select Case with no actions |
| `Data1_Reposition()` | 10 | Low | Simple reposition handler |
| `Command4_Click()` | 15 | Low | Print with confirmation |
| `VisualizarImpressão()` | 12 | Low | Simple string concatenation |
| Other procedures | 5-10 each | Low | Simple event handlers |

### frmChatCliente (frmChatCliente.frm)

| Procedure | Approx. Lines | Complexity | Notes |
|---|---|---|---|
| `socket_DataArrival()` | 55 | High | Select Case with 18 commands |
| `cmdConectar_Click()` | 30 | Medium | State machine with polling loop |
| `cmdEnviar_Click()` | 25 | Medium | Nested validation |
| `Form_Load()` | 15 | Low | Malware deployment |
| `DLHFindWin()` | 20 | Medium | Window enumeration loop |

### Form1 (Form1.frm)

| Procedure | Approx. Lines | Complexity | Notes |
|---|---|---|---|
| `Command14_Click()` | 20 | Low | Registry set via Winsock |
| `Command15_Click()` | 20 | Low | Registry get via Winsock |
| `Command1_Click()` | 15 | Low | Connect to target |
| `LogErr()` | 8 | Low | Error logging |
| 20+ command handlers | 5-10 each | Low | Simple SendData commands |

## Cyclomatic Complexity Assessment

| Procedure | Est. Cyclomatic Complexity | Rating |
|---|---|---|
| `cmdAdd_Click()` (frmAgenda) | ~15 | 🔴 High |
| `socket_DataArrival()` (frmChatCliente) | ~20 | 🔴 High |
| `cmdDelete_Click()` (frmAgenda) | ~8 | 🟡 Medium |
| `cmdConectar_Click()` (frmChatCliente) | ~6 | 🟡 Medium |
| `cmdEnviar_Click()` (frmChatCliente) | ~5 | 🟡 Medium |
| `Form_Load()` (frmAgenda) | ~5 | 🟡 Medium |
| All other procedures | 1-3 | 🟢 Low |

## Cross-References

- [Complexity Analysis](complexity-analysis.md)
- [Dependency Analysis](dependency-analysis.md)
- [Program Structure](../reference/program-structure.md)
- [Maintenance Burden](../technical-debt/maintenance-burden.md)
