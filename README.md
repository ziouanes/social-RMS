# Social RMS - Payment Tracking

A Windows desktop application for tracking the instalment payments (versements) made by each person in a program, and the validation status of three steps for each file: land purchase, registration and authorization. It prints per-person and global payment statements. The interface is in French and built with DevExpress WinForms.

## Features

- **Person lookup**: pick a person (French and Arabic name, CNE) from a searchable list
- **Payment history**: grid of the selected person's payments with the payment name, amount, total amount due and payment type
- **Progress tracker**: a step progress bar shows the status of the three steps ("achat de terrain", "Enregistrement", "autorisation") as pending, validated or cancelled
- **New payment**: record a payment (first, second, third or last instalment) with its amount and the step it belongs to
- **Delete a payment** with the Delete key, after confirmation
- **Printable statements** (DevExpress XtraReports), grouped by person with name, CNE and total amount:
  - Global statement for everyone
  - People who have completed all three steps ("Versement")
  - People who still have a step pending ("Non Versement")
- Loading splash screen and toast notifications

## Tech Stack

- C# / .NET Framework 4.5.2 (Windows Forms)
- DevExpress WinForms 20.1 (Grid, Editors, Step Progress Bar, XtraReports, Toast Notifications)
- Dapper 1.50.2 and ADO.NET (`System.Data.SqlClient`)
- Microsoft SQL Server

## Project Structure

```
social-RMS.sln
social-RMS/
├── Program.cs           # Entry point and database connection
├── Form1.cs             # Main window: person lookup, payment grid, step progress
├── versements.cs        # New payment form
├── form print.cs        # Choice of statement to print
├── XtraFormprint.cs     # Report preview window
├── XtraReportPRINT.cs   # Statement report
├── WaitFormsplach.cs    # Loading splash screen
├── person.cs, versement.cs, personprint.cs   # Data classes
└── Resources/           # Icons
```

## Getting Started

### Prerequisites

- Windows with Visual Studio
- .NET Framework 4.5.2
- DevExpress WinForms 20.1 (licensed)
- Microsoft SQL Server with the application database (tables `Person`, `versements` and `versement_type`). The database script is not included in this repository.

### Build and run

1. Open `social-RMS.sln` in Visual Studio.
2. Restore the NuGet packages (Dapper).
3. In `social-RMS`, copy `social-RMS/connectionStrings.example.config` to `social-RMS/connectionStrings.config` and put your own SQL Server server, database and credentials in it. `connectionStrings.config` is ignored by git, so the password stays on your machine.
4. Build and run the project.

## Usage

1. Select a person in the lookup field to load their payments and step status.
2. Click **nouveau versement** to record a new payment.
3. Select a row and press **Delete** to remove a payment.
4. Click **Imprimer Etat** and choose the global, completed ("Versement") or pending ("Non Versement") statement.
