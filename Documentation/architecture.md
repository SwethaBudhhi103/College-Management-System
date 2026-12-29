# System Architecture – College Management System

## 1. Introduction

The College Management System is developed using the ServiceNow platform to manage college administrative activities through a centralized application.

The system organizes student, faculty, department, course, attendance, leave request and fee information.

## 2. Architecture Overview

The application follows a centralized architecture using the ServiceNow platform.

The architecture consists of the following layers:

1. **User Interface Layer:** Provides access to application modules and forms.
2. **Application Layer:** Handles college management operations through different modules.
3. **Data Layer:** Stores and manages information using ServiceNow tables.
4. **Automation Layer:** Handles automated processes such as leave request approval using Flow Designer.

## 3. Architecture Diagram

```text
             Users
      (Admin / College Staff)
                |
                v
       ServiceNow User Interface
                |
                v
       College Management System
                |
      -------------------------
      |           |           |
      v           v           v
   Student     Faculty    Department
   Management  Management Management
      |           |           |
      -------------------------
                |
      -------------------------
      |           |           |
      v           v           v
    Course     Attendance    Fee
   Management  Management Management
                |
                v
       Leave Request Management
                |
                v
          Flow Designer
       (Approval Process)
                |
                v
        ServiceNow Database
```

## 4. Application Modules

The system contains seven modules:

- Student Management
- Faculty Management
- Department Management
- Course Management
- Attendance Management
- Leave Request Management
- Fee Management

Each module provides functionality to manage its respective college records.

## 5. Database Architecture

The application uses seven ServiceNow tables to store information:

1. Student
2. Faculty
3. Department
4. Course
5. Attendance
6. Leave Request
7. Fee

These tables organize the information required for college administration. Reference fields are used where configured to connect related records.

## 6. Workflow Architecture

The Leave Request Management module uses ServiceNow Flow Designer for the approval process.

The general process is:

1. A leave request is created.
2. The request is submitted for approval.
3. The assigned approver reviews the request.
4. The request is approved or rejected.
5. The approval status is updated.

## 7. Technologies Used

- ServiceNow Platform
- ServiceNow Studio
- ServiceNow Tables
- Flow Designer
- Markdown

## 8. Conclusion

The College Management System provides a centralized platform for managing important college administrative activities. Its modular architecture helps organize college information and supports the leave request approval process.
