# Digital Assets Downloader

An Electron desktop app that downloads product images and PDFs in bulk from Excel, CSV or SQL Server results, and writes an Excel log with an ERP Import sheet for ABM. `README.md` describes what it does for the person using it.

- It's under development. Don't describe it as ready for production.
- Merging to `main` publishes a Windows release that installed apps offer as an update, unless only `README.md` or `docs/` changed or the merge commit message contains `[skip-release]`. The merge commit's subject sets the version, and it includes the branch name: `feat`, `feature`, `refactor` or `phase` gives a minor release, `major` or `BREAKING` a major one, anything else a patch.
- **Run SQL** executes the supplied SQL once, with whatever the login is allowed to do, including changes to data. Previewing, counting and mapping use the results already returned and never run it again.
- Values from ABM go into the exports exactly as supplied. See [Shane's requirements for ABM data](/home/shaneb/vs_code_projects/baker-database-context/working-with-abm-data.md#shanes-requirements).
