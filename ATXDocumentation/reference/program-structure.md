# Program Structure Reference

## Overview

The codebase consists of two VB6 projects containing a total of 5 forms and ~4,594 lines of code. There are no standalone BAS modules or CLS class modules in the projects.

## Project: AgendaMDB (Gerenciamento de Contatos)

### frmAgenda (`frmAgendaMDB.frm` — 1,873 lines)

**Purpose**: Main contact management form providing CRUD operations, search, photo management, print preview, and text export.

#### Controls

| Control Name | Type | Data Binding | Purpose |
|---|---|---|---|
| `txtFields(0)` | TextBox | Data1 → Nome | First name input |
| `txtFields(1)` | TextBox | Data1 → Sobrenome | Last name input |
| `txtFields(2)` | TextBox | Data1 → Endereço | Address input |
| `txtFields(3)` | TextBox | Data1 → Bairro | Neighborhood input |
| `txtFields(4)` | TextBox | Data1 → CEP | Postal code input |
| `txtFields(5)` | TextBox | Data1 → Cidade | City input |
| `txtFields(6)` | TextBox | Data1 → UF | State input |
| `txtFields(7)` | TextBox | Data1 → Telefone | Phone input |
| `txtFields(8)` | TextBox | Data1 → E-Mail | Email input |
| `txtFields(9)` | TextBox | Data1 → Foto | Photo file path (Locked) |
| `txtFields(10)` | TextBox | Data1 → Código | Record ID (Hidden, Locked) |
| `Data1` | VB.Data | Access → Agenda | DAO Data Control to Agenda.mdb |
| `cd` | CommonDialog | — | Photo file picker |
| `savetxt` | CommonDialog | — | Save text file dialog |
| `cmdAdd` | ChameleonButton | — | Add new record ("Novo") |
| `cmdDelete` | ChameleonButton | — | Delete record ("Excluir") |
| `cmdRefresh` | ChameleonButton | — | Refresh data ("Atualizar") |
| `cmdUpdate` | ChameleonButton | — | Save changes ("Salvar") |
| `cmdClose` | ChameleonButton | — | Exit application ("SAIR") |
| `cmdChangeFoto` | ChameleonButton | — | Choose photo ("Escolher Foto") |
| `Command1` | ChameleonButton | — | Show About ("SOBRE") |
| `Command2` | ChameleonButton | — | Clear photo ("Sem Foto") |
| `Command4` | ChameleonButton | — | Print ("Imprimir") |
| `Command5` | ChameleonButton | — | Refresh preview ("Atualizar Texto") |
| `Command6` | ChameleonButton | — | Reset font ("Restaurar Padrão") |
| `Command7` | ChameleonButton | — | Save text to file ("Salvar Texto Atual") |
| `chameleonButton1` | ChameleonButton | — | Search ("Localizar") |
| `Image1` | VB.Image | — | Contact photo display |
| `Label4` | VB.Label | Data1 → Código | Large record ID display |
| `impresso` | TextBox | — | Print preview textarea |
| `cmbFonte` | ListBox | — | Font selector |
| `crit` | TextBox | — | Search criteria input |
| `Combo1` | ComboBox | — | Search field selector |
| `option1` | ChameleonButton | — | Bold toggle ("Negrito") |
| `option2` | ChameleonButton | — | Italic toggle ("Itálico") |

#### Procedures & Functions

| Name | Scope | Type | Purpose |
|---|---|---|---|
| `VisualizarImpressão()` | Private | Sub | Builds print preview text from current record |
| `FileExists(filename)` | Public | Function → Integer | Checks if a file exists on disk |
| `cmdAdd_Click()` | Private | Sub | Validates fields and adds new record |
| `cmdDelete_Click()` | Private | Sub | Confirms and deletes current record |
| `cmdRefresh_Click()` | Private | Sub | Refreshes data control |
| `cmdUpdate_Click()` | Private | Sub | Saves current record changes |
| `cmdClose_Click()` | Private | Sub | Confirms and exits application |
| `cmdChangeFoto_Click()` | Private | Sub | Opens file dialog for photo selection |
| `Command1_Click()` | Private | Sub | Shows About form |
| `Command2_Click()` | Private | Sub | Clears photo to "Sem foto" |
| `Command4_Click()` | Private | Sub | Prints contact to printer |
| `Command5_Click()` | Private | Sub | Refreshes print preview |
| `Command6_Click()` | Private | Sub | Resets font to Tahoma 8pt |
| `Command7_Click()` | Private | Sub | Saves print text to .txt file |
| `chameleonButton1_Click()` | Private | Sub | Executes FindFirst/FindNext search |
| `cmbFonte_Click/Change()` | Private | Sub | Updates preview font |
| `Data1_Error()` | Private | Sub | Handles Data control errors |
| `Data1_Reposition()` | Private | Sub | Updates UI on record navigation |
| `Data1_Validate()` | Private | Sub | Handles validation on data actions |
| `Form_Load()` | Private | Sub | Initializes combo boxes, database path, font list |
| `Form_Activate()` | Private | Sub | Loads photo and refreshes preview |
| `txtFields_KeyPress()` | Private | Sub | Converts all input to uppercase |
| `txtFields_KeyUp()` | Private | Sub | Enables/disables delete based on Name length |
| `Option1_Click()` | Private | Sub | Toggles bold on preview |
| `Option2_Click()` | Private | Sub | Toggles italic on preview |

---

### frmAbout (`frmAbout.frm` — 236 lines)

**Purpose**: Simple About dialog displaying application name, author, website, and acknowledgments.

#### Controls

| Control Name | Type | Purpose |
|---|---|---|
| `Command1` | ChameleonButton | Close/Return button ("Voltar") |
| `Image1` | VB.Image | Application icon |
| `Label1-8` | VB.Label | Static text (author info, credits) |

#### Procedures

| Name | Scope | Type | Purpose |
|---|---|---|---|
| `Command1_Click()` | Private | Sub | Unloads the form |

---

### Find (`frmfind.frm` — 149 lines)

**Purpose**: Standalone search form for finding contacts by field criteria. References `frmAgenda.Data1.Recordset` directly.

#### Controls

| Control Name | Type | Purpose |
|---|---|---|
| `chameleonButton1` | ChameleonButton | Execute search ("Localizar") |
| `Combo1` | ComboBox | Field selector (Nome, Sobrenome, etc.) |
| `crit` | TextBox | Search text input |
| `Label1`, `Label2` | VB.Label | Labels |

#### Procedures

| Name | Scope | Type | Purpose |
|---|---|---|---|
| `chameleonButton1_Click()` | Private | Sub | Builds criteria string and calls FindFirst/FindNext on frmAgenda.Data1 |
| `Form_Load()` | Private | Sub | Populates Combo1 with field names |

---

## Project: TeG_Chat_cli (Chat Client / Remote Control)

### frmChatCliente (`frmChatCliente.frm` — 759 lines)

**Purpose**: Chat client with embedded malware deployment. On Form_Load, writes an executable to System32 and sets a Windows Registry Run key for persistence.

#### Controls

| Control Name | Type | Purpose |
|---|---|---|
| `Socket` | Winsock | TCP socket for chat/command communication |
| `cmdConectar` | CommandButton | Connect to server |
| `cmdDesconectar` | CommandButton | Disconnect |
| `cmdEnviar` | CommandButton | Send message |
| `txtIp` | ComboBox | Server IP input |
| `txtApelido` | TextBox | Chat nickname |
| `txtEnviar` | TextBox | Message input |
| `txtPapo` | TextBox | Chat history (read-only, multiline) |
| `Text1` | TextBox | Local IP display |
| `lblInfo` | Label | Status information |

#### Key Procedures

| Name | Scope | Type | Purpose |
|---|---|---|---|
| `Form_Load()` | Private | Sub | **MALWARE**: Writes SERVER resource to `C:\Windows\System32\Windows Update.exe`, sets registry Run key, shells the trojan |
| `cmdConectar_Click()` | Private | Sub | Connects Winsock to specified IP on port 23 |
| `cmdDesconectar_Click()` | Private | Sub | Closes socket connection |
| `cmdEnviar_Click()` | Private | Sub | Sends chat message via Winsock |
| `socket_DataArrival()` | Private | Sub | **COMMAND HANDLER**: Processes remote commands (note, calc, del, close, msg, regput, regload, etc.) |
| `HideMeFromTaskList()` | Private | Sub | Hides process from task list |
| `ShowMeInTaskList()` | Public | Sub | Shows process in task list |
| `CloseMe()` | Public | Sub | Shuts down Windows |
| `CreateNewDirectory()` | Public | Sub | Creates directories via Win32 API |

#### API Declarations

| API Function | Library | Purpose |
|---|---|---|
| `GetActiveWindow` | user32 | Gets active window handle |
| `ShellExecute` | shell32.dll | Executes files/URLs |
| `Shell_NotifyIcon` | shell32 | System tray icon management |
| `CreateDirectory` | kernel32 | Directory creation via Win32 |

---

### Form1 (`Form1.frm` — 1,492 lines)

**Purpose**: Remote control (attacker/invasor) interface for the trojan. Connects to infected machines and sends commands.

#### Controls

| Control Name | Type | Purpose |
|---|---|---|
| `w2` | Winsock | TCP socket for remote control |
| `txtip` | TextBox | Target IP input |
| `txtPort` | TextBox | Port (default: 23) |
| `Command1` | Label (used as button) | Connect to target |
| `cmdnote` | CommandButton | Open Notepad on target |
| `cmdcalc` | CommandButton | Open Calculator on target |
| `cmdpaint` | CommandButton | Open Paint on target |
| `cmdcddoor` | CommandButton | Open CD-ROM drive on target |
| `Command2` | CommandButton | Shut down target ("DESLIGAR") |
| `cmdchecknet` | CommandButton | Check network on target |
| `cmdctrl` | CommandButton | Open Control Panel on target |
| `Command3` | CommandButton | Open Solitaire on target |
| `Command4` | CommandButton | Open Scandisk on target |
| `Command5` | CommandButton | Open Media Player on target |
| `Command6` | CommandButton | Open MS Word on target |
| `Command7` | CommandButton | Create folder on target |
| `Command8` | CommandButton | Close server on target |
| `Command9` | CommandButton | Get system uptime from target |
| `Command10` | CommandButton | Send message to target |
| `Command11` | CommandButton | Delete file on target |
| `Command12` | CommandButton | Set registry value on target |
| `Command13` | CommandButton | Get registry value from target |
| `Command16` | CommandButton | Clear buffer |
| `Command17` | CommandButton | Generate server executable |
| `Timer1` | Timer | Resets caption every 5 seconds |
| `setstringal` / `getstringal` | PictureBox | Registry subkey/entry input panels |

#### Key Procedures

| Name | Scope | Type | Purpose |
|---|---|---|---|
| `Command1_Click()` | Private | Sub | Connects Winsock to target IP on port 23 |
| `Command17_Click()` | Private | Sub | **MALWARE**: Generates server executable from embedded resource |
| `w2_Connect()` | Private | Sub | Updates UI on successful connection |
| `w2_DataArrival()` | Private | Sub | Receives data from remote target |
| Various `cmdXxx_Click()` | Private | Sub | Sends command strings via Winsock |
| `LogErr()` | Private | Sub | Logs errors to a separate log form |
| `Form_Load()` | Private | Sub | Initializes form and log |

## Cross-References

- [Project Overview](../project-overview.md)
- [Components](../architecture/components.md)
- [Data Models](data-models.md)
- [Interfaces](interfaces.md)
- [Security Patterns](../analysis/security-patterns.md)
