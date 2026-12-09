# Student Organization Dues Tracker

**Demo and walkthrough video:** [Watch on YouTube](https://youtu.be/7eqBcgxYCzE)

_The video is set to Public or Unlisted and was tested in a private browser window._

## Team Information

| Member Name | Role | Main Parts Written |
| --- | --- | --- |
| Karriapan, Mahendren John | Model Developer | fines, members, payments, ModelTest, InvalidInputException, OverpaymentException, DuesReport, Fine, Member, Officer, Payable, Payment, RegularMember, Validator |
| Bagtasos, Mark Joseph R. | Storage and Exceptions Developer & GUI Developer | 
MemberStore, FileMemberStore, DuplicateIdException, MemberNotFoundException, StorageTest, Main, MainFrame, MembersPanel, MemberDialog, PaymentDialog, FinesPanel, ReportPanel |
| Tojero, Jessamyn Lorraine S. | Documentation and Quality Lead | SRS, README, one screen or helper |

* **Course:** CS 214 - Object-Oriented Programming
* **Section and school year:** BSCS 2A, AY 2026 - 2027
* **Instructor:** Allan O. Ibo, Jr., MSc
* **Team name:** Team Leader

## About the Project

Student organizations often track semester membership dues and member fines on paper or across several spreadsheets, making it difficult to track partial payments and compute accurate totals. Student Organization Dues Tracker replaces manual logbooks with a desktop GUI application. Organization officers and treasurers can manage regular members and officers, input fines, record partial and full payments with notes, monitor real-time collection, and check individual payment histories. All data is saved across three CSV files (`data/members.csv`, `data/payments.csv`, and `data/fines.csv`) so records persist automatically across sessions. The full requirements, use cases, class diagrams, screen designs, and data dictionary are in the SRS.

## Features

* **Member Management:** Add, edit, and delete Regular Members (Php 200.00 initial semester dues) and Officers (50% discount at Php 100.00 with custom officer positions).
* **Search and Filter:** Search members dynamically by Student ID, full name, course, and member type (Regular or Officer).
* **Partial & Full Dues Payments:** Record multiple installment payments with custom notes and dates, automatically updating member status (`UNPAID`, `PARTIAL`, `PAID`).
* **Fines Management:** Issue fines linked to existing member IDs for violations (missed general assemblies, late, etc.) and record partial or full payments.
* **Payment History:** View the chronological list of every dues payment made by a selected member.
* **Treasurer Dues Report:** View real-time summary cards for Member Dues, Fines, and Combined Totals (Due, Collected, and Outstanding), alongside a breakdown of all unpaid members and fines.
* **Persistent CSV Storage:** Automatically saves and reloads members, payments, and fines across `data/members.csv`, `data/payments.csv`, and `data/fines.csv`.
* **Damaged Line Recovery:** Skips corrupted or invalid lines in any CSV file during startup or reload and displays a warning dialog listing the exact file, line number, and error reason.
* **Input Validation & Crash Protection:** Prevents negative amounts, overpayments, invalid student/fine IDs, future payment dates, and commas in text fields with clear error dialogs.

## Applied Object-Oriented Programming Concepts

| Concept | Where it is in the Code |
| --- | --- |
| **Encapsulation** | Private fields with validating setters in `Member`, `RegularMember`, `Officer`, and `Fine`. Immutable final identifiers (`studentId`, `fineId`) and immutable `Payment` records (`final` class with unmodifiable list returned by `Member.getPayments()`). All validation rules are centralized in `Validator`. |
| **Inheritance** | `RegularMember` and `Officer` extend `Member` and invoke `super(studentId, fullName, course, yearLevel)`. `InvalidInputException` extends `IllegalArgumentException`, while `DuplicateIdException`, `MemberNotFoundException`, and `OverpaymentException` extend `Exception`. |
| **Polymorphism** | `getDuesAmount()`, `getMemberType()`, and `toCsv()` are overridden in `RegularMember` and `Officer`. `DuesReport.totalDue()`, `totalCollected()`, `totalOutstanding()`, and `unpaid()` process `List<? extends Payable>` (mixing `Member` and `Fine` objects) without checking concrete types. `Member.pay(...)` is overloaded across 3 signatures, and `Officer` overloads its constructor. |
| **Abstract Classes** | `Member`, which defines shared state/payment logic alongside abstract methods `getDuesAmount()`, `getMemberType()`, and `toCsv()`. |
| **Interface** | `Payable` (implemented by `Member` and `Fine`, providing default `getBalance()` and `isFullyPaid()` methods) and `MemberStore` (implemented by `FileMemberStore`). All GUI panels depend on `MemberStore` rather than file I/O classes. |
| **File Handling** | `Payable` (implemented by `Member` and `Fine`, providing default `getBalance()` and `isFullyPaid()` methods) and `MemberStore` (implemented by `FileMemberStore`). All GUI panels depend on `MemberStore` rather than file I/O classes. |
| **Custom Exceptions** | Checked exceptions `DuplicateIdException`, `MemberNotFoundException`, and `OverpaymentException`, plus unchecked `InvalidInputException`. Caught in `Main`, `MemberDialog`, `MembersPanel`, `PaymentDialog`, and `FinesPanel` to show user-friendly `JOptionPane` dialogs. |

## How to Run

**Requirements:** JDK 21 LTS (Eclipse Temurin 21) and Visual Studio Code (with Extension Pack for Java) or any Java 21 IDE.

**Option 1: In your IDE (VS Code)**
1. Open the project root folder (`DuesTrackerApp`) in VS Code so `src/` and `data/` are at the top level.
2. Open `src/Main.java` and click **Run** on `public static void main(String[] args)`.

**Option 2: From the command line (PowerShell)**
1. Open a terminal in the project root folder containing `src/` and `data/`.
2. Compile all Java sources:
   ```powershell
   cd "DuesTracker_Model\DuesTrackerApp"
   $sources = Get-ChildItem -Path "src" -Filter "*.java" -Recurse | ForEach-Object { $_.FullName }
   javac -d out $sources
   ```
3. Run the application:
   ```powershell
   java -cp out Main
   ```

**Data file:** The program reads and writes `data/members.csv`, `data/payments.csv`, and `data/fines.csv`. Run the program from the project root folder so the `data/` relative path resolves properly.

## How to Use

The application features a main window (`MainFrame`) with a top action bar (**Reload Data** and **Save Changes**) and three tabbed screens (**Members**, **Fines**, and **Dues Report**), plus modal dialogs for adding/editing members and recording payments. Data automatically saves when closing the window.

### 1. Main Window
Displays all registered members with their Student ID, Member Type (Regular or Officer), Full Name, Course, Year Level, Position, Dues (Php), Paid (Php), Balance (Php), and Status (`PAID`, `PARTIAL`, or `UNPAID`). Type in the Search box and press Enter or click **Search** to filter by ID, name, course, or type; click **Clear** to show all records.

![Main Window](screenshots/main_window.png)

| Button | What it does |
| --- | --- |
| **Add Member** | Opens `MemberDialog` to register a new Regular Member or Officer. |
| **Edit Member** | Opens `MemberDialog` to update the selected member’s name, course, year level, or position. |
| **Delete Member** | Removes the selected member after confirmation. |
| **Record Payment** | Opens `PaymentDialog` to record a full or partial dues payment for the selected member. |
| **Payment History** | Displays a popup log of all past payments (date, amount, and note) for the selected member. |
| **Reload Data** | Reloads all records from the CSV files and displays any skipped-line warnings. |
| **Save Changes** | Writes all current members, payments, and fines to the CSV files. |

### 2. Add / Edit Member Dialog
Select Member Type (Regular or Officer), then enter the Student ID (3–15 letters, digits, or hyphens, e.g., `2024-0001`), full name, course, and year level (1–6). Selecting Officer asks for the position (e.g., Treasurer). When editing an existing member, Member Type and Student ID are locked. Invalid inputs trigger an error dialog without closing the form.
![add member](screenshots/add_member.png)

### 3. Record Payment Dialog
Displays the selected member's name, ID, and remaining balance. Enter the Amount (PHP) and an optional Note (defaults to `"Dues payment"` if left blank). Attempting to pay more than the remaining balance triggers an `OverpaymentException` warning showing the exact remaining balance.
![record payment](screenshots/record_payment.png)

### 4. Fines Tab
Displays all issued fines in a table showing Fine ID, Student ID, Reason, Amount Due (PHP), Paid (PHP), Balance (PHP), and Status (`PAID` or `UNPAID`).
* **Add Fine:** Opens a dialog to issue a new fine linked to an existing Student ID with a unique Fine ID (e.g., `F-001`), violation reason, and positive PHP amount. Throws `MemberNotFoundException` if the student ID does not exist or `DuplicateIdException` if the Fine ID is already used.
![add fines](screenshots/Fines.png)
* **Pay Selected Fine:** Opens a payment prompt showing the selected fine's remaining balance and records a partial or full payment, updating the status to `PAID` once settled.
![fines](screenshots/fines2.png)

### 5. Dues Report Tab
Displays three real-time treasurer summary cards (**Member Dues**, **Fines**, and **Combined Total**) showing total **Due**, **Collected**, and **Outstanding** amounts in PHP, followed by a breakdown listing every unpaid member and unpaid fine with their exact remaining balances.
![dues_report](screenshots/dues_report.png)
Damaged File Handling

If data/members.csv, data/payments.csv, or data/fines.csv contains corrupted rows, the application skips the bad lines, loads all valid data, and shows a warning dialog:

## Data Files

|   |   |   |
|---|---|---|
|File|Contents|Sample Line|
|data/members.csv|One member per line: REGULAR,studentId,fullName,course,yearLevel (5 fields) or OFFICER,studentId,fullName,course,yearLevel,position (6 fields)|Officer, 2025-031990, Mark Prin, BS-Med-Tech, 5, Committee|
|data/payments.csv|One dues payment per line: studentId,amount,date,note (4 fields, ISO date yyyy-mm-dd)|2026-032425, 50.00, 2026-11-24, Late|
|data/fines.csv|One fine per line: fineId,studentId,reason,amount,amountPaid (5 fields)|F002,  2026-031401, Absent, 50, 50|

## Project Structure

```
Organization-Due-Tracker/

└── DuesTracker_Model/

    └── DuesTrackerApp/

        ├── data/                             # Active CSV storage files

        │   ├── fines.csv

        │   ├── members.csv

        │   └── payments.csv

        ├── out/                              # Compiled .class output directory

        ├── src/

        │   ├── Main.java                     # Application entry point (launches MainFrame on EDT)

        │   ├── ModelTest.java                # Console tests for polymorphism, payments, validation, CSV

        │   ├── StorageTest.java              # Console tests for FileMemberStore and custom exceptions

        │   ├── model/

        │   │   ├── Payable.java              # Interface for items with dues/balances (Member, Fine)

        │   │   ├── Member.java               # Abstract base class for organization members

        │   │   ├── RegularMember.java        # Subclass paying standard BASE_DUES (PHP 200.00)

        │   │   ├── Officer.java              # Subclass with position and 50% OFFICER_DISCOUNT

        │   │   ├── Fine.java                 # Payable fine assigned to a member

        │   │   ├── Payment.java              # Immutable payment record with date and note

        │   │   ├── DuesReport.java           # Polymorphic totals and unpaid-item filter

        │   │   └── Validator.java            # Centralized input validation and parsing helpers

        │   ├── exceptions/

        │   │   ├── DuplicateIdException.java     # Checked exception for duplicate member/fine IDs

        │   │   ├── MemberNotFoundException.java  # Checked exception for missing student IDs

        │   │   ├── OverpaymentException.java     # Checked exception when payment exceeds balance

        │   │   └── InvalidInputException.java    # Unchecked exception for validation/CSV errors

        │   ├── storage/

        │   │   ├── MemberStore.java          # Storage interface for members, payments, and fines

        │   │   └── FileMemberStore.java      # CSV-backed implementation with damaged-line recovery

        │   └── gui/

        │       ├── MainFrame.java            # Main JFrame with header bar, tabs, and status bar

        │       ├── MembersPanel.java         # Members table, search bar, and CRUD/payment actions

        │       ├── MemberDialog.java         # Modal dialog for adding/editing Regular & Officer records

        │       ├── PaymentDialog.java        # Modal dialog for recording member dues payments

        │       ├── FinesPanel.java           # Fines table and dialogs for adding/paying fines

        │       └── ReportPanel.java          # Treasurer summary cards and unpaid balances report

        ├── MODEL_HANDOFF.md                  # Model layer handoff notes

        ├── SRS.md / SRS.pdf                  # Software Requirements Specification

        └── README.md                         # Project documentation
```

## Known Limitations
- There is no login screen. Anyone with access to the computer can view or edit records.
    
-  Only one instance of the application should run at a time so concurrent sessions do not overwrite each other's CSV files.
    
- FileMemberStore.save() rewrites members.csv, payments.csv, and fines.csv in full on save or exit. Keep periodic backups of the data/ folder.
    
- Names, courses, positions, reasons, and notes cannot contain commas because commas delimit fields in the CSV files.
    
- Deleting a member from members.csv does not automatically cascade-delete their entries in fines.csv; reloading afterward will flag orphaned fines as skipped warnings.
    
- Default payment dates (LocalDate.now()) and date checks rely on the local computer's system clock.

## Contribution Log
|   |   |   |   |
|---|---|---|---|
|Date|Member|What was Done|Files or Classes|
|November 21, 2026|Bagtasos, Mark Joseph R.|Implemented checked exceptions, CSV storage with damaged-line recovery, storage tests, and Java Swing GUI|DuplicateIdException, MemberNotFoundException, MemberStore, FileMemberStore, StorageTest, Main, MainFrame, MembersPanel, MemberDialog, PaymentDialog, FinesPanel, ReportPanel|
|November 17, 2026|Karriapan, Mahendren John A.|Designed domain hierarchy, polymorphism, reporting, validation, and model unit tests|Payable, Member, RegularMember, Officer, Fine, Payment, DuesReport, Validator, ModelTest|
|December 2026|Tojero, Jessamyn Lorraine S.|Compiled and updated SRS documentation, README.md, Javadoc checks, and final walkthrough video|SRS.pdf, README.md|

## Credits and Sources
- Google Gemini (AI assistant) — used for reviewing JDK 21 setup, scaffolding the `MemberStore`/`FileMemberStore` persistence layer, drafting the Java Swing GUI layout, and formatting project documentation.
    
- Oracle / Adoptium OpenJDK 21 LTS & Java Swing Standard Library Documentation — used for `java.nio.file`, `BufferedReader`/`BufferedWriter`, and Swing component reference.

## Statement of Originality

We confirm that this project is our own work, that all sources are credited above, and that each member can explain the parts listed under their name.

|   |   |   |
|---|---|---|
|Member|Signature|Date|
|Bagtasos, Mark Joseph R.|Mark Joseph R. Bagtasos|December 6, 2026|
|Karriapan, Mahendren John A.|Mahendren John A. Karriapan|December 6, 2026|
|Tojero, Jessamyn Lorraine S.|Jessamyn Lorraine S. Tojero|December 6, 2026|
