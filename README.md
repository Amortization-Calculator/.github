# 📊 Amortization Calculator App

A multi-module financial simulation app built with **Flutter** that provides advanced mortgage and leasing calculations, with PDF & Excel report generation.

This app simulates real-world banking scenarios including affordability analysis, amortization schedules, leasing contracts, and exportable reports.

---

## 🎥 Demo Video

📹 Watch the full demo here:  
[Demo Video](https://drive.google.com/file/d/1s-b8vf0A5tjyVnRBt1Uh9syQzyAG0_o4/view?usp=drivesdk)

---

## 🚀 Features

### 🔐 Authentication
- User Registration
- User Login
- Form validation
- Session handling

### 🌐 Internet Connectivity Handling
- Detects internet connection status
- Automatically resumes functionality once connection is restored
---

## 🏠 Mortgage Calculator (By Unit Price)

### User Inputs
- Unit price
- Down payment
- Interest rate
- Loan duration

### Outputs
- Financing amount
- Monthly installment
- Expected gross salary
- Gross receivable
- Full amortization breakdown

### 📄 Export
- Generate detailed PDF mortgage report
- Share report file

---

## 💼 Mortgage Calculator (By Salary)

### User Inputs
- Monthly salary
- Interest rate
- Loan duration

### Outputs
- Affordable unit price
- Down payment amount
- Financing amount
- Monthly installment
- Gross receivable

### 📄 Export
- Generate structured PDF pre-approval report
- Share report file

---

## 🚗 Advanced Leasing Calculator

### User Inputs
- Amount financed
- Asset cost
- Number of years
- Interest rate
- Grace period
- Residual amount
- Rental per year
- Payment type:
  - In Advance
  - In Arrears

### Outputs
- Rental value per year
- Financing ratio
- Monthly payment schedule

### 📊 Export Options
- Excel sheet with full monthly payment schedule
- PDF leasing report
- Share generated files

---

## 🧮 Financial Modeling

Additional financial logic includes:
- Grace period handling
- Residual value adjustments
- Reverse affordability calculations
- Advance vs arrears payment modeling

---

## 🏗 Architecture

Built using **MVC (Model–View–Controller)**:

- **Model** → Financial algorithms & data models
- **View** → Flutter UI
- **Controller** → Business logic & state handling

Ensures:
- Clean separation of concerns
- Maintainable structure
- Scalable design

---

## 🛠 Tech Stack

- Flutter
- Dart
- MVC Architecture
- PDF Generation
- Excel Export
- File Sharing
- Internet Connectivity Detection

Amortized loans are calculated using:

```math
M = P * ( r * (1 + r)^n ) / ( (1 + r)^n - 1 )
