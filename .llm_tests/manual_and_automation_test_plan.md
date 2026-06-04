**Test Plan for Migrated Java Project**
=====================================

### Unit Test Inventory

| Class/Function | Description | Expected Result |
| --- | --- | --- |
| `AdminLoginServlet` | `doPost` method | Successful login for admin user |
| `AdminLoginServlet` | `doPost` method | Failed login for non-admin user |
| `AdminLogoutServlet` | `doGet` method | Successful logout for admin user |
| `Appointment` | Constructor | No errors thrown |
| `Appointment` | Setter methods | No errors thrown |

### Automated Test Plan

#### Integration/API Checks

* Verify that `AdminLoginServlet` and `AdminLogoutServlet` are properly integrated with the `User` entity.
* Verify that `Appointment` class is properly integrated with the database.

#### Regression Suite

* Run unit tests for all classes and methods.
* Run integration tests for `AdminLoginServlet` and `AdminLogoutServlet`.
* Run API tests for `Appointment` class.

### Manual Test Cases

#### Top User Flows

| Test Case | Steps | Expected Result |
| --- | --- | --- |
| Login as Admin | 1. Navigate to admin login page. 2. Enter admin credentials. 3. Click login button. | Successful login and access to admin page. |
| Login as Non-Admin | 1. Navigate to admin login page. 2. Enter non-admin credentials. 3. Click login button. | Failed login and error message displayed. |
| Logout as Admin | 1. Navigate to admin page. 2. Click logout button. | Successful logout and redirect to login page. |
| View Appointments | 1. Navigate to admin page. 2. Click on appointments link. | List of appointments displayed. |

### Version-Migration Focus

* Tests likely to break due to dependency/runtime version changes:
	+ `jakarta.servlet` package changes.
	+ `java.io` package changes.
	+ Database connection changes.
	+ `User` entity changes.

### Test Data

* Admin user credentials: `admin@gmail.com`/`admin`.
* Non-admin user credentials: `user@gmail.com`/`user`.
* Appointment data: `id` = 1, `userId` = 1, `fullName` = `John Doe`, `gender` = `Male`, `age` = `30`, `appointmentDate` = `2022-01-01`, `email` = `john.doe@gmail.com`, `phone` = `1234567890`, `diseases` = `None`, `doctorId` = 1, `address` = `123 Main St`, `status` = `Pending`.