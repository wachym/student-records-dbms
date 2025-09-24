# student-records-dbms
Student Records Database Management System

## Overview
This project is a relational Database Management System (DBMS) designed using MySQL.  
It models a Student Records Management System with realistic entities and relationships, including:

- Students
- Student Profiles
- Departments
- Professors
- Courses
- Enrollments

The database demonstrates:
- One-to-One (Student → Student Profile)  
- One-to-Many (Department → Students, Department → Professors)  
- Many-to-Many (Students ↔ Courses via Enrollments)  

## Features
- Add, update, and delete student records
- Track student profiles including contact and academic information
- Manage departments and professors
- Enroll students in multiple courses
- Generate reports for students, courses, and enrollments

## ER Diagram
The database follows this structure:  

Student --1:1--> StudentProfile
Department --1:N--> Student
Department --1:N--> Professor
Student --M:N--> Course (via Enrollment)

## Installation
1. Clone the repository:  
   ```bash
   git clone https://github.com/your-username/student-records-dbms.git
2. Open MySQL and create the database:
   CREATE DATABASE student_records;
USE student_records;
3. Import the SQL schema file:
   SOURCE path/to/student_records_schema.sql;
Usage

Add new students, professors, and courses

Assign students to courses

Query the database to retrieve student grades, department info, or course enrollments

Sample Queries

1. Get all students in a department
SELECT * FROM Student WHERE department_id = 1;
2. List courses for a student:
SELECT c.course_name 
FROM Course c
JOIN Enrollment e ON c.course_id = e.course_id
WHERE e.student_id = 101;
3. Count students per department
   SELECT department_id, COUNT(*) AS student_count
FROM Student
GROUP BY department_id;
Contributions

Contributions are welcome. Fork the repository, make changes, and submit a pull request.

