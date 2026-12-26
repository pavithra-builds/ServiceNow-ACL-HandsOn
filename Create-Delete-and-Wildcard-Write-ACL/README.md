# Create, Delete and Wildcard Write ACL – ServiceNow

## 1. Hands-on: Create ACL

### Business Requirement
Only HR Managers can create new Employee records.

**Configuration:**
- Table: `u_test_employee`
- Type: Record
- Operation: Create
- Decision Type: Allow If
- Required Role: `u_hr_manager`

**Testing:**
1. Impersonate Ajay.
2. Ajay has the `u_hr_manager` role.
3. Open Test Employees.
4. Click New and create an Employee record.

**Expected Output:**
- HR Manager: Can create Employee records.
- Other users: Cannot create Employee records.

## 2. Hands-on: Delete ACL

### Business Requirement
Only HR Managers can delete Employee records.

**Configuration:**
- Table: `u_test_employee`
- Type: Record
- Operation: Delete
- Required Role: `u_hr_manager`

**Testing:**
1. Impersonate Ajay.
2. Open an Employee record.
3. Verify that Ajay can delete the record.
4. Test with a user without the HR Manager role.

**Expected Output:**
- HR Manager: Can delete Employee records.
- Other users: Cannot delete Employee records.

**Issue Faced:** Same ACL permission issue occurred because another existing ACL rule was allowing access.

## 3. Hands-on: Wildcard Write ACL

### Business Requirement
Only HR Managers can write to all fields in Employee records.

**Configuration:**
- Table: `u_test_employee`
- Field: `*` (Wildcard)
- Operation: Write
- Required Role: `u_hr_manager`

**Purpose:** Restrict editing of all fields in Employee records to HR Managers.

**Testing:**
1. Impersonate Ajay.
2. Open a Test Employee record.
3. Verify that Ajay can edit the fields.
4. Test with a user without the HR Manager role.

**Expected Output:**
- HR Manager: Can edit Employee record fields.
- Other users: Cannot edit Employee record fields.

## 4. Hands-on Summary

| ACL Operation | Business Requirement |
|---|---|
| Create | Only HR Managers can create Employee records |
| Delete | Only HR Managers can delete Employee records |
| Wildcard Write | Only HR Managers can edit all Employee fields |

## 5. Result

Practiced Create, Delete and Wildcard Write ACL configurations using role-based access control in ServiceNow.
