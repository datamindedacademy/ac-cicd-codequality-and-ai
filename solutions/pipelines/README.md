# Pipeline exercises: solutions

Expected steps, results and answers, per exercise and per task. Commands are for Windows PowerShell, run in `$HOME\bench-project`.

The project as it should look at the end of each exercise:

| Exercise | Project at the end |
|---|---|
| 01 A format check and branch policies | [`01-format-check-and-policies/bench-project/`](01-format-check-and-policies/bench-project/) |
| 02 The tests as a required check | [`../bench-project/`](../bench-project/), the final project of the day |

Labels in the Azure DevOps web pages can differ slightly between versions. When a button is not where this text says, look for the same word nearby.

## Before you start

```powershell
cd $HOME\bench-project
git remote add origin https://dev.azure.com/<organisation>/<project>/_git/bench-<your-name>
git push -u origin main
git switch -c add-pipeline
```

## Exercise 01: A format check and branch policies

### Task 1: the pipeline

Copy the YAML from the Background to `azure-pipelines.yml` in the root of `bench-project`: [solution](01-format-check-and-policies/bench-project/azure-pipelines.yml).

```powershell
git add azure-pipelines.yml
git commit -m "Add a pipeline that runs ruff"
git push -u origin add-pipeline
```

In Azure DevOps: **Pipelines > New pipeline > Azure Repos Git**, your repository `bench-<your-name>`, **Existing Azure Pipelines YAML file**, branch `add-pipeline`, path `/azure-pipelines.yml`, **Continue**, **Run**.

The run shows one job, **Lint and format**. Besides your four steps it has steps you did not write, such as **Initialize job** and **Checkout**: the agent prepares itself and clones your repository before your steps run. The log of `ruff check` ends with `All checks passed!`.

### Task 2: protect main

**Repos > Branches**, the **...** menu of `main`, **Branch policies**:

- **Require a minimum number of reviewers**: on, minimum 1. **Allow requestors to approve their own changes**: off.
- **Build Validation**, **+**: your pipeline, trigger **Automatic**, policy requirement **Required**, **Save**.

Then: **Repos > Pull requests > New pull request**, source `add-pipeline`, target `main`, a title such as "Add a pipeline that runs ruff", a description, your neighbour as reviewer, **Create**. The validation run starts by itself. After it is green and your neighbour approved: **Complete**, merge type **Merge (no fast-forward)**, delete the branch after merging.

```powershell
git switch main
git pull
git branch -d add-pipeline
```

When you review your neighbour's pull request: **Files** tab, hover over a line and add a comment, then **Approve**.

### Task 3: try to break the rules

1. **A direct push to `main` is refused**:

   ```powershell
   git switch main
   # change README.md
   git commit -am "Change the README directly on main"
   git push
   ```

   ```text
   ! [remote rejected] main -> main (TF402455: Pushes to this branch are not permitted; you must use a pull request to update this branch.)
   ```

   The reason: a required branch policy is on `main`.

2. **A badly formatted change cannot be completed**:

   ```powershell
   git switch -c messy-format
   # add a badly formatted line to src/bench/units.py
   git commit -am "Add a messy line" --no-verify
   git push -u origin messy-format
   ```

   The validation run fails in the step `ruff format --check`, which names the file that would be reformatted. The pull request shows the build validation as failed, and **Complete** is not available.

3. **No approval, no merge**: run `uv run ruff format .`, commit and push to the same branch. The new validation run is green, but **Complete** stays unavailable: the reviewer policy waits for an approval from someone other than you. Your own approval does not count.

Then ask your neighbour for an approval and complete the pull request. Undo the commit on your local `main` from attempt 1, which was never pushed:

```powershell
git switch main
git reset --hard origin/main
git pull
```

### Task 4: a sneaky push after the approval

By default the approval stays when new commits are pushed, so you can complete the pull request with a change your neighbour never saw. The setting that closes this gap is in the reviewer policy: reset the votes when new changes are pushed. Azure DevOps offers to reset all votes, or only the approvals. With it on, the sneaky push resets the approval, and the pull request needs a new one.

### Open question

The run checked your branch merged with `main` as it was then. After a colleague's pull request is completed, `main` has moved, and your green run says nothing about your branch merged with the new `main`. **Build expiration** decides how long a run counts:

- **Immediately when `main` is updated**: always safe, but every completed pull request restarts the runs of all open pull requests. With many pull requests that means a long queue.
- **After a number of hours**: a compromise.
- **Never**: fastest, but two changes that are fine on their own can break `main` together.

For a small team with a fast pipeline, immediately when `main` is updated is a good choice.

## Exercise 02: The tests as a required check

### Task 1: a second job

The `test` job from the Background goes under `jobs:`, at the same indentation as `- job: lint`. Compare with the [final pipeline](../bench-project/azure-pipelines.yml).

```powershell
git switch main
git pull
git switch -c add-tests-to-pipeline
git commit -am "Run the tests in the pipeline"
git push -u origin add-tests-to-pipeline
```

The validation run shows two jobs, **Lint and format** and **Tests**. They run in parallel when the organisation has more than one parallel job, otherwise one after the other.

### Task 2: a pull request that must wait

```powershell
git switch main
git pull
git switch -c change-alarm-limit
# readings.py: alarm_bar: float = 9.0
git commit -am "Raise the default alarm limit to 9.0 bar"
git push -u origin change-alarm-limit
```

The **Tests** job fails, the **Lint and format** job passes:

```text
FAILED tests/test_readings.py::test_classify_alarm_boundary - AssertionError: assert 'WARNING' == 'ALARM'
```

**Complete** is not available. The datasheet is right this time, so the test is what needs to change: the boundary is now 9.0. Update `test_classify_alarm_boundary` and the docstring of `classify`:

```python
def test_classify_alarm_boundary():
    assert classify(8.99) == "WARNING"
    assert classify(9.0) == "ALARM"
```

```powershell
git commit -am "Move the alarm boundary test to 9.0 bar"
git push
```

The pull request starts a new validation run by itself. Green, plus an approval, and you can complete it.

### Task 3: test results on the pull request

In the `test` job, write JUnit XML and publish it, also when a test fails:

```yaml
      - script: uv run pytest --junitxml=test-results.xml
        displayName: Run the tests

      - task: PublishTestResults@2
        displayName: Publish the test results
        condition: succeededOrFailed()
        inputs:
          testResultsFormat: JUnit
          testResultsFiles: test-results.xml
          testRunTitle: pytest
```

Without `condition: succeededOrFailed()` the task is skipped exactly when a test fails, because the step before it failed.

For a pull request that only changes `README.md`: in the build validation policy, set a **Path filter** that excludes it, for example `/*; !/README.md`. Then a pull request that changes only that file does not start the pipeline, and the policy does not block it. Add the same exclusion to the CI trigger in the YAML:

```yaml
trigger:
  branches:
    include:
      - main
  paths:
    exclude:
      - README.md
```

### Open question

Options to make each run faster:

- **Cache the packages** with the `Cache@2` task, keyed on `uv.lock`, so `uv sync` restores the packages instead of downloading them. The cost: more YAML, and a cache that can be stale or broken when the key is wrong.
- **One job** that lints and tests on the same machine installs everything once. The cost: lint and tests no longer report separately, and they run one after the other.
- **A self-hosted agent** that keeps its files between runs is fast. The cost: you maintain the machine, and a run is no longer guaranteed to start clean.
