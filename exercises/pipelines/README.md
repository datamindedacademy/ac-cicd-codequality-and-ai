# Pipeline exercises

Day 3, last part: protect `main` with branch policies, and let Azure DevOps check every pull request.

You continue in your own `bench-project` repository. This morning ruff and pre-commit checked your code on your laptop, and this afternoon you wrote tests, all on your own `main`. Now changes go through a pull request: Azure DevOps runs the same checks on it, and refuses the merge until they pass and a colleague approved.

By the end you can: get a change into `main` with a reviewed pull request, protect `main` with branch policies, add a pipeline as a required check, and show that a pull request with badly formatted code, a failing test, or no approval cannot be completed.

| # | Folder | Topic | Why it matters |
|---|---|---|---|
| 01 | `01-format-check-and-policies` | A pipeline that runs ruff, a reviewer policy and a build validation policy on `main`, your first pull request | Nothing reaches `main` without a check and a second pair of eyes |
| 02 | `02-tests-required` | The tests as a second required check | A red test blocks the merge, not only a format error |

## Before you start: put your project on Azure DevOps

You need your local `bench-project` with your tests committed on `main`. If you did not get that far, copy the `tests` folder from `solutions/pytest/03-fixtures-and-files/bench-project/` of the course repository and commit it.

The trainer created an empty repository for you on Azure DevOps, called `bench-<your-name>`. Connect your project to it and push `main`, as in Git exercise 04:

```powershell
cd $HOME\bench-project
git remote add origin https://dev.azure.com/<organisation>/<project>/_git/bench-<your-name>
git push -u origin main
```

Check on Azure DevOps (**Repos > Files**) that the project is there. Then start the first exercise on a new branch:

```powershell
git switch -c add-pipeline
```

Sit next to a neighbour: in these exercises you approve each other's pull requests. Your neighbour can open your repository on Azure DevOps, in the same project.

## How an exercise works

The same as this morning: **Words to use**, **Tasks** with a result to reach, and an **Open question**. In these two exercises the YAML is given: the point is the setup in Azure DevOps and proving that it holds. The last task is much harder and optional.

Solutions are in `solutions/pipelines/` of the course repository: a README with the steps and answers per task, and the project at the end of exercise 01. The final project of the day, with the complete pipeline, is `solutions/bench-project/`.

## Using Copilot

You may use GitHub Copilot. Pipelines are a place where it often writes something that looks right and is not: an old task version, a GitHub Actions keyword such as `runs-on:` in an Azure file, or a `pr:` section that Azure Repos ignores. The run log is the judge, not the YAML.

## Cheat sheet

```yaml
trigger:                      # which pushes start a run
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest      # a fresh Microsoft-hosted machine for every run

jobs:
  - job: lint                 # jobs run in parallel, each on its own machine
    displayName: Lint and format
    steps:
      - script: uv run ruff check .   # a command, as in a terminal
        displayName: ruff check       # the name you see in the run
```

- Indentation is meaning in YAML. Use two spaces, never a tab.
- A step that fails stops its job. The run is red when one job is red.
- Branch policies live in **Repos > Branches**: the **...** menu of `main`, then **Branch policies**.
