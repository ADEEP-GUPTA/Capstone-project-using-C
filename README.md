[README.md]
# Personal Expense and Budget Management System

## 1. Project Title

**Personal Expense and Budget Management System**\
A modular C programming project for recording, managing, analysing, and
storing personal expenses.

## 2. Problem Statement

Managing personal expenses manually can make it difficult to track
spending, identify major expenses, understand monthly and category-wise
expenditure, and stay within a budget. This project provides a
menu-driven C program that allows users to maintain expense records,
search and analyse them, compare monthly spending with a budget, and
preserve records in a file for future use.

## 3. Team Details

-   **Team Name:** Tech Weavers
-   **Batch Number:** 16
-   **Team Members:**
    -   Adeep
    -   Vibhum
    -   Pavni --- Team Leader

## 4. Objectives and Features

### Objectives

-   Maintain organised records of personal expenses.
-   Calculate total, category-wise, and monthly expenditure.
-   Identify the highest and lowest expenses.
-   Compare spending against a monthly budget.
-   Store expense records permanently so they can be loaded in a later
    run.

### Features

1.  **Add Expense:** Add an expense with a unique positive ID, date,
    category, description, amount, and payment mode.
2.  **Modify Expense:** Update an existing expense while keeping its ID
    unchanged.
3.  **Delete Expense:** Delete an expense using its ID.
4.  **Display Expenses:** Display all stored expense records.
5.  **Search Expenses:** Search by ID, category, or date.
6.  **Total Expenditure:** Calculate the sum of all recorded expenses.
7.  **Category-wise Expenditure:** Calculate totals for each category.
8.  **Monthly Expenditure:** Calculate totals for each month and year.
9.  **Highest and Lowest Expense:** Display the complete records with
    the highest and lowest amounts.
10. **Budget Comparison:** Compare expenditure for a selected month and
    year with a user-entered monthly budget, and show the remaining or
    exceeded amount.
11. **File Storage:** Save records in `expenses.dat` and load them when
    the program starts.

### Input Validation

-   Expense IDs must be positive and unique.
-   Dates must follow `DD-MM-YYYY` and be valid, including leap-year
    rules.
-   Category, description, and payment mode cannot be empty.
-   Amounts must be between 0 and 1,000,000,000,000.
-   Budget must be nonnegative; month must be from 1 to 12 and year from
    1 to 9999.
-   Invalid menu choices and invalid inputs are rejected.

## 5. Algorithm / Pseudocode

### Main Program

1.  Initialise the expense list with a `NULL` pointer, count `0`, and
    capacity `0`.
2.  Load saved records from `expenses.dat`. If loading fails, free
    allocated memory and stop with an error.
3.  Display the menu containing the 11 options.
4.  Read and validate the user's choice.
5.  Perform the selected operation:
    -   Options 1--5: expense management.
    -   Options 6--10: expense analysis.
    -   Option 11: save records, free memory, and exit.
6.  After every valid non-exit operation, save the updated records.
7.  If saving fails, display a warning.
8.  Repeat until the user exits.

### Expense Management

-   **Add:** Read and validate all fields, check that the ID is unique,
    increase storage if required, append the record, and update the
    count.
-   **Modify:** Find the record by ID, read the replacement fields,
    preserve the ID, and update the record.
-   **Delete:** Find the record by ID, shift later records one position
    to the left, and decrease the count.
-   **Display:** Print every record, or show a message if the list is
    empty.
-   **Search:** Search by ID, category, or date and display matching
    record(s).

### Expense Analysis

-   **Total:** Add the amount of every record.
-   **Category-wise:** For each category not already processed, add the
    amounts of all records in that category.
-   **Monthly:** Group records by their `MM-YYYY` date key and calculate
    each month's total.
-   **Highest/Lowest:** Scan the records and identify the largest and
    smallest amounts.
-   **Budget:** Add expenses matching the selected month and year,
    subtract the total from the budget, and display the remaining or
    exceeded amount.

### File Handling

-   **Save:** Open `expenses.dat` in binary write mode and write all
    expense structures.
-   **Load:** Open the file in binary read mode, validate its size,
    allocate enough memory, and read the saved records. If the file does
    not exist, start with an empty list.

## 6. C Programming Concepts Used

-   Structures (`struct`) to store the six fields of an expense.
-   Pointers to share and manage the expense list across modules.
-   Dynamic memory allocation using `malloc`/`realloc` and `free`.
-   Arrays and loops for storing, traversing, searching, and analysing
    records.
-   Functions and modular programming to separate program
    responsibilities.
-   Conditional statements and `switch` for menu handling and
    validation.
-   String handling and input functions for reading text fields.
-   File handling using `fopen`, `fread`, `fwrite`, `fseek`, `ftell`,
    `rewind`, and `fclose`.
-   Date validation, including leap-year checking.

## 7. Instructions to Compile and Execute

### Requirements

-   A C compiler such as GCC.
-   A terminal or command prompt.

### Compile

If the complete program is saved as a single C source file, for example
`techweavers.c`, run:

``` bash
gcc techweavers.c -o techweavers
```

### Execute

On Linux/macOS:

``` bash
./techweavers
```

On Windows:

``` bash
techweavers.exe
```

The program uses `expenses.dat` for permanent storage. Keep this file in
the program's working directory so saved records can be loaded on the
next run.

## 8. Sample Test Cases

**Note:** The attached project algorithm and pseudocode specify program
behaviour but do not include an executed program transcript. Therefore,
the expected outputs below are illustrative; the actual-output column
should be completed after running the final C program.

  -------------------------------------------------------------------------
  Test Case         Input / Action    Expected Output     Actual Output
  ----------------- ----------------- ------------------- -----------------
  Add a valid       ID: 1; Date:      Expense is added    To be verified
  expense           05-12-2026;       successfully.       after execution
                    Category: Food;                       
                    Description:                          
                    Lunch; Amount:                        
                    250; Payment                          
                    mode: UPI                             

  Add duplicate ID  Add another       Invalid/duplicate   To be verified
                    expense with ID:  ID message; record  after execution
                    1                 is not added.       

  Display expenses  Select Display    The saved expense   To be verified
                    Expenses after    is displayed with   after execution
                    adding the valid  all six fields.     
                    record                                

  Search by ID      Search option:    The matching        To be verified
                    ID; ID: 1         expense is          after execution
                                      displayed.          

  Calculate total   Select Total      Total expenditure:  To be verified
                    Expenditure with  250.                after execution
                    one expense of                        
                    250                                   

  Compare budget    Budget: 1,000;    Remaining budget:   To be verified
                    Month: 12; Year:  750.                after execution
                    2026; recorded                        
                    December                              
                    spending: 250                         

  Delete an         Delete ID: 1      Expense is deleted  To be verified
  existing expense                    successfully.       after execution

  Display empty     Display expenses  A message indicates To be verified
  list              after deleting    that there are no   after execution
                    the only record   expenses.           
  -------------------------------------------------------------------------

## 9. Conclusion

The Personal Expense and Budget Management System provides a structured
way to record and manage personal expenses using C programming. It
combines expense operations, spending analysis, budget comparison, input
validation, dynamic memory management, and file handling. The modular
design makes the program easier to understand, maintain, and extend.

------------------------------------------------------------------------

**Team Tech Weavers \| Batch 16**
