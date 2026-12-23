MSSQL DBA Interview Arena
A browser-based advanced SQL Server DBA interview game with scenario-based multiple choice, hands-on T-SQL labs and rapid-fire prompts.
Features
12 advanced interview scenarios: Always On, performance tuning, backup/recovery, TempDB, security, parameter sensitivity, blocking/deadlocks, corruption, log reuse, upgrades, DR and wait stats.
Score, streak and completion tracking during the session.
6 hands-on labs with copyable T-SQL and investigation tasks.
Rapid-fire prompts designed for 60-second verbal answers.
No backend, database or build tools required.
Run locally
Download or clone this repository.
Open index.html in a modern browser.
Or serve the folder with any static web server, for example:
python -m http.server 8000
Then open http://localhost:8000.
Publish on GitHub
Create a new public repository named mssql-dba-interview-arena.
Upload the files in this folder (or push with Git).
To publish as a website, open Settings → Pages, choose Deploy from a branch, select main and / (root), then save.
GitHub Pages will provide the site URL after deployment.
Suggested learning path
Attempt each interview round without searching.
Read the explanation and note the diagnostic evidence you would collect.
Run the labs against a disposable SQL Server Developer Edition instance or a dedicated test environment.
Explain each result as if you were on a production incident bridge.
For each topic, practise stating impact, root cause, remediation, rollback and validation.
Safety notes
Never run lab scripts blindly in production.
Use a disposable lab database and least-privilege account.
DMV columns, permissions and features vary by SQL Server version and edition.
The scripts are diagnostic examples, not a complete production monitoring solution.
Validate all changes with official Microsoft documentation for your SQL Server version.
Contributing
Ideas for future rounds: replication troubleshooting, Linux SQL Server, encryption/TDE, resource governor, Query Store hints, SQL Agent, patching, clustering, Azure SQL and PowerShell automation.
License
MIT — see LICENSE.