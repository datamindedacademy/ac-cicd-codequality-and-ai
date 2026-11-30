# Code quality exercise: solutions

Expected commands, output and answers, per task. Commands are for Windows PowerShell, run in `$HOME\bench-project`.

The project as it should look at the end of the exercise is in [`01-ruff/bench-project/`](01-ruff/bench-project/). Compare your files with it, for example with `git diff --no-index <your file> <solution file>`. The four bugs of the pytest exercises are still in it on purpose.

## Exercise 01: ruff and pre-commit

### Task 1: lint and format

```powershell
uv run ruff check .
uv run ruff format --check .
```

With the default rules of ruff 0.17, the linter reports eight findings:

```text
src/bench/logs.py:3:1: I001 [*] Import block is un-sorted or un-formatted
src/bench/logs.py:3:8: F401 [*] `os` imported but unused
src/bench/readings.py:3:1: UP035 `typing.Dict` is deprecated, use `dict` instead
src/bench/readings.py:3:1: UP035 `typing.List` is deprecated, use `list` instead
src/bench/readings.py:3:1: UP035 `typing.Tuple` is deprecated, use `tuple` instead
src/bench/readings.py:8:33: UP006 [*] Use `tuple` instead of `Tuple` for type annotation
src/bench/readings.py:32:23: UP006 [*] Use `list` instead of `List` for type annotation
src/bench/readings.py:32:58: UP006 [*] Use `dict` instead of `Dict` for type annotation
Found 8 errors.
```

The exact list depends on the ruff version: another version may report more or fewer. The format check names `readings.py` and `units.py`: single quotes, odd spacing and cramped operators in `UNITS`.

```powershell
uv run ruff format .
uv run pytest
git diff
git add --all
git commit -m "Format the code with ruff"

uv run ruff check . --fix
uv run pytest
git diff
git add --all
git commit -m "Fix the ruff findings"
git log --oneline
```

`--fix` fixes all eight. The `UP035` findings have no `[*]`, but once `List`, `Dict` and `Tuple` are replaced by `list`, `dict` and `tuple`, the `typing` import is unused and ruff removes it in the same run. All 6 tests still pass: neither command changes what the code does.

### Task 2: choose the rules

Add to `pyproject.toml`:

```toml
[tool.ruff]
line-length = 100

[tool.ruff.lint]
extend-select = ["E", "B"]
```

```powershell
uv run ruff check .
```

```text
src/bench/readings.py:39:5: E741 Ambiguous variable name: `l`
Found 1 error.
```

`uv run ruff rule E741` explains it: `l` is easy to confuse with `1` and `I`. There is no autofix, because only a person can choose a good name. Rename it to `count`, or use `len(values)` directly, as in the solution.

The format check now also fails: with `line-length = 100`, the formatter puts the signature of `classify`, which it split over three lines at the default length of 88, back on one line.

```powershell
uv run ruff format .
uv run ruff check .
uv run ruff format --check .
git add --all
git commit -m "Choose the ruff rules and fix E741"
```

`extend-select` keeps the defaults and adds `E` and `B`. `select` would replace the defaults, so the import sorting and the `UP` rules from task 1 would no longer run.

### Task 3: the checks at every commit

Copy `.pre-commit-config.yaml` from the Background, or from the solution, to the root of `bench-project`.

```powershell
git add .pre-commit-config.yaml
git commit -m "Run ruff at every commit with pre-commit"
pre-commit install

# a badly formatted line, for example at the end of src/bench/units.py:
#   x = {'a':1}
git add src/bench/units.py
git commit -m "Try a messy line"
```

```text
ruff check...............................................................Passed
ruff format..............................................................Failed
- hook id: ruff-format
- files were modified by this hook

1 file reformatted
```

The commit did not happen. The hook already fixed the file, so:

```powershell
git diff
git add src/bench/units.py
git commit -m "Try a messy line"
```

Now both hooks pass and the commit is made with the formatted line. Remove the line again afterwards.

### Task 4: format on save, for the whole team

Create `.vscode/settings.json` in `bench-project`, not in your user settings:

```json
{
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.fixAll.ruff": "explicit",
      "source.organizeImports.ruff": "explicit"
    }
  }
}
```

- `editor.formatOnSave` with ruff as the formatter repairs the layout, such as the indentation of the dictionary.
- `source.fixAll.ruff` applies the safe fixes on save, such as removing the unused import.
- `source.organizeImports.ruff` sorts the imports.

```powershell
git add .vscode/settings.json
git commit -m "Format and fix with ruff on save"
```

A colleague who clones the project gets the same behaviour, as long as the Ruff extension is installed. VS Code recommends it when the project also has a `.vscode/extensions.json` that lists `charliermarsh.ruff`.

### Open question

A reviewer reads the diff of a commit. When a formatting run and a bug fix are in the same commit, the one line that fixes the bug is lost between dozens of lines that only moved quotes and spaces, and the reviewer cannot see what really changed. `git blame` shows, for every line, the last commit that touched it. After a large formatting commit, many lines point to that commit instead of to the change that gave them their meaning.

So: formatting gets its own commit, with nothing else in it. Many teams also list that commit in a file `.git-blame-ignore-revs`, so `git blame` skips it.
