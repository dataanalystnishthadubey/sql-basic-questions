# Beginner SQL Practice

This folder contains 30 beginner-level SQL practice questions. Add your answer to the matching `AnswerN.sql` file.

## Table Structure

### students

| Column | Data Type | Description |
|---|---|---|
| student_id | INTEGER | Primary key |
| first_name | VARCHAR(50) | Student first name |
| last_name | VARCHAR(50) | Student last name |
| date_of_birth | DATE | Student birth date |
| gender | VARCHAR(10) | Student gender |
| city | VARCHAR(50) | Student city |
| enrollment_date | DATE | Date the student enrolled |

### courses

| Column | Data Type | Description |
|---|---|---|
| course_id | INTEGER | Primary key |
| course_name | VARCHAR(100) | Course name |
| credits | INTEGER | Number of course credits |
| department | VARCHAR(50) | Course department |

### enrollments

| Column | Data Type | Description |
|---|---|---|
| enrollment_id | INTEGER | Primary key |
| student_id | INTEGER | Foreign key referencing `students.student_id` |
| course_id | INTEGER | Foreign key referencing `courses.course_id` |
| grade | DECIMAL(4,2) | Student grade |
| semester | VARCHAR(20) | Enrollment semester |

## Relationships

- A student can enroll in many courses.
- A course can have many students.
- `enrollments.student_id` references `students.student_id`.
- `enrollments.course_id` references `courses.course_id`.

## File Format

- `Question1.txt` contains practice question 1.
- `Answer1.sql` contains the answer area for question 1.

Continue the same pattern through `Question30.txt` and `Answer30.sql`.
