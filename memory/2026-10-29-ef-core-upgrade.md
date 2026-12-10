# Upgrade EF Core together with .NET

2026-10-29 · dev-b · verified 2026-10-29

When the .NET major version goes up, upgrade `Npgsql.EntityFrameworkCore.PostgreSQL`, `EFCore.NamingConventions` and `Microsoft.EntityFrameworkCore.Tools` to the matching major in the same change. Keep Tools on the same version as EF Core.

Why: a C# version ahead of EF Core breaks queries at run time, with no build warning (C# 14 binds `array.Contains(x)` to a span overload that EF Core 9 can't translate; IPR-4093).

On EF Core 10, arrays in `Contains` are fine. Don't bring back the array-to-list workaround.
