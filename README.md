# Samatar Portal System

A comprehensive student grade management portal and lookup system.

## Sections

### 1. Student Section (`/student`)
- Students can look up their marks using their unique **Student ID**.
- Displays marks for Assessment 1, Assessment 2, Attendance, Midterm, and Final Exam.
- Provides an option to download the grade report as a **PDF**.

### 2. Admin Section (`/admin`)
- Secure management area for academic staff.
- **Admin Password:** `SamatarExamoffice#12`
- Features:
  - Add new student records.
  - Update existing student information and grades.
  - Delete student records.
  - Add optional notes for the Final Exam (e.g., to explain why a grade is ignored).

## Technical Details
- **Framework:** Next.js (App Router)
- **Database:** Supabase
- **PDF Generation:** jsPDF with autoTable
- **Styling:** Tailwind CSS with shadcn/ui
