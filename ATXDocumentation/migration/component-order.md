# Component Migration Order

## Overview

This document defines the recommended order for migrating components from VB6 to a modern platform, based on dependency analysis and risk assessment.

## Migration Tracks

The codebase should be migrated in **two separate tracks** due to fundamentally different concerns:

### Track A: Contact Manager (AgendaMDB) — Primary Track

| Phase | Component | Dependencies | Rationale |
|---|---|---|---|
| **A1** | Data Layer (Agenda.mdb schema + data) | None | Foundation: all other components depend on the data layer |
| **A2** | Data Access Layer (new) | A1 | Replace DAO 3.51 with modern ORM/data access; provides interface for business logic |
| **A3** | Business Logic (from frmAgenda) | A2 | Extract validation, CRUD operations, search logic into service layer |
| **A4** | Main UI (frmAgenda equivalent) | A2, A3 | Rebuild contact management UI using modern framework |
| **A5** | Search UI (from frmfind/inline search) | A2, A3, A4 | Integrate search into main UI (or create separate component) |
| **A6** | About Dialog (frmAbout) | None | Simple standalone component; migrate last |
| **A7** | Print/Export functionality | A3, A4 | Rebuild print preview and text export |

### Track B: Chat Functionality — Separate Track (⚠️ SECURITY REVIEW REQUIRED)

| Phase | Component | Dependencies | Rationale |
|---|---|---|---|
| **B0** | Security Audit | None | **MANDATORY FIRST STEP**: Review and remove all malware/trojan code |
| **B1** | Chat Protocol Design | B0 | Design proper protocol with authentication and encryption |
| **B2** | Chat Server | B1 | Build server with proper security controls |
| **B3** | Chat Client | B1, B2 | Build client connecting to secure server |

> ⚠️ **WARNING:** The existing chat/remote-control code (frmChatCliente.frm, Form1.frm) contains trojan/RAT functionality. Do NOT port this code. It must be completely rewritten with proper security.

## Dependency-Ordered Migration Graph

```
Track A (Contact Manager):

  A1: Agenda.mdb → Modern DB
       │
       ▼
  A2: Data Access Layer (ORM)
       │
       ▼
  A3: Business Logic (Services)
       │
       ├──────────┬──────────┐
       ▼          ▼          ▼
  A4: Main UI  A5: Search  A7: Print/Export
                             
  A6: About Dialog (independent)

Track B (Chat - if needed):

  B0: Security Audit
       │
       ▼
  B1: Protocol Design (with TLS + Auth)
       │
       ├──────────┐
       ▼          ▼
  B2: Server   B3: Client
```

## Cross-References

- [Test Specifications](test-specifications.md)
- [Validation Criteria](validation-criteria.md)
- [Remediation Plan](../technical-debt/remediation-plan.md)
- [Architecture Components](../architecture/components.md)
