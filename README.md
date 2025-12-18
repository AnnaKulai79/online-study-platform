# SQL Learning Management System (LMS) Analysis

This repository contains a comprehensive SQL project designed to manage and analyze data for an educational platform. It covers everything from **database schema design** and **data seeding** to **advanced analytical queries** including window functions and CTEs.

## 📌 Project Overview

The project simulates a real-world learning environment where students enroll in various courses, track their lesson progress, and receive grades. The primary goal is to extract meaningful insights about student performance, course popularity, and instructor workload.

### **Core Database Schema**

  * **`students`**: Personal details and registration dates.
  * **`instructors`**: Information about teachers and their fields of expertise.
  * **`courses`**: Catalog of subjects categorized by domain.
  * **`enrollments`**: Records linking students to their chosen courses.
  * **`progress`**: Granular data on every lesson, including scores and completion status.

-----

## 🛠️ Key Features & Solved Tasks

### **1. Data Retrieval & Filtering**

  * Filtering students based on specific registration timelines.
  * Identifying courses within specific niches like **Data Science**.

### **2. Aggregation & Metrics**

  * **Demographics:** Counting student distribution by city.
  * **Course Catalog:** Analyzing the volume of courses per category.
  * **Performance:** Calculating the average score for every course offered.

### **3. Relationship Analysis (JOINs)**

  * Mapping courses to their respective instructors.
  * Generating comprehensive student enrollment lists.
  * Measuring instructor reach by counting unique students per teacher.

### **4. Progress Analytics**

  * Calculating the GPA (Grade Point Average) for individual students.
  * **Completion Rates:** Computing the percentage of finished lessons for each course.
  * **Completion Audit:** Identifying students who have successfully finished 100% of their curriculum.

### **5. Advanced Analytics (Window Functions)**

  * **Ranking:** Determining student rank within each course based on their scores.
  * **Cumulative Tracking:** Calculating the running total of completed lessons per student.
  * **Market Leaders:** Using CTEs and `RANK()` to find the most popular course in every category.

-----

## 🚀 Getting Started

### **Prerequisites**

  * A SQL Database (PostgreSQL recommended).
  * Any SQL client (e.g., DBeaver, pgAdmin, or Datagrip).

### **Installation & Execution**

1.  **Schema Setup:** Run the `CREATE TABLE` scripts provided in the main SQL file.
2.  **Data Seeding:** Execute the `INSERT INTO` statements to populate the database with sample data.
3.  **Analysis:** Run the provided analytical queries to see the results.

-----

## 📊 Sample Query Highlight

To find the top-performing course in each category based on student count, we use a **Common Table Expression (CTE)**:

```sql
WITH top_course AS (
    SELECT c.category, c.course_name, 
        COUNT(e.student_id) AS count_student,
        RANK() OVER(PARTITION BY c.category ORDER BY COUNT(e.student_id) DESC) AS rank
    FROM courses c
    JOIN enrollments e USING(course_id)
    GROUP BY c.category, c.course_name
)
SELECT category, course_name, count_student
FROM top_course
WHERE rank = 1;
```

