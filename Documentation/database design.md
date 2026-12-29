
# College Management System - Database Design

## 1. Introduction

The College Management System uses ServiceNow tables to store, organize and manage college information.

Each module has a corresponding table to maintain its records. The database is designed to manage student, faculty, department, course, attendance, leave request and fee information in a structured manner.

## 2. Tables Used

The application consists of seven main ServiceNow tables.

### 2.1 Student Table

The Student table stores student personal and academic information.

It maintains details such as:
- Student Name
- Roll Number
- Contact Information
- Department
- Other student-related details

### 2.2 Faculty Table

The Faculty table stores faculty information and department details.

It maintains details such as:
- Faculty Name
- Faculty ID
- Contact Information
- Department
- Other faculty-related details

### 2.3 Department Table

The Department table stores information about the different departments available in the college.

It maintains details such as:
- Department Name
- Department ID
- Department Description

### 2.4 Course Table

The Course table stores information about the courses offered by the college.

It maintains details such as:
- Course Name
- Course ID
- Department
- Course Description

### 2.5 Attendance Table

The Attendance table maintains student attendance records.

It stores details such as:
- Student Information
- Attendance Date
- Attendance Status
- Other attendance-related details

### 2.6 Leave Request Table

The Leave Request table stores student leave applications and their approval information.

It maintains details such as:
- Student Information
- Leave Type
- Leave Start Date
- Leave End Date
- Leave Reason
- Approval Status
- Approval Comments

This module supports the leave request approval process.

### 2.7 Fee Table

The Fee table stores student fee information and payment-related records.

It maintains details such as:
- Student Information
- Fee Amount
- Payment Date
- Payment Status
- Other fee-related details

## 3. Table Relationships

The College Management System maintains relationships between tables using reference fields in ServiceNow.

The main relationships are explained below:

### 3.1 Student and Department Relationship

Student records are associated with Department records to identify the department in which each student belongs.

### 3.2 Faculty and Department Relationship

Faculty records can be associated with Department records to identify the department in which faculty members work.

### 3.3 Course and Department Relationship

Course records are associated with Department records to identify the department offering each course.

### 3.4 Student and Attendance Relationship

Attendance records are associated with Student records to maintain individual student attendance information.

### 3.5 Student and Leave Request Relationship

Leave Request records are associated with Student records to identify the student submitting each leave application.

### 3.6 Student and Fee Relationship

Fee records are associated with Student records to maintain individual student fee information.

## 4. Database Management

The ServiceNow platform provides tables, forms and list views to manage application records.

The tables are used to store information, while forms allow users to create and update records.

List views help users view and manage the available records.

Reference fields help establish relationships between different tables and maintain organized information.

## 5. Data Organization

The application organizes college information into separate tables based on the functionality of each module.

Student, Faculty, Department and Course tables maintain academic and administrative information.

Attendance, Leave Request and Fee tables maintain student-related operational records.

This structure helps organize information and makes record management easier.

## 6. Conclusion

The database design of the College Management System provides a structured way to store and manage college information using ServiceNow tables.

The seven tables help maintain student, faculty, department, course, attendance, leave request and fee records.

The relationships between tables help connect related information and support centralized college record management.
