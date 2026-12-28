# Hospital Patient & Appointment Queue

**Student Roll Number:** 26011CSECS0065  
**Project Number:** 51  
**Course:** C Programming Language  

## What the Project Does
This is a console-based Hospital Patient & Appointment Queue management system written in C. It allows hospital staff to manage patient appointments efficiently using:
- An array of `struct Appointment` containing patient ID, patient name, doctor name, department, and status.
- Nested `struct Date` (day, month, year) and `struct Time` (hour, minute) fields.
- **Structure pointers** to modify appointment statuses (`Scheduled`, `Completed`, `Cancelled`).
- **File handling** (`appointments.txt`) to save and load daily appointment schedules persistently across sessions.

## Features
- Book a new appointment with basic date/time and duplicate-ID validation.
- View all scheduled appointments in a tabular format.
- Filter and view the daily schedule for a specific date.
- Update appointment status using structure pointers.
- Automatically save and load records from `appointments.txt`.

## How to Compile and Run

### Using GCC (Linux / macOS / MinGW on Windows)
```bash
gcc -Wall -Wextra -o appointment_queue main.c
./appointment_queue
```

*(On Windows Command Prompt, run `appointment_queue.exe`)*

## Sample Input and Output

```text
No existing schedule file ('appointments.txt') found. Starting with an empty queue.

==============================================
   HOSPITAL PATIENT & APPOINTMENT QUEUE
==============================================
1. Book New Appointment
2. View All Appointments
3. View Daily Schedule (Filter by Date)
4. Update Appointment Status (via Pointer)
5. Save Schedule to File
6. Load Schedule from File
7. Exit
----------------------------------------------
Enter your choice: 1

Enter Patient ID (numeric): 101
Enter Patient Name: Aarav Reddy
Enter Doctor Name: Dr. Priya Nair
Enter Department: Cardiology
Enter Appointment Date (DD MM YYYY): 29 12 2026
Enter Appointment Time (HH MM in 24-hr format): 10 30
Appointment booked successfully for Aarav Reddy (ID: 101).

Enter your choice: 4

Enter Patient ID to update status: 101

Current Appointment: Aarav Reddy | Dr. Priya Nair | Status: Scheduled
Select new status:
1. Scheduled
2. Completed
3. Cancelled
Enter choice: 2
Status updated to 'Completed' for Patient ID 101.

Enter your choice: 2

-----------------------------------------------------------------------------------------------------
ID     | Patient Name       | Doctor             | Department     | Date       | Time  | Status      
-----------------------------------------------------------------------------------------------------
101    | Aarav Reddy        | Dr. Priya Nair     | Cardiology     | 29/12/2026 | 10:30 | Completed   
-----------------------------------------------------------------------------------------------------
```
