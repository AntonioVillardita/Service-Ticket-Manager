![](preview%201.png)
![](preview%202.png)
![](preview%203.png)
![](preview%204.png)
![](preview%205.png)
![](preview%206.png)
![](preview%207.png)
![](preview%208.png)
![](preview%209.png)
![](preview%2010.png)
![](preview%2011.png)

# Service Ticket Manager

## Description

My largest personal project to date.

This project originated from the needs of a friend who owns a retail business. The goal was to help him manage a large volume of customer records and service tickets, automating the completion of selected fields while simplifying the remaining operations compared to traditional methods.

Above all, the application was designed to make the entire workflow easier, faster, and more intuitive.

Developed with AI assistance to speed up development, BUT with every part of the code carefully reviewed and analyzed throughout the process.

## Usage Example

### Overview

When launched, the application displays several input fields and controls. To make the workflow easier to understand, I'll explain them by dividing the interface into different functional areas.

### Mode Display

Directly below the Header, you will find a display initially showing:

No active mode...

This area indicates which mode the application is currently operating in. Its purpose is to make the interface more intuitive and help prevent potential errors during operation.

The available modes are:

- No active mode...
- New Customer Registration
- New Ticket Creation
- Edit Customer Information
- Edit Ticket Information

### Customer Information Fields & New Customer Registration

The main body of the application contains several input fields, listed in the following order:
- Full Name
- Mobile Phone
- Email
- VAT Number
- Address

These fields are used to register a customer's personal and business information.

Only Full Name and Mobile Phone are mandatory for customer registration. All other fields are optional.

Once you start entering the customer's information, you will notice that the Mode Display automatically changes to indicate the current operation.

You can then save the information by clicking the only button at the top that becomes highlighted with a dark blue glow: the User button, featuring a user icon with a plus sign and a pencil.

This button is used to register a new customer.

### Searching & Editing Existing Customer Information

After registering a customer, you can search for them using the search bar located in the upper-left corner, labeled "Search Registered Customer".

The search functionality is highly flexible:
- Accepts numerical input.
- Supports both uppercase and lowercase letters, regardless of how the information was originally entered.
- Allows searching by first name only or last name only.
- Supports partial matches, meaning you can search using just a few letters.
- Also works with company names and other registered customer information.

Once you click the name of the desired customer, all their information is automatically loaded into the corresponding customer fields.

You will also notice that the Mode Display changes accordingly.

You can now make any desired changes, but ONLY to the customer's personal and business information.

After completing the modifications, click the highlighted User button at the top (the user icon with a plus sign and a pencil) to confirm and save the changes.

This button now updates the information of an already registered customer rather than creating a new record.

### Ticket Creation Fields

The remaining fields in the main interface are dedicated to Ticket Creation:
- Subject
- Assigned To
- Status
- Customer Request
- Work Performed
- Customer Deposit
- Total Amount Due

The mandatory fields follow these rules:
- Subject, Assigned To, and Status are always required.
- At least one of Customer Request or Work Performed must be completed.
- At least one of Customer Deposit or Total Amount Due must be completed.

In other words, for each pair of fields, ONLY ONE of the two is mandatory.

Once all required fields have been completed, you will notice that the Mode Display changes and the button in the bottom-right corner, featuring an eye icon, becomes clickable.

This button opens a document-style preview of the ticket, allowing you to review all the information before issuing it.

On the right-hand side of the preview window, you will find three additional buttons:
1. Edit: Returns to the previous screen so you can modify the ticket information.
2. Print: Prints the document in A4 format, confirms the entered information, and issues the ticket.
3. CONFIRM: Issues the ticket without printing the document.

Alternatively, you can return to the application's Home screen and use the TICKET button located at the bottom center.

When this button becomes highlighted in blue, clicking it confirms the ticket data and completes the ticket issuance process without printing.

Once issued, the ticket information is also appended as a new row to the Tutti_i_Ticket.xlsx file.

### Ticket History

Clicking the Clock icon in the upper-right corner opens the Ticket History window.

This window displays ALL previously issued tickets, including their corresponding information under the respective columns, such as:
- SUBJECT
- DATE
- CUSTOMER
- ASSIGNED TO
- REQUEST NUMBER
- STATUS
- REQUEST
- WORK PERFORMED
- DEPOSIT
- TOTAL

At the top, you will find a flexible search bar similar to the one available on the Home screen.

Next to it, there is a dropdown menu that acts as a search filter, allowing you to filter tickets by their current status and reduce the number of displayed results.

The ticket table is divided into multiple pages, displaying 10 tickets per page.

At the bottom of the window, you will find the navigation controls, with the current page number displayed in the center.

Each ticket row has two different interaction areas:
1. Ticket Editing: Clicking anywhere on a row, except for its last column, returns you to the Home screen and loads the selected ticket's information, allowing you to modify an already issued ticket.
2. Ticket Preview: Clicking the Preview button in the last column, labeled ACTIONS, opens a document-style preview of the selected ticket. You can also print it directly using the available print button.

### Manual & Automatic Backups

The application also includes a dedicated Backup feature.

Backups are performed in two ways:
- Automatic Backup: Once a week, every Tuesday.
- Manual Backup: Whenever needed, using the button located in the bottom-left corner of the Home screen. Its icon features a stack of disks with a small clock on the right.

The backup process creates a folder named Backup_DB in the following directory:
C:\Users\USERNAME\Music

The following files are copied into that folder:
1. Tutti_i_Ticket.xlsx
2. clienti.db
3. ticket.db
4. counter_TKT.txt

## Technical Structure

The application automatically creates and manages several files and directories.

### Initial File Creation

When the application starts, it creates the following files and folders if they do not already exist. Their creation is reported through a popup notification:
1. files – Main application data directory.
2. clienti.db – Customer database.
3. ticket.db – Ticket database.
4. counter_TKT.txt – Ticket numbering counter.

### Excel History File

After the first ticket is issued, the application creates:

Tutti_i_Ticket.xlsx

This file is generated inside the files directory and contains the complete Excel history of all previously issued tickets.

### Backup System

The application supports both weekly automatic backups (every Tuesday) and manual backups through the dedicated button.

The backup process creates the Backup_DB directory at:
C:\Users\USERNAME\Music

The following files are copied into it:
1. Tutti_i_Ticket.xlsx
2. clienti.db
3. ticket.db
4. counter_TKT.txt

After the first successful manual or automatic backup, the application also creates:
ultimo_backup.txt

This file is stored inside the files directory and keeps track of the latest backup information.

### Database Management

Customer information is stored in:
clienti.db

Ticket information is stored in two separate locations:
- ticket.db – Used by the application to retrieve and display tickets in the internal Ticket History.
- Tutti_i_Ticket.xlsx – An Excel-based record containing all issued tickets.

### Main Features

- Ticket Preview: Allows you to preview a ticket as a document before officially issuing it.
- New Ticket Creation: Allows you to create a ticket from scratch by manually entering all the required information.
- Customer Data Retrieval: Allows you to load existing customer information directly from the database, provided the customer has already been registered.
- Ticket Editing: Allows you to retrieve and modify information belonging to an already issued ticket.
- Customer Information Editing: Allows you to retrieve and modify the personal and business information of an already registered customer.
- Ticket History: Includes a dedicated table displaying all previously issued tickets and their corresponding information.
- Excel Integration: Automatically maintains an Excel spreadsheet containing the complete history of issued tickets.
- Automatic Backups: Performs scheduled weekly backups every Tuesday.
- Manual Backups: Allows you to create backups whenever needed through the dedicated interface button.

## Installation

**IMPORTANT**: You must have Microsoft Office installed and configured as the default application for the supported spreadsheet and document operations.

The ticket_template.xlsx file is **MANDATORY** and must be placed inside the files directory.

**Python v3.11 or later is required.**  
[Update](https://www.python.org/downloads/)

**Install Everything at Once:**
```
pip install customtkinter CTkMessagebox CTkTable PyMuPDF pywin32 openpyxl Pillow
```

**Install the CustomTkinter GUI framework:**  
```
pip install customtkinter
```

**If you already have it installed, update it using:**
```
pip install customtkinter --upgrade
```

**Install Pillow to display icons and document previews:**
```
pip install pillow
```

**Install CTkMessagebox to display popup notifications and warning messages:**
```
pip install CTkMessagebox
```

**Install CTkTable to display the ticket history table:**
```
pip install CTkTable
```

**Install PyMuPDF to handle PDF conversion and reading, allowing document previews to be displayed:**
```
pip install PyMuPDF
```

**Install openpyxl to read and write Excel files:**
```
pip install openpyxl
```

**Install pywin32 to interact with Windows applications, handle Excel-to-PDF conversion, and send print commands:**
```
pip install pywin32
```
