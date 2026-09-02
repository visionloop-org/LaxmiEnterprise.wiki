# 📊 Google Sheets Cloud Database Specification

The system uses a centralized Google Spreadsheet as its relational database. The database is titled **`Laxmi Enterprise Database`** and is hosted securely under `visionloop.in@gmail.com`.

---

## 🔗 Cloud Endpoints & IDs

* **Spreadsheet ID**: `1VHvHCOzwzMhkG5K4NfE8BHNF-KGzgG4IVedN-Jr4tCI`
* **Spreadsheet Link**: [Open Database](https://docs.google.com/spreadsheets/d/1VHvHCOzwzMhkG5K4NfE8BHNF-KGzgG4IVedN-Jr4tCI/edit)
* **Apps Script API URL**: `https://script.google.com/macros/s/AKfycbwVjlUPjX59Oy5G7nruqE_5iR5iKy0mevyHZuA0r_twa3UCx0Jc2QkYtMaWBjIwRNx4/exec`
* **Apps Script Project ID**: `1OG48kjlgZg7urhWL6rzdS4-wOuzqnFPF3VElTWBPSN8fazK89OA70Ry3`
* **Drive Root Folder ID**: `17ZL1U_N_AE-F1iP0t31e9-DGZGDNMSFp`

---

## 📑 15 Specialized Data Sheets

```mermaid
erDiagram
    Employees ||--o{ Attendance_Records : "has many"
    Employees ||--o{ Vehicle_Assignments : "assigned in"
    Vehicles ||--o{ Vehicle_Assignments : "transports"
    Vehicles ||--o{ Vehicle_Trips : "executes"
    Contractors ||--o{ Employees : "supplies"
    Attendance_Sessions ||--o{ Attendance_Records : "contains"
    Attendance_Sessions ||--o{ Daily_Payroll : "aggregates"
    Contractors ||--o{ Contractor_Settlements : "billed in"
```

### 1. Master Tables
1. **`Employees`**: Employee ID, Full Name, Category (`Drivers`, `Workers`, `Chalan Men`, `Supervisors`), Status, Phone Number, Contractor Agency, Daily Base Rate (₹), Extra Hours, Incentive, Photo URL, Display Order.
2. **`Vehicles`**: Vehicle Registration ID, Model Name, Seating Capacity, Type (`Bus`, `Traveler`, `Truck`, `Bike`), Operational Status, Assigned Regular Driver.
3. **`Contractors`**: Contractor ID, Agency Name, Contact Person, Phone, Commission Rate (%), Active Labor Count, Settlement Frequency.
4. **`Rates_Config`**: Shift Type, Shift Base Hours, Regular Shift Rate, Overtime Multiplier, Holiday Incentive Bonus.
5. **`Users_Roles`**: User Email, Display Name, Role (`Admin`, `Supervisor`, `Developer`), Active Status.

### 2. Transaction Tables
6. **`Attendance_Sessions`**: Session ID, Shift Date, Shift Name (`Morning`, `Evening`), Supervisor Name, Session Status (`Open`, `Locked`), Lockdown Timestamp.
7. **`Attendance_Records`**: Record ID, Session ID, Employee ID, Status (`On Time`, `Late`, `Absent`), Arrival Time, Overtime Hours, Incentive (₹), Remarks.
8. **`Vehicle_Assignments`**: Assignment ID, Session ID, Employee ID, Vehicle ID, Seat Number, Boarding Time.
9. **`Vehicle_Trips`**: Trip ID, Vehicle ID, Driver Name, Start Time, End Time, Start Odometer, End Odometer, Route Name, Trip Status.
10. **`Daily_Payroll`**: Payroll ID, Session ID, Employee ID, Base Wage, Overtime Pay, Incentive Amount, Penalty Deductions, Net Total Wage.

### 3. Workflow & Maintenance Tables
11. **`Contractor_Settlements`**: Settlement ID, Contractor ID, Period Start, Period End, Total Labor Days, Gross Billed, Agency Commission, Net Payable.
12. **`Extra_Labour_Requests`**: Request ID, Session ID, Supervisor Name, Required Worker Count, Reason, Approval Status (`Pending`, `Approved`, `Rejected`).
13. **`Vehicle_Maintenance`**: Log ID, Vehicle ID, Service Date, Service Type, Workshop Name, Total Cost (₹), Invoiced By.
14. **`Monthly_Summary`**: Month-Year, Total Shift Count, Total Labor Days, Gross Payroll Total, Total Fleet Fuel Cost.
15. **`Audit_Logs`**: Timestamp, User Email, Action Performed, Target Table, Record Key, Previous Value, New Value, Client IP.

---

## 🔌 Apps Script REST API Endpoints

### GET Requests
* `?action=ping`: Health check verifying spreadsheet connectivity.
* `?action=getAll`: Fetches all 14 tabular domains in a single JSON payload.
* `?action=getData&sheet=<sheetName>`: Fetches records from a specific table.
* `?action=checkRole&email=<userEmail>`: Returns user privileges for Google Identity.

### POST Requests
* `action=batchSync`: Atomically updates multiple records across multiple sheets.
* `action=recordAttendance`: Saves individual employee check-in and overtime data.
* `action=assignVehicle`: Updates vehicle seat assignment with capacity validation.
* `action=lockSession`: Locks the shift to prevent further edits.
