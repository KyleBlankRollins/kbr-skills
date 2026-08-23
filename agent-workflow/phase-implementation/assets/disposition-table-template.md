# Disposition Table

Record the disposition of each finding from an implementation review. This table is
keyed to the finding IDs assigned by `implementation-review` (prefix `IR-`).

| Finding ID | Disposition         | Rationale                                  |
| ---------- | ------------------- | ------------------------------------------ |
| [IR-001]   | accepted / declined | [why the finding was accepted or declined] |
| [IR-002]   | accepted / declined | [why the finding was accepted or declined] |

**Disposition values:**

- **accepted** — the finding is valid and the work addresses it.
- **declined** — the finding is not valid or is outside scope; rationale must explain
  why.

Every finding from the source review must appear in this table. A missing finding ID
means the finding was not addressed.
