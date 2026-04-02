# ATXDocumentation — Agenda (Gerenciamento de Contatos)

## 📋 Quick Navigation

| Section | Description |
|---|---|
| 📄 [Project Overview](project-overview.md) | Project metadata, technology stack, data model |
| 🔴 [Technical Debt Report](technical-debt-report.md) | **START HERE** — Executive summary with AWS recommendation |
| 🏗️ [Architecture](architecture/) | System design, components, dependencies, patterns |
| 🔄 [Behavior](behavior/) | Business logic, workflows, decision trees, error handling |
| 📊 [Analysis](analysis/) | Code metrics, dependency analysis, security patterns |
| 📐 [Diagrams](diagrams/) | Visual documentation (structural, behavioral, architecture) |
| 📚 [Reference](reference/) | Program structure, interfaces, data models, API reference |
| 🔧 [Technical Debt](technical-debt/) | Detailed debt analysis and remediation plan |
| 🚀 [Migration](migration/) | Migration planning, test specs, validation criteria |
| ⚙️ [Specialized](specialized/) | Database schema, protocol docs, UI component docs |

---

## Project Summary

This repository contains two Visual Basic 6 (VB6) desktop applications:

1. **Gerenciamento de Contatos** (AgendaMDB) — A contact management application backed by Microsoft Access
2. **TeG Chat Client** (TeG_Chat_cli) — A chat client with embedded remote-control/trojan functionality

| Attribute | Value |
|---|---|
| Language | Visual Basic 6.0 (EOL since 2008) |
| Total Lines | ~4,594 |
| Forms | 5 |
| Database | Microsoft Access (Agenda.mdb) |

> ⚠️ **Security Warning:** The TeG_Chat_cli project contains trojan/RAT functionality. See [Security Patterns](analysis/security-patterns.md) for details.

---

## Documentation Structure

### 🏗️ Architecture

- [System Overview](architecture/system-overview.md) — High-level architecture, technology stack, deployment model
- [Components](architecture/components.md) — All 5 forms with responsibilities and interactions
- [Dependencies](architecture/dependencies.md) — External (DAO, ADO, OCX) and internal dependencies with versions
- [Patterns](architecture/patterns.md) — RAD, event-driven, command pattern, anti-patterns

### 🔄 Behavior *(Early Access)*

- [Business Logic](behavior/business-logic.md) — CRUD operations, photo management, search, print, chat, trojan deployment
- [Workflows](behavior/workflows.md) — Contact creation, deletion, search, photo selection, printing, chat messaging
- [Decision Logic](behavior/decision-logic.md) — 20 decision points across all forms
- [Error Handling](behavior/error-handling.md) — Error suppression, GoTo-based handling, Data control errors

### 📊 Analysis

- [Code Metrics](analysis/code-metrics.md) — Line counts, control counts, procedure metrics, complexity ratings
- [Complexity Analysis](analysis/complexity-analysis.md) — Detailed complexity assessment of key procedures
- [Dependency Analysis](analysis/dependency-analysis.md) — Internal/external dependency mapping and health assessment
- [Security Patterns](analysis/security-patterns.md) — **CRITICAL:** Trojan, RAT, registry persistence, no auth/encryption
- [Tech Debt Analysis](analysis/tech-debt.md) — Cross-reference of all technical debt findings

### 📐 Diagrams

- [Structural Diagrams](diagrams/structural/component-diagrams.md) — Component, type, and package dependency diagrams
- [Behavioral Diagrams](diagrams/behavioral/sequence-diagrams.md) — CRUD sequences, search activity, Winsock state machine
- [Architecture Diagrams](diagrams/architecture/system-context.md) — System context, integration, data flow, security boundaries

### 📚 Reference

- [Program Structure](reference/program-structure.md) — Complete form inventory with controls and procedures
- [Interfaces](reference/interfaces.md) — Public methods, data binding interface, socket protocol
- [Data Models](reference/data-models.md) — Agenda table schema, data access patterns, search model
- [API Reference](reference/api-reference.md) — Internal APIs and Win32 declarations

### 🔧 Technical Debt

- [Technical Debt Report](technical-debt-report.md) — **Root-level executive summary with AWS recommendation**
- [Summary](technical-debt/summary.md) — Overview of all debt categories
- [Outdated Components](technical-debt/outdated-components.md) — VB6, DAO 3.51, Access/Jet, OCX controls
- [Maintenance Burden](technical-debt/maintenance-burden.md) — Code quality issues and effort assessment
- [Remediation Plan](technical-debt/remediation-plan.md) — Prioritized action items with migration paths

### 🚀 Migration

- [Component Order](migration/component-order.md) — Dependency-ordered migration sequence (2 tracks)
- [Test Specifications](migration/test-specifications.md) — 20+ functional test cases
- [Validation Criteria](migration/validation-criteria.md) — 33 validation criteria for migration success

### ⚙️ Specialized

- [Database Schema](specialized/database-schema.md) — Access MDB schema with SQL equivalent
- [Winsock Protocol](specialized/winsock-protocol.md) — TCP command protocol documentation
- [UI Components](specialized/ui-components.md) — ChameleonButton, data-bound controls, CommonDialog

---

## Key Findings

1. **🔴 Complete EOL Stack** — VB6, DAO 3.51, Access/Jet, and all OCX controls are end-of-life
2. **🔴 Embedded Malware** — TeG_Chat_cli contains trojan dropper, registry persistence, and RAT functionality
3. **🟡 Code Quality** — Pervasive error suppression, deeply nested conditionals, no architectural layers
4. **💡 Recommendation** — Complete rewrite in a modern language/framework; no applicable AWS-managed transformation exists for VB6
