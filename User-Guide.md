# User Guide

The same guide is inside the program: **Help > User Guide** (F1), in English and Turkish.

![Help window](images/help_window.png)

## 1. Import the files

File > Import Files (Ctrl+O). Choose the classroom file and the course attendance file and select Import Files.
Each file gets a result line, for example "✓ 12 classrooms read (755 seats)". If a line is wrong, the window shows the file name, the line number and the problem, and stays open. Fix the file and select Import Files again. The messages are in the language of the program.

![Import Files](images/import_files.png)

After you change a file, select File > Reload Files (Ctrl+R).

**Classroom file:** one classroom per line, name and capacity separated by a semicolon. The first line may be a title.

```
ALL OF THE CLASSROOMS; AND THEIR CAPACITIES IN THE SYSTEM
M302;45
C104;120
```

**Course attendance file:** a course code, and on the next line its students in square brackets. Courses are separated by empty lines.

```
SE302
['20230602001', '20220601002', '20240201003']

MATH153
['20230602001', '20210901015']
```

## 2. Set the exam period

Schedule > Exam Period Settings. Enter the start date, the number of exam days and the start and end time of each slot.

![Exam Period Settings](images/exam_period_settings.png)

The settings can also be loaded from a file (Load from File):

```
START_DATE;2026-11-09
DAYS;5
SLOT;09:00;11:00
SLOT;11:30;13:30
SLOT;14:00;16:00
SLOT;16:30;18:30
```

## 3. (Optional) Enter exams by hand

For an exam that does not fit a normal slot: Schedule > Manual Exams > Add. Choose the course, the date, the times and the classroom(s). The exam must keep the same rules as the others; if not, the window shows the problem.

![Add Manual Exam](images/add_manual_exam.png)

## 4. Create the schedule

Select **Create Schedule**. It takes at most about 2 seconds. Every schedule keeps these rules:

- no student has two exams at the same time,
- no student has exams in two back-to-back slots on the same day,
- no student has more than 2 exams in a day,
- a classroom has one exam at a time, and every student has a seat.

If not every course can be placed, the program lists the courses and suggests a number of days. If it helps, it also suggests more slots a day with the same number of days (the new slots come after the last one and never pass midnight). Select "Use N days and create again" or "Use N slots a day and create again".

![No solution](images/no_solution.png)

With the sample files, only more days help: every two sample courses share a student, and a student can have at most 2 exams a day.

## 5. Look at the result

| | |
|---|---|
| ![Student View](images/student_view.png) | ![Course View](images/course_view.png) |
| **Student View**: all students on the left; type any part of an ID to filter the list, then select a student | **Course View**: select a course to see its students (for a split exam, with their classroom) |
| ![Day View](images/day_view.png) | ![Classroom View](images/classroom_view.png) |
| **Day View**: the exams of one day, manual exams in their place | **Classroom View**: select an exam to see the students in this classroom |

Student lists are sorted from the smallest ID to the largest. In a split exam, the students with the smallest IDs go to the first classroom.

## 6. Export

File > Export CSV (Ctrl+E). One exam per line:

```
Course;Students;Date;Day;Start;End;Classrooms;Manual
SE302;52;2026-11-09;Monday;09:00;11:00;M302+M303;no
CE215;95;2026-11-10;Tuesday;09:30;12:30;C104;yes
```

If the file is still open in Excel, it cannot be saved. The program says so; close the file and export again, or choose another name.

![File open in Excel](images/export_file_open.png)

## Language

Language > English or Türkçe. The program remembers the choice.

![Student View in Turkish](images/student_view_tr.png)

## Common error messages

| Message | What to do |
|---|---|
| `classrooms.csv, line 3: capacity must be a whole number but found "12O"` | Write a whole number (here the letter O was typed instead of zero). |
| `classrooms.csv, line 2: expected "name;capacity" but found "M302,45"` | Use a semicolon, not a comma. |
| `courses.csv, line 14: student list must end with ]` | The student list must be on one line and end with `]`. |
| `courses.csv, line 1: course "SE302" has no student list` | The line after a course code must be its student list. |
| `courses.csv, line 1: the file is empty; no courses found in the file` | Check that you chose the right file. |
