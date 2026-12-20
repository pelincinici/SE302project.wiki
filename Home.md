# Exam Scheduling System

A desktop program for Student Affairs that makes the exam schedule of an exam period.
It reads two files (classrooms and course attendance lists), places every exam in a time slot and a classroom, and shows the result in four views.

SE302 Principles of Software Engineering, Section 2, Team 1 (2026).

![Classroom View](images/classroom_view.png)

## What it does

- Reads the classroom file and the course attendance file. If a line is wrong, it shows the file name and the line number.
- Uses the exam period you set: start date, number of days and slot times, typed in or loaded from a file.
- Keeps the student rules: no student has exams in two back-to-back slots, and no student has more than 2 exams in a day.
- Splits a crowded course over more than one classroom when no single classroom is big enough.
- Lets you enter an exam that does not fit a slot (for example a 3-hour exam) by hand. It stays fixed.
- If not every course fits, it lists those courses and tells you how many days, or how many slots a day, are enough.
- Shows the schedule by classroom, by student, by course and by day, with real dates and times. Selecting an exam shows its students.
- Exports the schedule as a CSV file that opens in Excel.
- Works in English and Turkish, and has a user guide inside (Help > User Guide, F1).

**Download:** [Release v1.0](https://github.com/pelincinici/SE302project/releases/tag/v1.0) (Windows setup file and source code).

## Pages

- [[Installation]]: how to install and start the program
- [[User Guide]]: step-by-step use, file formats and error messages

## Team

| Name | Role |
|---|---|
| Elif Güneş Tüzer | Algorithm |
| Mert Ali Memiş | Algorithm |
| Pelin Çinici | User interface |
| Bilgenur Memiş | User interface |
| Berkay Kocabıyık | Data and setup |
| Doğa Pazı | Data and setup |
