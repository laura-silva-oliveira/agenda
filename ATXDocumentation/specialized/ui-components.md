# UI Component Documentation

## Overview

The application uses standard VB6 controls augmented with third-party ActiveX OCX controls for enhanced styling.

## ChameleonButton Controls

The ChameleonButton OCX (`ChameleonButton.ocx` v1.0) provides styled buttons with hover effects, custom colors, and icon support.

### Properties Used

| Property | Description | Example Values |
|---|---|---|
| `TX` | Button text/caption | "SAIR", "Novo", "Excluir" |
| `BTYPE` | Button type/style | 1, 8, 9 |
| `ENAB` | Enabled state | True/False |
| `FONT` | Font properties | Arial 14.25 Bold, MS Sans Serif 8.25 Bold |
| `COLTYPE` | Color type | 1, 2 |
| `BCOL` / `BCOLO` | Background color / over color | Various hex values |
| `FCOL` / `FCOLO` | Font color / over color | Various hex values |
| `MCOL` | Mouse-over color | 12632256, 16777215 |
| `MICON` | Mouse icon resource | FRX binary reference |
| `PICN` / `PICH` | Normal/hover picture | FRX binary reference |
| `SOFT` | Soft edge rendering | True/False |
| `FX` | Visual effects | 0, 1 |
| `HAND` | Hand cursor on hover | True/False |
| `CHECK` | Toggle/checkbox mode | True/False |
| `VALUE` | Check state value | True/False |

### Button Instances in frmAgenda

| Control Name | Text | Purpose | BTYPE |
|---|---|---|---|
| `cmdClose` | SAIR | Exit application | 1 |
| `cmdAdd` | Novo | Add new record | 9 |
| `cmdDelete` | Excluir | Delete record | 9 |
| `cmdRefresh` | Atualizar | Refresh data | 9 |
| `cmdUpdate` | Salvar | Save changes | 9 |
| `cmdChangeFoto` | Escolher Foto | Select photo | 8 |
| `Command1` | SOBRE | Show About | 8 |
| `Command2` | Sem Foto | Clear photo | 8 |
| `Command4` | Imprimir | Print | 9 |
| `Command5` | Atualizar Texto | Refresh preview | 9 |
| `Command6` | Restaurar Padrão | Reset font | 9 |
| `Command7` | Salvar Texto Atual | Save text | 9 |
| `chameleonButton1` | Localizar | Search | 9 |
| `option1` | Negrito | Bold toggle | 9 |
| `option2` | Itálico | Italic toggle | 9 |

## Data-Bound TextBox Controls

The main form uses a TextBox control array (`txtFields`) with indices 0-10, all bound to the `Data1` control:

| Index | DataField | Visual Properties |
|---|---|---|
| 0 | Nome | Flat, BackColor=#DFF7FD, Tahoma 8.25 |
| 1 | Sobrenome | Flat, BackColor=#DFF7FD, Tahoma 8.25 |
| 2 | Endereço | Flat, BackColor=#DFF7FD, Tahoma 8.25, Wide |
| 3 | Bairro | Flat, BackColor=#DFF7FD, Tahoma 8.25 |
| 4 | CEP | Flat, BackColor=#DFF7FD, Tahoma 8.25 |
| 5 | Cidade | Flat, BackColor=#DFF7FD, Tahoma 8.25 |
| 6 | UF | Flat, BackColor=#DFF7FD, Tahoma 8.25, Short |
| 7 | Telefone | Flat, BackColor=#DFF7FD, Tahoma 8.25 |
| 8 | E-Mail | Flat, BackColor=#DFF7FD, Tahoma 8.25 |
| 9 | Foto | Flat, BackColor=#FFF4FF, Tahoma 8.25 Bold, Locked |
| 10 | Código | Hidden, Locked, Center-aligned |

## CommonDialog Controls

| Instance | Dialog Type | Properties |
|---|---|---|
| `cd` | Open File | Title: "Escolha uma foto para o contato:", Filter: "Arquivos de Imagem\|*.bmp;*.jpg;*.gif" |
| `savetxt` | Save File | Title: "Salvar texto como:", Filter: "Arquivos de Texto\|*.txt" |

## Cross-References

- [Program Structure](../reference/program-structure.md)
- [Architecture Components](../architecture/components.md)
