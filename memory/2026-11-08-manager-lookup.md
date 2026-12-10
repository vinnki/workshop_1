# Managers are found by Employee API id, not by name

2026-11-08 · dev-a, dev-c (merged from the 11-05 and 11-08 notes) · IPR-4126

The Employee API returns `managerId` and `hrManagerId`. It matches the manager's name to an employee itself, and leaves the id empty when the name is ambiguous, so LeoHR has no "exactly one match" check of its own. LeoHR works with ids only:

- `ManagerId` / `HrManagerId` go `EmployeeJson` → `ApiEmployee` → `EmployeeRef`.
- `EmailService` resolves the HR manager and the project manager with `IEmployeeLookup.GetByIdAsync`, which returns **active people only** (`EmployeeLookup.GetByIdAsync` returns null for a leaver).
- An unresolved role (no id, or a manager who has left) is dropped with a warning (`Email {TemplateId} for employee {EmployeeId} is sent without {Role}`). If no To recipient is left, the send fails with 400.
- The name lookups `GetEmailsByFullNamesAsync`, `GetActiveByFullNameAsync` and `FindSingleEmailByName` are removed. Names are kept only for display, filters and the promotion's `HrManager` snapshot.

Why: with name matching, a renamed manager or a namesake made emails go out without them.

Known gap: a renamed manager is still missed, because the HR spreadsheet keeps the old name. Accepted for now.
