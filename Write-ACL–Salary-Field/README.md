# Write ACL – Salary Field

## 1. Business Requirement

Only authorized HR users should be able to edit the Salary field in the Test Employee table.

## 2. Hands-on Steps

1. Open the `u_test_employee` table.
2. Navigate to Access Control (ACL).
3. Create a new ACL for the Salary field.
4. Select Operation: **Write**.
5. Configure the required role: `u_salary_editor`.
6. Save the ACL.
7. Open the Ajay user account.
8. Assign the `u_salary_editor` role to Ajay.
9. Do not assign this role to Chitra.

## 3. Test Scenarios

| User | Role | Expected Result |
|---|---|---|
| Ajay | u_salary_editor | Can edit Salary |
| Chitra | No salary editor role | Cannot edit Salary |

## 4. Testing

1. Impersonate Ajay.
2. Open a Test Employee record.
3. Verify that the Salary field can be edited.
4. Impersonate Chitra.
5. Open the same record.
6. Verify that the Salary field cannot be edited.

## 5. Expected Output

- **Ajay:** Salary field is editable.
- **Chitra:** Salary field is read-only.

## 6. Result

Successfully configured a role-based Write ACL to restrict Salary field editing to authorized users.
