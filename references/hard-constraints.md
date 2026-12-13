# Hard Constraints

Apply gates before scoring. A gate eliminates a candidate; it does not add points.

| Target | Allowed languages |
|---|---|
| Browser or front end | TypeScript or JavaScript |
| iOS or macOS native | Swift; Objective-C only for legacy |
| Android native | Kotlin; Java only for legacy |
| IBM i batch or business logic | RPGLE, CL, or SQL; Java or Python only when PASE is already operated |
| Database-resident logic | the database SQL dialect or procedural language |
| Microcontroller or hard real-time | C, C++, or Rust with target support |
| Windows administration | PowerShell |
| Short Unix/Linux glue | POSIX shell; Python for meaningful data structures |
| Existing mandated runtime | languages supported by that runtime |
| Reviewed approved-language policy | only listed languages |
| Required library available in one ecosystem | languages in that ecosystem |

If no candidate survives, explain the conflict and ask which constraint to relax. If the user rejects a recommendation, honor it unless a hard constraint forbids it.
