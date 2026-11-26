# Code quality exercise

Day 3, end of the morning: a linter, a formatter, and the same checks at every commit.

From here on, all exercises work on one small project: `bench`, helpers for the readings and logs of a (fictional) compressor test bench. You lint it now, and test it with pytest after lunch.

By the end you can: fix what a linter reports on your own code, choose its rules in `pyproject.toml`, and run the same checks at every commit with pre-commit.

| # | Folder | Topic | Why it matters |
|---|---|---|---|
| 01 | `01-ruff` | `ruff check`, `ruff format`, rules in `pyproject.toml`, pre-commit, format on save | Small mistakes and style debates leave the review |

## Before you start: the bench project

Copy the project out of the course repository and make it a Git repository of its own. In PowerShell, from the root of the course repository (`ac-cicd-codequality-and-ai`):

```powershell
Copy-Item -Recurse exercises\bench-project $HOME\bench-project
cd $HOME\bench-project
git init -b main
git add --all
git commit -m "Add the bench project"
uv sync
code .
```

That is all: no remote yet. Commit on `main` as you go. From here on, work in the VS Code window of `bench-project`, and keep the course repository open in a second window to read the exercise.

## How an exercise works

- **Words to use**: the terms of that exercise.
- **Tasks**: each states the result to reach, not the commands. The last one is much harder. Most people will not finish it in class.
- **No hints**: use the Background section, the slides, the [ruff documentation](https://docs.astral.sh/ruff/), the [pre-commit documentation](https://pre-commit.com) or Copilot.
- **Open question**: goes beyond today. Try it, or bring it to the trainer.

A reference solution is in `solutions/bench-project/` of the course repository: `pyproject.toml`, `.pre-commit-config.yaml` and `.vscode/settings.json`. Try first, then look.

## Using Copilot

You may use GitHub Copilot. No task needs it.

- Ask it what a rule code such as `E741` means and why it exists. `uv run ruff rule E741` tells you too.
- Let ruff fix what it can fix safely. Fix the rest yourself: those are the findings where a person has to decide.
