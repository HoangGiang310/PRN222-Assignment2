## PRN222 Assignment 02 (FUNewsManagementSystem)

### Prereqs
- .NET 8 SDK
- SQL Server (2012+) with database `FUNewsManagement` created from `FUNewsManagement.sql`

### Configure
Update connection string + (optional) admin account in:
- `StudentNameRazorPages/appsettings.json`

### Run
From the solution folder:

```bash
dotnet run --project StudentNameRazorPages
```

### Accounts
- **Admin** (from `appsettings.json`):
  - Email: `admin@FUNewsManagementSystem.org`
  - Password: `@@abc123@@`
- **Staff/Lecturer**: stored in table `SystemAccount` (seeded by `FUNewsManagement.sql`)

