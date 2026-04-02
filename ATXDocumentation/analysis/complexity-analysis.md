# Complexity Analysis

## Overview

This document provides a detailed complexity assessment of the codebase, focusing on the most complex procedures and overall architectural complexity.

## Most Complex Procedures

### 1. cmdAdd_Click() — frmAgendaMDB.frm — 🔴 High

**Nesting Depth:** 11 levels
**Estimated Cyclomatic Complexity:** ~15
**Lines:** ~45

This is the most complex procedure in the codebase. It implements field validation through deeply nested If/Else blocks (one level per field), followed by additional conditional logic for the AddNew operation. The nesting makes it extremely difficult to trace execution flow and introduces high bug risk.

**Key complexity factors:**
- 11 sequential field emptiness checks, each adding a nesting level
- Inner branching for empty vs. populated Nome field
- Inconsistent behavior: Sobrenome validation calls `Data1.UpdateRecord` while others do not
- Multiple `End If` closers that are easy to misalign

### 2. socket_DataArrival() — frmChatCliente.frm — 🔴 High

**Estimated Cyclomatic Complexity:** ~20
**Lines:** ~55

This procedure handles all incoming remote commands via a `Select Case` with 18 cases. Each case performs different operations (shell execution, file I/O, registry manipulation, etc.).

**Key complexity factors:**
- 18 distinct command cases
- Multiple `GetData` calls with different variable targets
- Mix of simple and complex operations within cases
- Buffer handling with `Left$` prefix check

### 3. cmdDelete_Click() — frmAgendaMDB.frm — 🟡 Medium

**Estimated Cyclomatic Complexity:** ~8
**Lines:** ~25

**Key complexity factors:**
- Guard clause for last record
- Guard clause for empty record
- Confirmation dialog with Select Case
- Additional empty check inside confirmation
- Post-delete navigation and photo refresh

### 4. cmdConectar_Click() — frmChatCliente.frm — 🟡 Medium

**Estimated Cyclomatic Complexity:** ~6
**Lines:** ~30

**Key complexity factors:**
- IP validation
- Socket state check
- Polling loop with GoTo-based exit
- Two exit points via GoTo labels (10, 20)

## Architectural Complexity

| Aspect | Complexity | Notes |
|---|---|---|
| **Module structure** | Low | Flat structure — only form modules, no class/standard modules |
| **Dependency graph** | Low | Simple dependencies — forms reference each other directly |
| **Data model** | Low | Single table, simple fields |
| **Threading** | Low | Single-threaded; uses DoEvents for responsiveness |
| **State management** | Medium | Form-level variables; Data control manages record state |
| **Network protocol** | Medium | Custom text-based command protocol with no formal spec |

## Cross-References

- [Code Metrics](code-metrics.md)
- [Maintenance Burden](../technical-debt/maintenance-burden.md)
- [Patterns](../architecture/patterns.md)
