# Glossary

Pack-specific terms. Standard testing terms (`heuristic`, `oracle`, `tour`, `attack`, `SBTM`, `PO`, `smoke`, `regression`) keep their Rapid Software Testing and context-driven meanings.

- **Driver:** whatever operates the product for a probe (a visible browser, Playwright script, interactive shell/pty, HTTP client, or a GUI helper).
- **Probe:** one focused experiment you run on the product.
- **User action:** anything a person or agent who matters can do with the product, or can reasonably believe they can do from what the product shows them (clicking something styled like a button, typing in a field, pressing Back, passing a documented flag).
- **Target setting:** a condition that changes what users experience and that the charter commits to covering (screen size, browser, signed in or out, language, terminal width, no JavaScript).
- **Out-of-band oracle:** a source of truth outside the UI you are driving (such as a state store, database, files written on disk, API response, log, or exit code) that lets you verify what actually happened without reading source code.
- **Evidence folder:** the root directory for QA artifacts from `setup.md` or house rules. A **session folder** is one session's dated directory inside `<evidence folder>/<project>/`.
- **BUG-NN:** a numbered bug entry. Numbering is per project and continues across sessions (a fix charter keeps the earlier numbers); the next number is one above the highest in the project's bug list (its latest report's bug list, unless house rules or `setup.md` say otherwise). If concurrent sessions may number bugs in the same project, add your tester name so IDs cannot collide (`BUG-alex-04`). If you cannot find the existing list, use a provisional ID (`BUG-new-1`) and ask. Bugs in your test tools or skills belong to the project that owns them; in mixed lists, prefix the project (`shop/BUG-03`).
