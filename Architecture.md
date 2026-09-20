# Architecture

AdExcellence is a classic **ASP.NET Web Forms** application: each page is an
`.aspx` file with a C# code-behind (`.aspx.cs`), sharing master pages per role.

## Master pages (layouts)

| Master | Used by |
| --- | --- |
| `BeforeLogin.Master` | Public pages (home, sign-up, login, about, contact) |
| `MasterUser.Master` | Advertiser (user) pages |
| `HOwner.Master` | Hoarding Owner pages |
| `Admin.Master` | Administrator pages |

## Key pages

- **Public:** `home.aspx`, `SignUpU.aspx` (advertiser), `SignUpH.aspx` (owner),
  `Login.aspx`, `ForgotPassword.aspx`, `AboutUs.aspx`, `ContactUs.aspx`,
  `FAQ.aspx`, `PrivacyPolicy.aspx`
- **Advertiser:** `UserProfile.aspx`, `Products.aspx`, `HoardingSummary.aspx`,
  `Payment.aspx`, `PaymentSuccessful.aspx`, `UserReport.aspx`
- **Hoarding Owner:** `HProfile.aspx`, `LocationDetails.aspx`,
  `HoardingDetails.aspx`, `HoardingReport.aspx`, `HOwnerReport.aspx`
- **Admin:** `VerifyAccount.aspx`, `Reports.aspx`, `BookingReport.aspx`
- **Shared:** `AdminChangePassword.aspx`, `HChangePassword.aspx`, `Error.aspx`

## Data access

- Direct ADO.NET (`SqlConnection`, `SqlCommand`, `SqlDataAdapter`) against SQL Server.
- **All queries are parameterized** (`SqlParameter`) - no string concatenation.
- Password hashing lives in `App_Code/SecurityHelper.cs` (PBKDF2).

## Configuration

- `Web.config` holds connection strings (password injected at deploy time),
  a fixed `machineKey`, security headers, a default document, and a custom error page.
- See [Security](Security) and [Deployment](Deployment).
