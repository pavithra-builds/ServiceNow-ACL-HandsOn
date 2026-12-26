# Condition-Based ACL – Location Field

## 1. Business Requirement

A user should be able to edit the Location field only when the Department is IT.

## 2. Hands-on Configuration

**Table:** `u_test_employee`

**Field:** Location

**ACL Operation:** Write

**ACL Type:** Condition-Based

**Condition:**
- Department is IT

## 3. Test Scenarios

| User | Department | Expected Result |
|---|---|---|
| Ajay | IT | Location is editable |
| Chitra | HR | Location is not editable |

## 4. Testing

1. Open the Location field Write ACL.
2. Configure the condition: Department is IT.
3. Save the ACL.
4. Impersonate Ajay.
5. Open the Test Employee record and check Location.
6. Impersonate Chitra.
7. Open the Test Employee record and check Location.

## 5. Expected Output

- **IT Department:** User can edit Location.
- **HR Department:** User cannot edit Location.

## 6. Issue Faced

**Issue:** Condition-based ACL script was not working as expected.

**Status:** Pending troubleshooting.

## 7. Result

Practiced condition-based Write ACL configuration to restrict Location field editing based on Department.
