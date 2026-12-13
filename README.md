# Student Information Management System

A Windows desktop application for managing student records, user accounts, and activity logs. Built with C# and .NET 9 (Windows Forms), using a Microsoft Access database (`.accdb`).

> Requirement for **SIA** (Systems Integration and Architecture).

## Note to Sir Lagaya

Good day, Sir Lagaya!

We would like to inform you that we no longer have an exam for SIA. Instead, we are submitting our Student Information Management System, which we developed for our EDP subject, as our final output. The complete source code is available in this GitHub repository so it can be easily reviewed.

The README contains the system description, its features, and step-by-step instructions on how to run it. If you have any questions about the system or would like us to explain or demonstrate any part of it, we are more than willing to do so.

Thank you very much, Sir, for your guidance and patience throughout the semester. We hope our submission meets your expectations, and we apologize for any shortcomings. We truly appreciate everything you have taught us.

Respectfully,

## Group Members

| Name |
|------|
| Morales, Derick M. |
| Nuevo, Kervin P. |
| Paray, Carlo James L. |
| Recto, Jeo Paul O. |
| Rolda, Jay Isaac |

## Features

- **Login system** with secure password hashing (PBKDF2-SHA256, 100,000 iterations, per-user salt)
- **Role-based access**: Super Admin (SA), Admin (A), and User (U)
- **Student records management**: add, edit, view, and search students
- **Student number validation** (format: `2026-00123`) and contact number validation (11 digits, starts with `09`)
- **Program, year level, and enrollment status** tracking (BSIT, BSCS, BSCpE, BSIS, BSBA, BSED; Regular, Irregular, On Leave, Graduated)
- **Dashboard summary**: total students, regular students, and graduated students
- **QR code generation** for each student record
- **User management** for creating and managing system accounts
- **Audit log** that records user actions for accountability

## Technologies Used

- C# / .NET 9 (Windows Forms)
- Microsoft Access Database (`.accdb`) via `System.Data.OleDb`
- QRCoder (QR code generation)
- Visual Studio 2022 / 2026

## Project Structure

```
StudentInfoSystem/
├── Core/            
├── Forms/          
├── UI/               
├── Resources/       
├── Properties/      
├── Program.cs        
└── StudentInfoSystem.sln
```

## How to Run

1. Install the **.NET 9 SDK** and **Visual Studio** with the **.NET desktop development** workload.
2. Install the **Microsoft Access Database Engine** (required for `.accdb` support through OleDb).
3. Clone the repository:
   ```bash
   git clone https://github.com/derzky033-gif/EDPProject.git
   ```
4. Open `StudentInfoSystem/StudentInfoSystem.sln` in Visual Studio.
5. Press **F5** (or click **Start**) to build and run the application.
6. On the first run, the system creates the database and the first registered account becomes the **Super Admin**.

## Default Notes

- Passwords must be at least 6 characters.
- Usernames must be at least 4 characters with no spaces.

---

*Developed by Derick*
