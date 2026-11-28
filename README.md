# 🏫 School Management System (SMS)

A complete, structured **School Management System (SMS)** designed to streamline academic administration, student lifecycle tracking, faculty management, attendance monitoring, and school accounting.

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Core Modules](#-core-modules)
- [System Architecture & Models](#-system-architecture--models)
- [Role-Based Access Control (RBAC)](#-role-based-access-control-rbac)
- [Database Schema (ERD Highlights)](#-database-schema-erd-highlights)
- [Author](#-author)

---

## 🎯 Overview
Educational institutions handle complex daily operations across admissions, grading, timetables, and tuition billing. This project provides a scalable system analysis, database architecture, and modular workflow to digitize school operations and eliminate manual paperwork.

---

## 🧩 Core Modules
1. **Student Admissions & Records:** Registration, student profiles, guardian details, and class placement.
2. **Academic & Examination Management:** Subjects, class schedules, exam grading, GPA calculation, and report cards.
3. **Attendance Tracking:** Daily student and staff attendance logs with automated absence alerts.
4. **Faculty & HR Management:** Teacher profiles, subject assignments, and teaching workloads.
5. **Tuition & Financial Accounting:** Fee structures, installment tracking, invoices, and payment receipts.

---

## 🏗️ System Architecture & Models
* **Data Flow Diagrams (DFD - Level 0 & Level 1):** Models data movement between Students, Teachers, Administration, and the Central Database.
* **Entity Relationship Diagram (ERD):** Normalized relational database schema ensuring data integrity across academic years.
* **Modular Backend Structure:** Separated business logic for academic rules, attendance validation, and financial calculations.

---

## 🔐 Role-Based Access Control (RBAC)

| Role | Access Permissions |
| :--- | :--- |
| **System Admin** | Full system configuration, user management, academic year setup, and financial audits. |
| **School Principal** | Oversight of academic performance reports, faculty schedules, and student disciplinary records. |
| **Teacher** | Manage assigned classes, record daily attendance, and enter exam grades. |
| **Accountant** | Manage tuition fees, generate student invoices, and record payments. |
| **Student / Parent** | View class timetables, attendance records, exam results, and fee statements. |

---

## 🗄️ Database Schema (ERD Highlights)
* `Users` (`user_id`, `full_name`, `role_id`, `email`, `phone`, `status`)
* `Students` (`student_id`, `user_id`, `guardian_name`, `guardian_phone`, `admission_date`, `class_id`)
* `Classes` (`class_id`, `grade_level`, `section_name`, `academic_year`)
* `Subjects` (`subject_id`, `subject_name`, `class_id`, `teacher_id`)
* `Attendance` (`attendance_id`, `student_id`, `date`, `status`, `remarks`)
* `Grades` (`grade_id`, `student_id`, `subject_id`, `exam_type`, `score`, `max_score`)
* `Invoices` (`invoice_id`, `student_id`, `total_amount`, `paid_amount`, `due_date`, `payment_status`)

---

## 👨‍💻 Author
**Mohammed Saleh Al-Rawhani**  
*IT Specialist | Software Developer & Systems Analyst*  
- **GitHub:** [@msalrawhani](https://github.com/msalrawhani)  
- **Email:** msalrawhani@gmail.com
