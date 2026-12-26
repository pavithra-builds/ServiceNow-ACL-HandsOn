# Access Control List (ACL) – ServiceNow

## 1. Overview

ACL (Access Control List) controls who can access records and fields in ServiceNow.

**Types of ACL Operations:**
- Read – Allows users to view records or fields.
- Write – Allows users to modify records or fields.
- Create – Allows users to create records.
- Delete – Allows users to delete records.

## 2. Hands-on: Role-Based Read ACL

### Business Requirement

Only HR Managers should be able to view the Salary field in the Test Employee table.

### 3. Table Creation

**Custom Table:** `u_test_employee`

**Fields Created:**
- Employee Name
- Department
- Location
- Salary
- Active

### 4. User and Role Creation

**Test Users:**
1. Ajay
2. Chitra

**Custom Role:**
- `u_hr_manager`

**Common Table Role:**
- `u_test_employee_user`

### 5. ACL Configuration

Created a role-based Read ACL for the Salary field.

**Configuration:**
- Type: Record
- Operation: Read
- Table: Test Employee
- Field: Salary
- Required Role: `u_hr_manager`

**Purpose:** Only users with the HR Manager role can read the Salary field.

### 6. Test Scenarios

| User | Table Role | HR Manager Role | Expected Result |
|---|---|---|---|
| Ajay | Yes | Yes | Salary visible |
| Chitra | Yes | No | Table visible, Salary restricted |

### 7. Impersonation Testing

1. Open the user account.
2. Select Impersonate User.
3. Impersonate Ajay and verify Salary visibility.
4. Impersonate Chitra and verify Salary restriction.

### 8. Issue Faced and Solution

**Issue:** Test Employee module was not visible when impersonating the test users.

**Reason:** The module was linked to the wrong Application Menu (Basic Auth Restriction).

**Solution:**
- Open the Test Employee module.
- Associate it with the correct Test Employee Application Menu.
- Save the changes.
- Impersonate the users again and verify access.

### 9. What is a Module?

A Module controls how users navigate to a particular table, list, or application page in ServiceNow.

### 10. Hands-on Summary

| Topic | Practical Work |
|---|---|
| Custom Table | Created Test Employee table |
| Fields | Created Employee Name, Department, Location, Salary and Active |
| User Creation | Created Ajay and Chitra |
| Role Creation | Created HR Manager role |
| ACL Configuration | Created role-based Read ACL |
| Impersonation | Tested access using both users |
| Troubleshooting | Fixed incorrect Application Menu mapping |

### 11. Result

Successfully practiced role-based Read ACL configuration and tested field-level access using user impersonation in ServiceNow.
