# Validation Criteria

## Overview

This document defines the criteria for validating a successful migration of the Contact Manager application from VB6 to a modern platform.

## Functional Validation

### Data Layer Validation

| # | Criterion | Method |
|---|---|---|
| V-01 | All existing records from Agenda.mdb are accessible in the new database | Query all records; compare count and content |
| V-02 | All 11 fields are preserved: Código, Nome, Sobrenome, Endereço, Bairro, CEP, Cidade, UF, Telefone, E-Mail, Foto | Compare field-by-field with original data |
| V-03 | Código field values are unique and correctly assigned | Verify uniqueness constraint |
| V-04 | Photo file paths are preserved and resolve to valid files | Check each Foto field value |

### CRUD Operations Validation

| # | Criterion | Method |
|---|---|---|
| V-05 | New contacts can be created with all required fields | Execute TS-01.1 |
| V-06 | Field validation prevents empty required fields | Execute TS-01.2 for each field |
| V-07 | Contacts can be deleted with confirmation | Execute TS-02.1 |
| V-08 | Last record cannot be deleted | Execute TS-02.2 |
| V-09 | Contact updates are persisted correctly | Execute TS-03.1 |
| V-10 | Código auto-increments on new record creation | Verify next Código = max(existing) + 1 |

### Search Validation

| # | Criterion | Method |
|---|---|---|
| V-11 | Search by any field returns correct matching records | Execute TS-04.1 and TS-04.3 |
| V-12 | Search for non-existent values returns no results gracefully | Execute TS-04.2 |
| V-13 | Repeated searches cycle through matching records (FindNext behavior) | Search for a value with multiple matches; verify cycling |

### Photo Validation

| # | Criterion | Method |
|---|---|---|
| V-14 | Photos can be selected and displayed | Execute TS-05.1 |
| V-15 | Photos can be cleared | Execute TS-05.2 |
| V-16 | Photos update correctly on record navigation | Execute TS-05.3 |
| V-17 | Supported formats: BMP, JPG, GIF (at minimum) | Test with each format |

### Print/Export Validation

| # | Criterion | Method |
|---|---|---|
| V-18 | Print preview shows all current record fields | Execute TS-06.1 |
| V-19 | Text export creates valid file with correct content | Execute TS-06.2 |

### UI Behavior Validation

| # | Criterion | Method |
|---|---|---|
| V-20 | Text input is converted to uppercase | Execute TS-07.2 |
| V-21 | Delete button is disabled when no valid record exists | Verify on empty/new record |
| V-22 | Exit confirmation dialog works | Test exit with Yes and No responses |
| V-23 | Record counter updates on navigation | Navigate records; verify count display |

## Non-Functional Validation

| # | Criterion | Target |
|---|---|---|
| V-24 | Application runs on modern operating systems (Windows 10/11, or cross-platform) | Deploy and test on target OS |
| V-25 | No dependency on VB6 runtime or legacy OCX controls | Verify no COM/OCX registration required |
| V-26 | No dependency on Microsoft Access / Jet Engine | Verify new database engine is used |
| V-27 | Application starts without errors | Clean install and launch |
| V-28 | Database operations complete without silent failures | Verify proper error handling (no error suppression) |

## Security Validation (Critical)

| # | Criterion | Target |
|---|---|---|
| V-29 | No malware/trojan code is present in migrated application | Code review of all network-related code |
| V-30 | No registry modification code exists | Search for registry write operations |
| V-31 | No file write operations to system directories | Search for system path references |
| V-32 | If networking is included: authentication is required | Verify auth mechanism |
| V-33 | If networking is included: encryption (TLS) is used | Verify encrypted communication |

## Acceptance Criteria

The migration is considered **successful** when:
1. **All functional validation criteria (V-01 through V-23) pass**
2. **All non-functional criteria (V-24 through V-28) pass**
3. **All security criteria (V-29 through V-33) pass**
4. **No data loss** — all original records are preserved and accessible
5. **Feature parity** — all original contact management features are functional

## Cross-References

- [Test Specifications](test-specifications.md)
- [Component Order](component-order.md)
- [Business Logic](../behavior/business-logic.md)
- [Data Models](../reference/data-models.md)
