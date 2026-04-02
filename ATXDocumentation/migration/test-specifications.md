# Test Specifications

## Overview

These test specifications define the functional tests needed to validate a migrated version of the Contact Manager application (AgendaMDB).

---

## TS-01: Contact Creation (Add)

### TS-01.1: Successful Add with All Fields

**Precondition:** Application is open with at least one existing record.
**Steps:**
1. Click "Novo" (Add)
2. Fill in all fields: Nome, Sobrenome, Endereço, Bairro, CEP, Cidade, UF, Telefone, E-Mail
3. Verify record is created in the database
4. Verify Código is auto-incremented from the previous maximum

**Expected Result:** New record persisted with all fields and auto-generated Código.

### TS-01.2: Validation — Empty Required Fields

**Precondition:** Click "Novo" (Add) with one or more required fields empty.
**Steps (for each field 0-8):**
1. Leave the field empty
2. Click Add
3. Verify error message "Preencha o campo '[FieldName]'" is displayed

**Expected Result:** Error message shows the name of the first empty required field. Record is NOT created.

### TS-01.3: Validation — All Fields Empty

**Steps:**
1. Click "Novo" with all fields empty
2. Verify error for first field (Nome)

**Expected Result:** Error message for Nome field.

---

## TS-02: Contact Deletion (Delete)

### TS-02.1: Successful Delete

**Precondition:** Database has at least 2 records.
**Steps:**
1. Navigate to a record
2. Click "Excluir" (Delete)
3. Confirm deletion in dialog
4. Verify record is removed from database
5. Verify navigation moves to last record

**Expected Result:** Record deleted; view shows remaining records.

### TS-02.2: Delete — Last Record Protection

**Precondition:** Database has exactly 1 record.
**Steps:**
1. Click "Excluir"
2. Verify message "Não é possível excluir o último registro!"

**Expected Result:** Record is NOT deleted. Error message displayed.

### TS-02.3: Delete — Cancel Confirmation

**Steps:**
1. Navigate to a record, click "Excluir"
2. Click "No" in confirmation dialog
3. Verify record still exists

**Expected Result:** Record is unchanged.

---

## TS-03: Contact Update (Save)

### TS-03.1: Successful Update

**Steps:**
1. Navigate to an existing record
2. Modify one or more fields
3. Click "Salvar" (Save)
4. Navigate away and back
5. Verify changes are persisted

**Expected Result:** Modified fields retain new values after navigation.

---

## TS-04: Contact Search (Find)

### TS-04.1: Search by Name — Match Found

**Steps:**
1. Enter a known contact name in search field
2. Select "Nome" in field selector
3. Click "Localizar" (Find)
4. Verify the matching record is displayed

**Expected Result:** View navigates to the matching record.

### TS-04.2: Search — No Match

**Steps:**
1. Enter a non-existent value in search field
2. Click "Localizar"
3. Verify no navigation occurs (counter resets)

**Expected Result:** No record change; search counter resets.

### TS-04.3: Search by Each Field

**Steps (for each field: Nome, Sobrenome, Endereço, Bairro, CEP, Cidade, UF, Telefone, E-Mail):**
1. Select the field in dropdown
2. Enter a known value
3. Click "Localizar"
4. Verify correct record is found

**Expected Result:** Correct record displayed for each searchable field.

---

## TS-05: Photo Management

### TS-05.1: Select Photo

**Steps:**
1. Click "Escolher Foto"
2. Select an image file (BMP, JPG, or GIF)
3. Verify image displays in the photo area
4. Verify file path stored in Foto field
5. Navigate away and back; verify photo persists

**Expected Result:** Photo displays and path is saved.

### TS-05.2: Clear Photo

**Steps:**
1. Navigate to a record with a photo
2. Click "Sem Foto"
3. Verify image area is cleared
4. Verify Foto field shows "Sem foto"

**Expected Result:** Photo is removed from display; field updated.

### TS-05.3: Photo Display on Navigation

**Steps:**
1. Set photos for 2+ records
2. Navigate between records
3. Verify correct photo displays for each record

**Expected Result:** Each record shows its associated photo.

---

## TS-06: Print / Export

### TS-06.1: Print Preview

**Steps:**
1. Navigate to a record
2. Verify print preview area shows formatted contact data
3. Verify all fields are present in preview

**Expected Result:** Preview shows all current record fields.

### TS-06.2: Text Export

**Steps:**
1. Click "Salvar Texto Atual"
2. Choose save location and filename
3. Verify file is created with correct content

**Expected Result:** Text file contains formatted contact data.

---

## TS-07: Data Integrity

### TS-07.1: All Records Accessible

**Steps:**
1. Navigate through all records using Data control
2. Verify each record displays correctly

**Expected Result:** All records from database are accessible and display properly.

### TS-07.2: Uppercase Conversion

**Steps:**
1. Type lowercase text in any contact field
2. Verify text is converted to uppercase

**Expected Result:** All input is automatically uppercased.

## Cross-References

- [Validation Criteria](validation-criteria.md)
- [Component Order](component-order.md)
- [Business Logic](../behavior/business-logic.md)
