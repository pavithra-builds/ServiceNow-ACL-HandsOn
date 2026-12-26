# Create and Delete ACL – ServiceNow

## 1. Business Requirement

Only HR Managers can create new Employee records in the Test Employee table.

## 2. Hands-on: Create ACL

### ACL Configuration

- Table: `u_test_employee`
- Type: Record
- Operation: Create
- Decision Type: Allow If
- Required Role: `u_hr_manager`
- Description: Only HR Managers can create Employee records.

### Hands-on Steps

1. Navigate to Access Control (ACL).
2. Click New.
3. Select Type: Record.
4. Select Operation: Create.
5. Select Decision Type: Allow If.
6. Select Table: Test Employee.
7. Add the required role: `u_hr_manager`.
8. Enter the description.
9. Click Submit.

## 3. Testing

1. Impersonate Ajay.
2. Ajay has the `u_hr_manager` role.
3. Open the Test Employee table.
4. Click New.
5. Create a new Employee record.
6. Verify that Ajay can create the record.

### Expected Output

- Ajay (HR Manager): Can create Employee records.
- User without HR Manager role: Cannot create Employee records.

## 4. Issue Faced

**Issue:** An existing ACL rule was also allowing users to create records.

**Action:** Debugged and checked the ACL rules to identify the access permission issue.

## 5. Hands-on: Delete ACL

### Business Requirement

Only HR Managers should be allowed to delete Employee records.

**Configuration to Practice:**
- Table: `u_test_employee`
- Type: Record
- Operation: Delete
- Required Role: `u_hr_manager`

## 6. Hands-on Summary

| ACL Operation | Business Requirement |
|---|---|
| Create | Only HR Managers can create Employee records |
| Delete | Only HR Managers can delete Employee records |

## 7. Result

Practiced Create ACL configuration using role-based access and investigated existing ACL rules affecting record creation.
