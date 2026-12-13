# Weighted Scoring Rubric

Score every remaining candidate from 0 to 5 for each criterion.

| Criterion | Weight | 5 points | 0 points |
|---|---:|---|---|
| Ecosystem fit | 25 | mature first-party libraries | core pieces would require custom implementation |
| Consistency | 20 | matches existing codebase and team | introduces a new language without users |
| Interoperability | 15 | native binding or protocol | requires a bridge or IPC |
| Performance | 15 | stated resource requirements are met | clearly inadequate |
| Safety | 10 | strong fit for risky input | avoidable memory risk |
| Tooling | 10 | standard test, lint, package and CI | ad hoc tooling |
| Maintainability | 5 | widely staffed and supported | niche or end of life |

Tie-break in order:

1. existing-codebase language;
2. reviewed organization standard;
3. memory safety;
4. simpler deployment.

Do not invent benchmark numbers or popularity claims.
