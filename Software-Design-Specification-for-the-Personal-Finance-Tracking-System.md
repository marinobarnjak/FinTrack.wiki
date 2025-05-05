## Software Design Specification for the Personal Finance Tracking System

**Course:** Software Engineering
**Academic Year:** 2024/2025
**Author:** Marino Barnjak

## 2.1. Use Case Overview

The following use case diagram illustrates the FinTrack application, which allows users to track personal income and expenses.

The system uses one actor, the student (i.e., the application user), who can access all functionalities within the system. These include creating, viewing, updating, and deleting financial transactions, defining financial goals, setting spending limits, and generating reports and visualizations.

The diagram shows the relationships between the user and the functionalities, including `<<include>>` and `<<extend>>` dependencies among use cases.

Identified use cases include:

* User login
* Enter income or expense
* View transactions
* Update transaction
* Delete transaction
* Set spending limit
* Set savings goal
* Generate monthly report
* Show statistics (pie chart)
* View financial history

Some functionalities include `<<include>>` links to core functions (e.g., view transactions), while optional actions (e.g., update or delete transaction) are marked as `<<extend>>`.

![Use Case Sketch](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20UC1.jpg)

## 2.2. Use Case Specification – Enter Income or Expense

### 2.2.1. Detailed Use Case Specification – Enter Income or Expense

| Name                         | Enter income or expense                                                                                                                                                                                                                                                                                     |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Brief Description            | The user inputs a new financial transaction—either income or expense. Data includes amount, category, date, description, and transaction type. The system validates and saves the entry to the database.                                                                                                    |
| Participants                 | Student                                                                                                                                                                                                                                                                                                     |
| Trigger                      | The student selects the option to enter a new transaction in the app UI                                                                                                                                                                                                                                     |
| Precondition                 | The user must be logged in                                                                                                                                                                                                                                                                                  |
| Postcondition                | The transaction is successfully saved and displayed in the transaction list                                                                                                                                                                                                                                 |
| Exceptions                   | Not all required data is entered or data is invalid                                                                                                                                                                                                                                                         |
| System State After Exception | The system displays an error message and allows the user to correct the input                                                                                                                                                                                                                               |
| Standard Flow                | (1) User selects transaction input option  <br> (2) System displays input form  <br> (3) User enters data (amount, date, description, category, type)  <br> (4) User confirms input  <br> (5) System validates data  <br> (6) If data is valid, transaction is saved  <br> (7) Success message is displayed |
| Alternate Flows              | A – Data is invalid  <br> (5a) System displays error message  <br> (6a) User corrects data and re-confirms                                                                                                                                                                                                  |

### 2.2.2. UI Mockup – Enter Income or Expense

The following screen is part of the **Enter income or expense** use case.

The user enters transaction data via a form with the following fields:

* Transaction type (income or expense)
* Category (predefined list)
* Amount (numeric)
* Date
* Description (optional)

After completing the fields, the user confirms by clicking the **CONFIRM** button.

![New Entry Sketch](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/00b2fe95134c89442abcd5b41960d6d31fa32e55/Documentation/Novi%20unos.png)

### 2.2.3. Sequence Diagram – Enter Income or Expense

This sequence diagram illustrates interaction between user (student) and system components when entering a transaction.

**Participants:**

* Student
* UI (user interface)
* Controller
* Service
* Database

**Main Flow:**

* Student selects "Enter transaction"
* UI displays form
* Student fills in and submits data
* UI sends data to Controller
* Controller forwards data to Service
* Service validates and sends data to DB
* DB returns success or error
* Service returns result to Controller
* Controller returns result to UI
* UI displays success or error message

![Sequence Diagram](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20DS1.jpg)

### 2.2.4. Activity Diagram – Enter Income or Expense

This activity diagram shows steps executed by user and system in **Enter income or expense** use case.

Swimlanes:

* **Student:** initiates and inputs data
* **System:** processes input and responds

![Activity Diagram](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20DA1.jpg)

### 2.2.5. Class Diagram – Enter Income or Expense

**Classes:**

* User
* Transaction
* Category
* SpendingLimit
* SavingsGoal
* Report

**Key Relationships:**

* User → \* Transactions
* Transaction → 1 Category
* User → \* SpendingLimits, SavingsGoals, Reports

![Class Diagram](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20DK1.jpg)

## 2.3. Use Case Specification – Show Statistics (Pie Chart)

### 2.3.1. Detailed Use Case Specification – Show Statistics (Pie Chart)

| Name                         | Show statistics (pie chart)                                                                                                                                       |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Brief Description            | User views pie chart of expenses by category for selected month                                                                                                   |
| Participants                 | Student                                                                                                                                                           |
| Trigger                      | Opens statistics module and selects period                                                                                                                        |
| Precondition                 | User logged in, at least one transaction exists in selected period                                                                                                |
| Postcondition                | Pie chart is displayed                                                                                                                                            |
| Exceptions                   | No transactions in selected period                                                                                                                                |
| System State After Exception | Message shown: "No data available"                                                                                                                                |
| Standard Flow                | (1) Open stats module  <br> (2) Select month/year  <br> (3) System retrieves data  <br> (4) System calculates category shares  <br> (5) System displays pie chart |
| Alternate Flows              | A – No data: system shows message and allows date re-selection                                                                                                    |

### 2.3.2. UI Mockup – Show Statistics (Pie Chart)

![Pie Chart UI](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/Statistika%20tro%C5%A1kova%20\(pie%20chart\).png)

### 2.3.3. Sequence Diagram – Show Statistics (Pie Chart)

![Sequence Diagram](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20DS2.jpg)

### 2.3.4. Activity Diagram – Show Statistics (Pie Chart)

![Activity Diagram](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20DA2.jpg)

### 2.3.5. Class Diagram – Show Statistics (Pie Chart)

![Class Diagram](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20DK2.jpg)

## 2.4. Complete Class Diagram

![Full Class Diagram](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/kompletan%20DK.jpg)

## 2.5. Full Data Model (ERA Diagram)

### Key Entities and Attributes:

**User**

* user\_id (PK)
* username
* password
* email

**Transaction**

* transaction\_id (PK)
* amount
* date
* description
* type
* user\_id (FK)
* category\_id (FK)

**Category**

* category\_id (PK)
* name
* type

**SpendingLimit**

* limit\_id (PK)
* user\_id (FK)
* category\_id (FK)
* amount
* month

**SavingsGoal**

* goal\_id (PK)
* user\_id (FK)
* target\_amount
* deadline
* description

**Report**

* report\_id (PK)
* user\_id (FK)
* month
* year
* total\_income
* total\_expense
* balance

### Relationships:

| Relationship             | Cardinality | Description                              |
| ------------------------ | ----------- | ---------------------------------------- |
| User - Transaction       | 1 - \*      | A user has many transactions             |
| Transaction - Category   | \* - 1      | Each transaction belongs to one category |
| User - SpendingLimit     | 1 - \*      | A user may define multiple limits        |
| SpendingLimit - Category | \* - 1      | Each limit targets one category          |
| User - SavingsGoal       | 1 - \*      | A user may have several goals            |
| User - Report            | 1 - \*      | A user may have several reports          |

![ERA Diagram](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/ERA.jpg)



