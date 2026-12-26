# Allow If and Deny Unless ACL – ServiceNow

## 1. Business Requirement

HR Managers can edit the Salary field, but ONLY for Active employees.

## 2. ACL Configuration

**Table:** `u_test_employee`

**Field:** Salary

**Operation:** Write

### ACL 1: Allow If

- ACL Type: Allow If
- Field: Salary
- Operation: Write
- Required Role: `u_salary_editor`

**Purpose:** Allows users with the Salary Editor role to edit Salary.

### ACL 2: Deny Unless

- ACL Type: Deny Unless
- Field: Salary
- Operation: Write
- Condition: Active is True

**Purpose:** Allows editing only when the employee's Active field is True.

## 3. Testing

| User | Role | Active | Expected Result |
|---|---|---|---|
| Ajay | u_salary_editor | True | Salary Editable |
| Ajay | u_salary_editor | False | Salary Not Editable |
| Chitra | No salary editor role | True | Salary Not Editable |

## 4. Hands-on Steps

1. Open Access Control (ACL).
2. Create the Salary Write Allow If ACL.
3. Add the `u_salary_editor` role.
4. Create another Salary Write Deny Unless ACL.
5. Set the condition: Active is True.
6. Save both ACL rules.
7. Impersonate Ajay.
8. Test Salary editing for Active and Inactive employee records.
9. Verify that editing is restricted for Inactive employees.

## 5. Important Observation

- Allow If checks whether the user has the required permission.
- Deny Unless checks whether the required condition is satisfied.
- If Active is False, the Deny Unless condition fails and Salary editing is denied.

**Note:** Active refers to the Active field in the Test Employee table.

## 6. Expected Output

- Active employee + Salary Editor role = Can edit Salary.
- Inactive employee + Salary Editor role = Cannot edit Salary.
- User without Salary Editor role = Cannot edit Salary.

## 7. Result

Successfully practiced combining Allow If and Deny Unless ACL rules to restrict Salary editing based on user role and employee Active status.
