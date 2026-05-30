# Receipt-Manager-System
Student receipt and record management system built with HTML , CSS ,JavaScript , and Google Sheets Integration
# SOS AI Techno Solutions – Receipt Management System

A web-based student and receipt management system designed for training institutes and academies. The application allows administrators to manage student records, generate fee receipts, track payments, and store data directly in Google Sheets.

## Features

### Student Management
- Add new students
- Edit student details
- Delete students
- Search students by name or mobile number
- Filter students by batch and payment status

### Fee Management
- Record course fees
- Track advance payments
- Calculate GST automatically
- Calculate outstanding balance
- Display payment status:
  - Paid
  - Partial
  - Due

### Receipt Generation
- Auto-generate receipt numbers
- Printable receipt format
- Download as PDF using browser print option
- View receipt history

### Dashboard
- Total students
- Total collections
- Pending payments
- Batch-wise analytics
- Recent receipts overview

### Google Sheets Integration
- Stores all student records
- Stores all receipts
- Acts as a cloud database
- No traditional database required

---

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JS)
- Google Sheets API
- Google Apps Script

---

## Project Structure

```
project/
│
├── index.html
├── README.md
│
└── Google Sheets
    ├── Students Sheet
    └── Receipts Sheet
```

---

## Student ID Format

Student IDs are automatically generated using:

```
DDMMYYYYHHMMSS
```

Example:

```
30052026174530
```

Where:

- DD = Day
- MM = Month
- YYYY = Year
- HH = Hour
- MM = Minute
- SS = Second

---

## Receipt Number Format

```
RCP-1001
RCP-1002
RCP-1003
```

Generated automatically for every new student registration.

---

## Google Sheets Setup

### Step 1: Create Google Sheet

Create a spreadsheet with two sheets:

#### Students

Columns:

```
id
name
mobile
email
batch
course
duration
joindate
paymode
fee
advance
service
other
notes
```

#### Receipts

Columns:

```
receiptNo
studentId
date
```

---

### Step 2: Create Google Apps Script

Open:

Extensions → Apps Script

Paste your Apps Script code.

Deploy as:

```
Web App
```

Access:

```
Anyone
```

Copy the deployment URL.

---

### Step 3: Update API URL

Replace:

```javascript
const API_URL = 'YOUR_APPS_SCRIPT_URL';
```

With your deployed Apps Script URL.

---

## Running the Project

### Clone Repository

```bash
git clone https://github.com/yourusername/sos-ai-receipt-manager.git
```

### Open Project

```bash
cd sos-ai-receipt-manager
```

Open:

```bash
index.html
```

or run using VS Code Live Server.

---

## Screenshots

### Dashboard
- Student statistics
- Collection summary
- Batch performance

### Student Management
- Add/Edit/Delete students
- Search and filter records

### Receipt View
- Professional printable receipt
- GST calculations
- Balance tracking

---

## Future Enhancements

- User authentication
- Role-based access
- PDF export
- WhatsApp receipt sharing
- Email receipt delivery
- Attendance management
- Course management module

---

## Developed For

SOS AI Techno Solutions

AI Academy & Training Management System

---

## License

This project is developed for educational and business management purposes.

© SOS AI Techno Solutions. All Rights Reserved.
