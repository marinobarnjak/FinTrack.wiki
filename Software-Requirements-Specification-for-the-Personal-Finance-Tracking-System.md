## Software Requirements Specification for the Personal Finance Tracking System

**Course:** Software Engineering  
**Academic Year:** 2024/2025  
**Author:** Marino Barnjak  
**Date:** March 24, 2025

## 1. Introduction

### 1.1 Purpose

This document represents the software requirements specification for the Personal Finance Tracking System, primarily intended for students who are managing their personal finances independently for the first time. The specification is based on an analysis of personal spending problems and the need for users to have a clear overview of their income, expenses, and savings opportunities.

The goal of this document is to serve as a guide for all participants involved in developing the software solution—from designers and developers to testers and project managers—by clearly defining the system's functionalities and goals.

### 1.2 Scope

The software solution, FinTrack, is designed as a desktop application that enables students to manage their personal finances easily and efficiently. It is intended for students who want to track their income, expenses, spending by categories, and financial habits over time.

FinTrack is a completely new solution and provides users with the ability to:

- Enter and categorize income and expenses  
- View financial data and statistics  
- Set spending limits and savings goals  
- Track financial history

The application will not include advanced features such as automatic bank synchronization, investment tracking, or shared budgets.

It is expected that FinTrack will significantly improve everyday financial management by offering better spending insights, promoting savings awareness, and helping users make smarter financial decisions.

### 1.3 Definitions, Acronyms, and Abbreviations

- **FinTrack** – name of the personal finance tracking software.  
- **Income** – all financial inflows such as scholarships, student jobs, gifts, etc.  
- **Expenses** – all financial outflows such as food, rent, utilities, entertainment, transportation.  
- **Expense Category** – predefined or user-defined labels grouping expenses (e.g., food, transport, entertainment).  
- **Spending Limit** – amount set by the user as the upper limit for spending within a category or time frame.  
- **Savings Goal** – desired amount the user aims to save within a given time period.

### 1.4 References

1. Document \"User Requirements – Personal Finance Tracking Software\"  
2. Document \"2.2 Guidelines for Writing Requirements\"  
3. IEEE 830-1998 – Recommended Practice for Software Requirements Specifications [Online]

### 1.5 Document Structure

**Chapter 2 – General Description**  
Describes the system context, high-level functionalities, system users, constraints, assumptions, and dependencies.

**Chapter 3 – Specific Functional Requirements**  
Lists all functional requirements related to data entry, display, processing, and storage.

**Chapter 4 – Non-Functional Requirements**  
Covers UI design, performance, security, and technical constraints.

**Chapter 5 – UI Sketches**  
Presents screen mockups to illustrate user interface and interaction.

---

## 2. General Description

### 2.1 Product Perspective

FinTrack is designed as a standalone desktop application. It is a completely new software product created to solve the problem of managing personal finances.

All data entry and processing is handled locally within the application.

FinTrack is compatible with Windows 10 and later, and macOS Big Sur and later. It uses a local SQLite database to store user data, including income, expenses, financial categories, savings goals, and other records.

### 2.2 Product Functions

FinTrack users expect the following features:

- View list of all recorded income and expenses  
- Add new income or expense  
- Generate monthly spending reports  
- Show expense distribution by category (pie chart)  
- Set spending limits by category  
- Set savings goals  
- View financial history  
- User login

### 2.3 User Characteristics

FinTrack is intended for students who want to monitor their personal finances.

Target users have basic to intermediate digital skills and are regular users of digital tools. No technical background is required, and the app is designed to be simple and intuitive. It is expected that users will use the app regularly, either daily or weekly, depending on their financial activity.

### 2.4 Constraints

Because FinTrack handles personal financial data (income, expenses, savings), the application stores all data locally. It does not use an internet connection or external services.

Due to the app’s limited scope and local functionality, no critical security risks or complex integrations are expected. Current personal computer specifications (Windows/macOS) are more than sufficient to run the application smoothly.

### 2.5 Assumptions and Dependencies

The system is based on a single-user model where each student tracks their finances locally. It is assumed that users' financial behavior patterns remain stable and no major changes requiring adjustments to the requirements will occur during the development period.

It is also assumed that no significant changes will take place in operating systems (Windows/macOS) or technologies (e.g. SQLite) that would impact the application’s operation. If such changes occur, some requirements might need adjustments.

Since the application does not interact with external systems or regulatory bodies, no legal or technical changes are expected to affect the current development.

### 2.6 Other

No additional elements requiring special elaboration.

---

## 3. FUNCTIONAL REQUIREMENTS

| ID | Requirement | Justification | Verification Method | Priority [1–5] | Source |
|----|-------------|----------------|----------------------|----------------|--------|
| FZ-1  | The system will allow users to view a list of recorded income and expenses. | Users need a clear overview of past transactions to analyze spending and plan finances. | After entering data, users can view the list in table or list format. | 1 | User requirement – student |
| FZ-2  | The system will allow users to add new income or expenses. | Recording transactions is essential functionality. | After submitting a form, the new record is shown in the list. | 1 | User requirement – student |
| FZ-3  | The system will show a pie chart displaying expenses by category. | Visual representation helps users better understand spending habits. | After adding expenses in multiple categories, the pie chart must show category distribution. | 2 | User requirement – student |
| FZ-4  | The system will allow users to set spending limits for specific categories. | Limits help users control costs and avoid overspending. | The app alerts users when the limit is exceeded. | 2 | User requirement – student |
| FZ-5  | The system will allow users to define savings goals over a time period. | Setting goals encourages better financial planning. | The app displays savings progress. | 3 | User requirement – student |
| FZ-6  | The system will show the user's financial history. | Reviewing past months helps users identify habits and trends. | Users can select a date range to view past transactions. | 3 | User requirement – student |
| FZ-7  | The system will include a login form for users. | Login helps protect data and enables possible future multi-user support. | The system shows the main screen only after successful login. | 4 | User requirement – student |
| FZ-8  | The system will generate a monthly expense report. | The report will include totals, category summaries, and comparisons across months with tables and charts. | After data entry, a full report view is available. | 1 | User requirement – student |

### 3.1 Requirements Implementation Plan

In the initial version of FinTrack, the following features will be implemented:

- FZ-1 – View list of all income and expenses  
- FZ-2 – Add new income or expense  
- FZ-3 – Show pie chart of expenses by category  
- FZ-4 – Set spending limits by category  
- FZ-6 – View financial history  
- FZ-7 – User login

In later versions, the following features will be implemented:

- FZ-5 – Set savings goals  
- FZ-8 – Generate monthly reports

Future upgrades under consideration:

- Multi-user mode  
- Cloud synchronization  
- Export to PDF/Excel  
- Advanced analytics and spending predictions

---

## 4. NON-FUNCTIONAL REQUIREMENTS

### 4.1 User Interface

- NFZ-1 – GUI-based interaction  
- NFZ-2 – Minimalist and modern design suited to students  
- NFZ-3 – Simple color scheme and clean controls for better readability

### 4.2 Usability

- NFZ-4 – Fast and easy input through a clear form  
- NFZ-5 – Clear labels and icons for intuitive use  
- NFZ-6 – No technical knowledge required

### 4.3 Performance

- NFZ-7 – Data display and storage within 2 seconds  
- NFZ-8 – Uses a local database, no internet required

### 4.4 Platform and Environment

- NFZ-9 – Works on Windows 10+ and macOS Big Sur+

### 4.5 Security and Privacy

- NFZ-10 – All data is stored locally; no third-party sharing

### 4.6 Other

No additional non-functional elements identified.

---

## 5. UI Sketches

### 5.1 Login Screen

![Login Screen](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/00b2fe95134c89442abcd5b41960d6d31fa32e55/Documentation/Prijava%20korisnika.png)

### 5.2 New Entry

![New Entry Screen](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/00b2fe95134c89442abcd5b41960d6d31fa32e55/Documentation/Novi%20unos.png)

### 5.3 Expense Statistics (Pie Chart)

![Expense Statistics Pie Chart](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/00b2fe95134c89442abcd5b41960d6d31fa32e55/Documentation/Statistika%20tro%C5%A1kova%20(pie%20chart).png)
