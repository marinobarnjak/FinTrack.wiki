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

![Use Case Sketch](https://github.com/marinobarnjak/FinTrack/blob/main/Documentation/skica%20UC1.jpg)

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

![New Entry Sketch](https://github.com/marinobarnjak/FinTrack/blob/main/Documentation/Novi%20unos.png)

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

![Sequence Diagram](https://github.com/marinobarnjak/FinTrack/blob/main/Documentation/skica%20DS1.jpg)

### 2.2.4. Activity Diagram – Enter Income or Expense

This activity diagram shows steps executed by user and system in **Enter income or expense** use case.

Swimlanes:

* **Student:** initiates and inputs data
* **System:** processes input and responds

![Activity Diagram](https://github.com/marinobarnjak/FinTrack/blob/main/Documentation/skica%20DA1.jpg)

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

![Class Diagram](https://github.com/marinobarnjak/FinTrack/blob/main/Documentation/skica%20DK1.jpg)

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

The following screen is part of the use case **Display Statistics (pie chart)**.

### **Sketch – Expense Statistics**

The user is shown a pie chart that visualizes the proportion of expenses by category for the selected time period.  
Each sector of the chart displays the percentage that a given category (e.g., Food and Drink, Housing, Transportation) represents in the total expenses.

The sketch includes:
- Title “Expense Statistics (pie chart)”  
- Percentage display for each category  
- Colors and labels that visually distinguish the categories

**Screen preview:**

![Pie Chart UI](https://github.com/marinobarnjak/FinTrack/blob/main/Documentation/Statistika%20tro%C5%A1kova%20(pie%20chart).png)

### 2.3.3. Sequence Diagram – Show Statistics (Pie Chart)

The sequence diagram shows the communication between participants and system components during the execution of the use case **Display Statistics (pie chart)**.

**Brief Description:**

1. The student initiates the statistics view by opening the appropriate module.  
2. The UI displays a time period selector, and the user chooses the desired month/year.  
3. The Controller sends a request to the Statistics Service, which communicates with the database.  
4. The system retrieves all transactions for the selected period and calculates the category shares.  
5. Based on the results, the system displays the pie chart or a message indicating that no data is available.

**Alternative Flow:**

If there is **no data** for the selected period, the system returns a message instead of displaying the chart.

**Sequence Diagram:**

![Sequence Diagram](https://github.com/marinobarnjak/FinTrack/blob/main/Documentation/skica%20DS2.jpg)

### 2.3.4. Activity Diagram – Show Statistics (Pie Chart)

The activity diagram shows the flow of activities that occur during the use case **Display Statistics (pie chart)**.  
The user opens the statistics module, selects a time period, and the system retrieves the relevant data and displays either a pie chart or a message indicating that no data is available.

**Main Activity Flow:**

1. Open the statistics module  
2. Display time period selection menu  
3. Select time period  
4. Retrieve data from the database  
5. Branch based on result:  
   - If data exists:  
     - Calculate category shares  
     - Display pie chart  
   - If no data:  
     - Show message: "No data to display"

**Activity Diagram:**

![Activity Diagram](https://github.com/marinobarnjak/FinTrack/blob/main/Documentation/skica%20DA2.jpg)

### 2.3.5. Class Diagram – Show Statistics (Pie Chart)

The class diagram shows the static structure of the system for the use case **Display Statistics (pie chart)**.  
It includes all relevant entities and their relationships required to retrieve and present statistical data to the user.

**Classes:**

- **Student**: the user who initiates the statistics display.  
- **Transaction**: user's financial activity containing amount, date, description, and category reference.  
- **Category**: grouping to which the transaction belongs (e.g., Food, Transport).  
- **StatisticsService**: service class that retrieves and processes data for the pie chart.  
- **Statistics**: result of processing; contains month, year, and calculated category shares.  
- **Database**: layer enabling access to stored transactions.

**Cardinalities:**

- One **Student** has many **Transactions** (`1 - *`)  
- Each **Transaction** belongs to exactly one **Category** (`* - 1`)  
- **StatisticsService** uses one **Database** (`1 - 1`)  
- **StatisticsService** generates at most one **Statistics** per request (`1 - 0..1`)

**Class Diagram:**

The complete class diagram shows all relevant classes used in the following use cases:
- **UC1 – Enter Income or Expense**  
- **UC2 – Display Statistics (Pie Chart)**

The diagram illustrates the relationships between users, transactions, categories, the service layer, the database, and generated reports.

**Classes:**

- **User**: represents the application user; can have multiple transactions.  
- **Transaction**: contains all data related to a financial activity (amount, date, description, type, category).  
- **Category**: groups transactions by type (e.g., Food, Transport); allows category management.  
- **StatisticsService**: core service responsible for retrieving data and generating reports and statistics.  
- **Report**: contains statistical summaries of income and expenses for a specific time period.  
- **Database**: mediates access to stored data (transactions).

**Cardinalities:**

- One **User** can have many **Transactions** (`1 - *`)  
- Each **Transaction** belongs to exactly one **Category** (`* - 1`)  
- **StatisticsService** uses one **Database** (`1 - 1`)  
- **StatisticsService** generates at most one **Report** (`1 - 0..1`)

**Diagram:**

![Class Diagram](https://github.com/marinobarnjak/FinTrack/blob/main/Documentation/skica%20DK2.jpg)

## 2.4. Complete Class Diagram

![Full Class Diagram](https://github.com/marinobarnjak/FinTrack/blob/main/Documentation/kompletan%20DK.jpg)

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

![ERA Diagram](https://github.com/marinobarnjak/FinTrack/blob/main/Documentation/ERA.jpg)



