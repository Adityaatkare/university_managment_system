# College Management System

## Introduction

The College Management System is a basic database management system created using MySQL.

The purpose of this project is to store and manage information about students, departments, faculty members, courses, and student enrollments.

This project demonstrates the basic concepts of DBMS such as:

- Database creation
- Table creation
- Primary Keys
- Foreign Keys
- Relationships between tables
- Inserting data
- Selecting data
- Updating data
- Joining tables
- Basic aggregate functions


## Technologies Used

- MySQL
- MySQL Workbench
- SQL


## Database Name

college_management


## Tables

The database contains five tables:

### 1. Department

Stores information about the different departments in the college.

Columns:

- department_id
- department_name
- hod_name


### 2. Student

Stores information about students.

Columns:

- student_id
- student_name
- age
- gender
- email
- department_id


### 3. Faculty

Stores information about faculty members.

Columns:

- faculty_id
- faculty_name
- email
- department_id


### 4. Course

Stores information about courses offered by the college.

Columns:

- course_id
- course_name
- credits
- department_id
- faculty_id


### 5. Enrollment

Stores information about students enrolled in different courses.

Columns:

- enrollment_id
- student_id
- course_id
- enrollment_date
- grade


## Relationships

The database uses foreign keys to connect the tables.

### Department and Student

One department can have many students.

`student.department_id` references `department.department_id`.


### Department and Faculty

One department can have many faculty members.

`faculty.department_id` references `department.department_id`.


### Department and Course

A department can offer multiple courses.

`course.department_id` references `department.department_id`.


### Faculty and Course

A faculty member can teach courses.

`course.faculty_id` references `faculty.faculty_id`.


### Student and Course

Students can enroll in multiple courses, and courses can have multiple students.

The `enrollment` table is used to connect students and courses.


## Features

The database can be used to:

1. Store department information.
2. Store student information.
3. Store faculty information.
4. Store course information.
5. Record student enrollments.
6. Store grades.
7. Find students belonging to a department.
8. Find courses taught by faculty members.
9. Display student course information.
10. Count students and courses.


## SQL Concepts Used

The project demonstrates the following SQL concepts:

- CREATE DATABASE
- USE
- CREATE TABLE
- INSERT INTO
- SELECT
- WHERE
- UPDATE
- DELETE
- JOIN
- LEFT JOIN
- COUNT
- GROUP BY
- PRIMARY KEY
- FOREIGN KEY


## How to Run

1. Open MySQL Workbench.
2. Open the `college_management.sql` file.
3. Run the complete SQL script.
4. The database `college_management` will be created.
5. The tables and sample data will be inserted automatically.
6. Run the queries at the end of the file to view the results.


## Sample Operations

### Display all students

```sql
SELECT * FROM student;
