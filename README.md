# Skills Management App

A Python command-line application for recording skills and progress across user profiles. Built during the Digital Egypt Pioneers Initiative (DEPI).

[All projects](https://github.com/salimelkatatny1/Customer-Data-Project/tree/portfolio) · [Python source](skills%20app.py)

## Run with an empty database

Use Python 3 with SQLite and Tkinter available. The program uses a terminal menu and imports Tkinter at startup. Run the script from a fresh working directory to keep your records separate from the repository's example database.

```bash
git clone https://github.com/salimelkatatny1/skills-management-app.git
cd skills-management-app
mkdir local-run
cd local-run
python "../skills app.py"
```

SQLite creates `app.db` in the working directory on first use. Keep personal data and local database files out of commits.

## Menu

| Key | Operation |
|---|---|
| `a` | Add a user and skill entry |
| `s` | Show saved skills and progress |
| `u` | Update a skill or its progress |
| `d` | Remove a skill for the selected user |
| `q` | Exit |

## Data model

The `users` table stores a name and a unique user ID. Each row in `skills` has its own ID, a name, progress and a reference to the associated user. A SQL join produces the combined view. Update and delete statements use parameterized queries scoped to both user and skill IDs.

To check persistence, create a sample skill, quit, and run the same command from the same working directory. Choose `s` to confirm that the entry is still present.
