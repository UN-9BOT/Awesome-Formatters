# Contributing to Awesome Formatters

Thanks for considering contributing! 🎉

## How to Contribute

1. **Fork** this repository.
2. **Create a branch** for your change:  
   `git checkout -b add-formatter-<tool-name>`
3. **Edit `README.md`**:
   - Find the correct section (Programming Languages / Config & Infra / Web & Markup).
   - For shell-related tools, use the `Bash` subsection under Programming Languages.
   - Add your formatter under the proper language or file format.
   - Keep alphabetical order inside each subsection.
   - Use the following format
     `- [**ToolName**](https://link-to-repo-or-site) – Short description in one sentence.`
4. **Run make** locally (optional but recommended):
   make fix
5. **Commit** with a clear message:
   `git commit -m "add: <ToolName> formatter for <Language>"`
6. **Push** and open a **Pull Request**.

## Contribution Rules

- **Only formatters:** No general linters, IDEs, or unrelated tools — **unless the linter includes an automatic code formatting mode** (e.g., `ruff format`).
- **One link per item:** Prefer canonical source (GitHub repo or official site).
- **Short descriptions:** Max one line, neutral tone, no marketing language.

## Reporting Issues

If you find a broken link, outdated description, or missing tool:

- Open an **Issue** with details.
- Or submit a quick **PR** with a fix.

---

Happy formatting! 🚀
