# FAQ

## What is AdExcellence?
A web platform for booking and managing advertising hoardings/billboards, with
Advertiser, Hoarding Owner, and Admin roles. It is a final-year (TY BSc-IT) project.

## What is it built with?
ASP.NET Web Forms (C#, .NET Framework 4.7.2) and SQL Server, hosted on MonsterASP.NET.

## Why can't it run on GitHub Pages / Netlify / Vercel?
Those host static or Node/serverless apps. AdExcellence is a compiled .NET Framework
app with a SQL Server backend, so it needs a Windows/IIS host. See [Deployment](Deployment).

## What's the default password for a new account?
New sign-ups use the **mobile number** as the initial password (stored hashed). Users
can change it from the Change Password page.

## I set up hosting but every page returns 404 - why?
The site's runtime is set to .NET Core. Switch it to **.NET Framework 4.8 [v4.0],
Integrated** in the MonsterASP panel. See [Deployment](Deployment).

## Is it secure?
SQL is parameterized, passwords are PBKDF2-hashed, and CodeQL reports 0 open alerts.
See [Security](Security). Note the academic-scope limitations listed there.

## How do I deploy my changes?
Push to `main` - GitHub Actions builds and deploys automatically. See [Deployment](Deployment).

## How do I report a bug or request a feature?
Open an [issue](https://github.com/laveshparyani/AdExcellence/issues) using the templates.
