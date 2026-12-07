# Examination Hall Seating and Invigilating Planner

A console application in C++ that generates a seating plan for examination halls. Students of the same subject are never seated next to each other, and invigilators are assigned to each hall based on a fixed students-per-invigilator ratio.

The project is built to practise **arrays of objects**, **structures**, **function overloading** and **static members** on a rule-based allocation task.

## Features

- Creates arrays (vectors) of `Hall` and `Student` objects
- Allocates seats row by row, avoiding same-subject neighbours (left, right, front, back)
- Tracks the total number of seated students with a **static member**
- Assigns one invigilator per fixed number of students in each hall
- Throws a custom exception when total capacity is less than the number of candidates
- Displays a seat grid for every hall, followed by a seated/unseated summary

## OOP Concepts Used

| Type | Concept | Where |
|---|---|---|
| Primary | Structures | `Seat`, `Position` |
| Primary | Function overloading | `allocate()`, `assignInvigilators()`, `display()` |
| Supporting | Classes and objects | `Student`, `Hall`, `Invigilator`, `SeatingPlanner` |
| Supporting | Constructors | All classes and structures |
| Supporting | Static members | `SeatingPlanner::totalSeated`, `invigilatorCounter` |
| Supporting | Exception handling | `CapacityException`, `std::invalid_argument` |
| Supporting | I/O formatting | `<iomanip>` (`setw`, `left`, `right`) |

## Classes

- **`Student`**: id, name, subject and seated status
- **`Hall`**: name, rows, columns, a 2D grid of `Seat`, and its invigilators
- **`Invigilator`**: name
- **`SeatingPlanner`**: static class that holds the allocation, invigilator assignment and display logic
- **`CapacityException`**: thrown when there are more candidates than seats

## How the Allocation Works

1. The program first checks that total capacity of all halls is at least the number of students. If not, `CapacityException` is thrown.
2. Seats are filled row-wise, from the first row and first column onwards.
3. For each seat, the program picks a subject that differs from the left and upper neighbours. Among the allowed subjects, the one with the most unseated students is chosen, which leaves fewer students stranded.
4. If no subject is allowed for a seat, that seat is left empty.
5. Invigilators per hall = `ceil(seated students / ratio)`.

## Build and Run

Requires any C++ compiler (works with C++98 and later).

```bash
g++ -std=c++98 -Wall exam_seating_planner.cpp -o exam_planner
./exam_planner
```

On Windows:

```bash
g++ exam_seating_planner.cpp -o exam_planner.exe
exam_planner.exe
```

## Sample Output

```
Legend: M=Maths P=Physics C=Chemistry E=English .=empty

=== Hall A (4x5, seated 20/20) ===
       C1  C2  C3  C4  C5
R1      M   P   C   E   M
R2      P   C   E   M   P
R3      C   E   M   P   C
R4      E   M   P   C   E
Invigilators: Inv-1, Inv-2, Inv-3

=== Hall B (3x4, seated 10/12) ===
       C1  C2  C3  C4
R1      M   P   C   E
R2      P   M   E   C
R3      M   P   .   .
Invigilators: Inv-4, Inv-5

----------- SUMMARY -----------
Total candidates : 30
Seated (static)  : 30
Unseated         : 0

--- Exception demo: too many candidates ---
Caught: Insufficient capacity: 10 candidates but only 4 seats available.
```

## Customisation

Edit `main()` to change the sample data:

- **Students and subjects:** change the `subjects` array and the loop that creates `Student` objects
- **Halls:** add or change `Hall("Name", rows, cols)` entries
- **Invigilator ratio:** change the second argument of `SeatingPlanner::assignInvigilators(halls, 8)` (1 invigilator per 8 students)

## Development Plan

The project was built in three stages:

| Day | Folder | Work done |
|---|---|---|
| 1 | `day1_data_structures` | `Seat`, `Position`, `Student`, `Invigilator` and `Hall` |
| 2 | `day2_seat_allocation` | `CapacityException`, `SeatingPlanner`, adjacency rule, static counter and grid display |
| 3 | `day3_invigilators_summary` | Invigilator assignment, summary report and exception demo |

## Possible Improvements

- Read students and halls from a file or from user input
- Also check diagonal neighbours
- Show student names or roll numbers in the grid
- Export the seating plan to a text or CSV file
