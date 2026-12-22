# Beginner SQL Practice

This folder contains 30 beginner-level SQL practice questions based on a
three-table student database. Add your answer to the matching `AnswerN.sql`
file.

## Database Schema

### Entity Relationship Overview

```text
students 1 -------- * enrollments * -------- 1 courses
```

### students

| Column | Data Type | Description |
|---|---|---|
| `student_id` | `INTEGER` | Primary key |
| `first_name` | `VARCHAR(50)` | Student first name |
| `last_name` | `VARCHAR(50)` | Student last name |
| `date_of_birth` | `DATE` | Student birth date |
| `gender` | `VARCHAR(10)` | Student gender |
| `city` | `VARCHAR(50)` | Student city |
| `enrollment_date` | `DATE` | Date the student enrolled |

### courses

| Column | Data Type | Description |
|---|---|---|
| `course_id` | `INTEGER` | Primary key |
| `course_name` | `VARCHAR(100)` | Course name |
| `credits` | `INTEGER` | Number of course credits |
| `department` | `VARCHAR(50)` | Course department |

### enrollments

| Column | Data Type | Description |
|---|---|---|
| `enrollment_id` | `INTEGER` | Primary key |
| `student_id` | `INTEGER` | Foreign key referencing `students.student_id` |
| `course_id` | `INTEGER` | Foreign key referencing `courses.course_id` |
| `grade` | `DECIMAL(4,2)` | Student grade |
| `semester` | `VARCHAR(20)` | Enrollment semester |

## Relationships

- A student can enroll in many courses.
- A course can have many students.
- `enrollments.student_id` references `students.student_id`.
- `enrollments.course_id` references `courses.course_id`.

## Schema and Demo Data

Run this SQL in MySQL, PostgreSQL, or SQL Server to create the tables and
load a small demo dataset. Adjust the syntax only if your database engine
requires a specific variation.

```sql
CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    date_of_birth DATE,
    gender VARCHAR(10),
    city VARCHAR(50),
    enrollment_date DATE
);

CREATE TABLE courses (
    course_id INTEGER PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL,
    credits INTEGER NOT NULL,
    department VARCHAR(50) NOT NULL
);

CREATE TABLE enrollments (
    enrollment_id INTEGER PRIMARY KEY,
    student_id INTEGER NOT NULL,
    course_id INTEGER NOT NULL,
    grade DECIMAL(4,2),
    semester VARCHAR(20),
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);

INSERT INTO students
(student_id, first_name, last_name, date_of_birth, gender, city, enrollment_date)
VALUES
(1, 'Aarav', 'Sharma', '2003-05-14', 'Male', 'Delhi', '2023-07-10'),
(2, 'Aditi', 'Patel', '2002-11-22', 'Female', 'Mumbai', '2022-07-12'),
(3, 'Rohan', 'Mehta', '2001-08-09', 'Male', 'Pune', '2021-07-15'),
(4, 'Sneha', 'Iyer', '2004-02-18', 'Female', 'Chennai', '2023-07-10'),
(5, 'Arjun', 'Singh', '2003-09-30', 'Male', 'Delhi', '2022-07-12'),
(6, 'Neha', 'Gupta', '2002-04-12', 'Female', 'Mumbai', '2021-07-15'),
(7, 'Kabir', 'Khan', '2001-12-05', 'Male', 'Hyderabad', '2020-07-13'),
(8, 'Pooja', 'Nair', '2004-06-25', 'Female', 'Kochi', '2023-07-10'),
(9, 'Vivaan', 'Joshi', '2003-01-17', 'Male', 'Delhi', '2022-07-12'),
(10, 'Ananya', 'Verma', '2002-07-08', 'Female', 'Bangalore', '2021-07-15');

INSERT INTO courses
(course_id, course_name, credits, department)
VALUES
(101, 'Introduction to Programming', 3, 'Computer Science'),
(102, 'Database Management Systems', 4, 'Computer Science'),
(103, 'Data Structures', 4, 'Computer Science'),
(104, 'Calculus I', 3, 'Mathematics'),
(105, 'Linear Algebra', 3, 'Mathematics'),
(106, 'Physics Fundamentals', 4, 'Science'),
(107, 'Organic Chemistry', 4, 'Science'),
(108, 'English Communication', 2, 'Humanities');

INSERT INTO enrollments
(enrollment_id, student_id, course_id, grade, semester)
VALUES
(1, 1, 101, 88.50, 'Fall 2024'),
(2, 1, 102, 91.00, 'Spring 2024'),
(3, 2, 101, 76.25, 'Fall 2024'),
(4, 2, 104, 84.00, 'Spring 2024'),
(5, 3, 102, 92.75, 'Fall 2024'),
(6, 3, 103, 55.50, 'Spring 2024'),
(7, 4, 106, 72.00, 'Fall 2024'),
(8, 5, 101, 58.25, 'Spring 2024'),
(9, 5, 105, 87.50, 'Fall 2024'),
(10, 6, 104, 79.00, 'Spring 2024'),
(11, 7, 103, 95.00, 'Fall 2024'),
(12, 8, 107, 69.50, 'Spring 2024'),
(13, 9, 102, 83.25, 'Fall 2024'),
(14, 10, 108, 90.00, 'Spring 2024');
```

## Demo Data

### students

| student_id | first_name | last_name | date_of_birth | gender | city | enrollment_date |
|---:|---|---|---|---|---|---|
| 1 | Aarav | Sharma | 2003-05-14 | Male | Delhi | 2023-07-10 |
| 2 | Aditi | Patel | 2002-11-22 | Female | Mumbai | 2022-07-12 |
| 3 | Rohan | Mehta | 2001-08-09 | Male | Pune | 2021-07-15 |
| 4 | Sneha | Iyer | 2004-02-18 | Female | Chennai | 2023-07-10 |
| 5 | Arjun | Singh | 2003-09-30 | Male | Delhi | 2022-07-12 |
| 6 | Neha | Gupta | 2002-04-12 | Female | Mumbai | 2021-07-15 |
| 7 | Kabir | Khan | 2001-12-05 | Male | Hyderabad | 2020-07-13 |
| 8 | Pooja | Nair | 2004-06-25 | Female | Kochi | 2023-07-10 |
| 9 | Vivaan | Joshi | 2003-01-17 | Male | Delhi | 2022-07-12 |
| 10 | Ananya | Verma | 2002-07-08 | Female | Bangalore | 2021-07-15 |

### courses

| course_id | course_name | credits | department |
|---:|---|---:|---|
| 101 | Introduction to Programming | 3 | Computer Science |
| 102 | Database Management Systems | 4 | Computer Science |
| 103 | Data Structures | 4 | Computer Science |
| 104 | Calculus I | 3 | Mathematics |
| 105 | Linear Algebra | 3 | Mathematics |
| 106 | Physics Fundamentals | 4 | Science |
| 107 | Organic Chemistry | 4 | Science |
| 108 | English Communication | 2 | Humanities |

### enrollments

| enrollment_id | student_id | course_id | grade | semester |
|---:|---:|---:|---:|---|
| 1 | 1 | 101 | 88.50 | Fall 2024 |
| 2 | 1 | 102 | 91.00 | Spring 2024 |
| 3 | 2 | 101 | 76.25 | Fall 2024 |
| 4 | 2 | 104 | 84.00 | Spring 2024 |
| 5 | 3 | 102 | 92.75 | Fall 2024 |
| 6 | 3 | 103 | 55.50 | Spring 2024 |
| 7 | 4 | 106 | 72.00 | Fall 2024 |
| 8 | 5 | 101 | 58.25 | Spring 2024 |
| 9 | 5 | 105 | 87.50 | Fall 2024 |
| 10 | 6 | 104 | 79.00 | Spring 2024 |
| 11 | 7 | 103 | 95.00 | Fall 2024 |
| 12 | 8 | 107 | 69.50 | Spring 2024 |
| 13 | 9 | 102 | 83.25 | Fall 2024 |
| 14 | 10 | 108 | 90.00 | Spring 2024 |

Example: enrollment 1 links student 1 (Aarav Sharma) to course 101
(Introduction to Programming) with a grade of 88.50.

## File Format

- `Question1.txt` contains practice question 1.
- `Answer1.sql` contains the answer area for question 1.

Continue the same pattern through `Question30.txt` and `Answer30.sql`.
