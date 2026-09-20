# Getting Started

## Prerequisites

- **Visual Studio 2022/2026** (Community is free) with the *"ASP.NET and web development"* workload
- **SQL Server** + **SQL Server Management Studio (SSMS)**
- **.NET Framework 4.7.2**

## Run locally

1. **Clone and open**
   ```bash
   git clone https://github.com/laveshparyani/AdExcellence.git
   ```
   Open `AdExcellence.sln` in Visual Studio.

2. **Set up the database**
   - Create a database named `adexcel` in SQL Server.
   - Import the schema and data (see [Database Schema](Database-Schema)).
   - Make sure `Login.Password` is `varchar(255)` so password hashes fit.

3. **Configure the connection string**
   - In `AdExcellence/Web.config`, replace the `LAVESH` placeholder in the
     connection strings with your local SQL password (or use
     `Integrated Security=True` for local Windows auth). **Do not commit real secrets.**

4. **Run**
   - Press **F5**. The app opens at `home.aspx`.

## Default accounts / login

- Passwords are stored **hashed** (PBKDF2). New sign-ups use the mobile number as
  the initial password.
- Existing/seeded accounts with plain-text passwords still work via a
  backward-compatible verification fallback.

## Build notes

- The project targets **.NET Framework 4.7.2** and builds with MSBuild.
- The site must run under the **.NET Framework** runtime (not .NET Core) - see
  [Deployment](Deployment).
