# Student Information Management System

A Windows desktop application for managing student records, user accounts, and activity logs. Built with C# and .NET 9 (Windows Forms), using a Microsoft Access database (`.accdb`).

> Requirement for **SIA** (Systems Integration and Architecture).

# A Message of Appreciation to Sir Lagaya

Good day, Sir Lagaya!

First and foremost, we would like to express our sincere gratitude and appreciation for your consideration and understanding. On behalf of our group, we are truly thankful for the opportunity you have given us regarding our SIA subject. We really appreciate your decision to make our existing system project from our EDP subject as our final examination requirement instead of having another traditional written exam.

Honestly, malaking bagay po ito para sa amin, especially ngayong marami na rin kaming academic responsibilities and requirements to complete. Your consideration has helped lessen some of the pressure that we are experiencing as students. Hindi lang po namin ito nakikita as a way to avoid another examination, but also as an opportunity to present something that we have actually worked hard on and developed throughout our EDP subject.

Through this project, we were able to apply our knowledge, skills, teamwork, and effort in developing a Student Information Management System. We know that our system may still have some limitations and areas for improvement, but we are proud of what we have accomplished as a group. We are also grateful that you allowed us to use this project as a way to demonstrate our learning in connection with our SIA subject.

Thank you so much, Sir, for being considerate and understanding of our situation. Sometimes, simple considerations like this mean a lot to students, especially when we are doing our best to fulfill all our academic responsibilities. We genuinely appreciate the opportunity and the trust you have given us.

We hope that our submitted project meets your expectations. We will make sure to properly upload our system to GitHub and provide you with the necessary access to review our work.

Once again, thank you very much, Sir Lagaya, for your kindness, patience, and consideration. We truly appreciate everything, and we wish you continued success in your teaching career.

**Respectfully,**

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
