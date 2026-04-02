# Database Schema — Agenda.mdb

## Overview

The application uses a Microsoft Access database (`Agenda.mdb`) containing a single table named `Agenda`. The schema is inferred from the data-bound controls in `frmAgendaMDB.frm`.

## Table: Agenda

| Column | Inferred Type | Max Length | Nullable | DataField Binding | Notes |
|---|---|---|---|---|---|
| Código | AutoNumber/Text | 50 | No | txtFields(10), Label4 | Primary key; auto-incremented by app code |
| Nome | Text | 50 | No* | txtFields(0) | First name |
| Sobrenome | Text | 50 | No* | txtFields(1) | Last name |
| Endereço | Text | 50 | No* | txtFields(2) | Address |
| Bairro | Text | 50 | No* | txtFields(3) | Neighborhood |
| CEP | Text | 50 | No* | txtFields(4) | Postal code |
| Cidade | Text | 50 | No* | txtFields(5) | City |
| UF | Text | 50 | No* | txtFields(6) | State (2-letter code) |
| Telefone | Text | 50 | No* | txtFields(7) | Phone number |
| E-Mail | Text | 50 | No* | txtFields(8) | Email address |
| Foto | Text | — | Yes | txtFields(9) | File path to photo image |

> \* Required by application-level validation in `cmdAdd_Click()`, not enforced at database level.

## Equivalent SQL Schema

```sql
CREATE TABLE Agenda (
    Codigo    INTEGER PRIMARY KEY,
    Nome      VARCHAR(50) NOT NULL,
    Sobrenome VARCHAR(50) NOT NULL,
    Endereco  VARCHAR(50) NOT NULL,
    Bairro    VARCHAR(50) NOT NULL,
    CEP       VARCHAR(50) NOT NULL,
    Cidade    VARCHAR(50) NOT NULL,
    UF        VARCHAR(50) NOT NULL,
    Telefone  VARCHAR(50) NOT NULL,
    Email     VARCHAR(50) NOT NULL,
    Foto      VARCHAR(255)
);
```

## Access Method

- **Connection:** VB6 Data Control (`Data1`) with `Connect = "Access"`
- **Engine:** DAO 3.51 / Jet Engine
- **RecordsetType:** Dynaset (type 1)
- **RecordSource:** `"Agenda"` (table name)
- **Path Resolution:** `C:\Agenda\Agenda.mdb` (primary) or local `Agenda.mdb` (fallback)

## Indexes

No indexes are explicitly defined in the code. The Access auto-number field (Código) would typically have a primary key index.

## Cross-References

- [Data Models Reference](../reference/data-models.md)
- [Architecture Dependencies](../architecture/dependencies.md)
