# Deployment

Live at **http://adexcellence.runasp.net/** on **MonsterASP.NET** (free plan).
Full details are in [HOSTING.md](https://github.com/laveshparyani/AdExcellence/blob/main/HOSTING.md).

> A .NET Framework Web Forms app **cannot** be hosted on GitHub Pages/Netlify/Vercel -
> it needs a Windows/IIS host with SQL Server.

## One-time host setup

1. Create a free MonsterASP **website** (subdomain) and a free **MSSQL database**.
2. **Set the runtime to .NET Framework 4.8 [v4.0], Integrated** in the panel.
   ⚠️ The default is a .NET Core runtime, under which every `.aspx` returns 404.
3. Import the database (Generate Scripts → schema + data → Import SQL).

## CI/CD auto-deploy

Every push to `main` runs `.github/workflows/deploy.yml`:
1. MSBuild builds the project (Windows runner).
2. Secrets are injected into `Web.config` (DB password + `machineKey`).
3. Web Deploy publishes to MonsterASP using the site publish profile.

**GitHub Secrets required:** `MONSTERASP_PASSWORD`, `DB_PASSWORD`,
`MACHINEKEY_VALIDATION`, `MACHINEKEY_DECRYPTION`. Nothing sensitive is committed -
`Web.config` keeps placeholders.

## Manual publish (alternative)

Visual Studio → right-click project → **Publish** → import the MonsterASP
`.PublishSettings` → **Release** → **Publish** (replace the `LAVESH` placeholder
with the real password locally first; do not commit it).

## Gotchas we hit

- Runtime defaulted to .NET Core → `.aspx` 404s (fix: .NET Framework 4.8).
- `.csproj` referenced missing images → publish failed (fix: removed dead refs).
- Root showed the host placeholder (fix: `defaultDocument = home.aspx`).
- "ViewState MAC failed" on every postback (fix: stable `machineKey`).
- Password hash overflowed the `mobile` column (fix: column-explicit `INSERT`).
