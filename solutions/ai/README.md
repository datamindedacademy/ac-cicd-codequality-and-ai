# Optional AI exercise: solutions

What to expect, and answers, per task. Copilot's answers differ from run to run, so this describes what to look for rather than exact output.

## Task 1: use the example skill

```powershell
git switch -c add-mpa
New-Item -ItemType Directory -Force .github\skills | Out-Null
Copy-Item -Recurse <course repository>\exercises\ai\example-skill\add-unit .github\skills\
```

Ask in Copilot Chat, in agent mode: "Add support for the pressure unit MPa."

What should happen, following the steps of the skill:

1. Copilot asks where the conversion factor comes from, or names a source. 1 MPa = 10 bar, so in `UNITS`: `"MPa": ("pressure", 10.0, 0.0)`.
2. It first adds rows to `test_convert_known_values`, for example `(1, "MPa", "bar", 10.0)` and `(0.75, "MPa", "kPa", 750.0)`, and a test that `parse_reading("0.75 MPa")` gives `(0.75, "MPa")`, and runs `uv run pytest` to show them fail.
3. Then it adds `"MPa"` to `UNITS` in `units.py` and to `PRESSURE_UNITS` in `readings.py`.
4. It runs `uv run pytest`, `uv run ruff check .` and `uv run ruff format --check .`, and summarises.

Things to check in the diff before you complete the pull request: the factor is 10 and not 0.1; `PRESSURE_UNITS` has `MPa`; no existing test was changed. The round trip tests of exercise pytest 02 test the new unit automatically.

If Copilot skips the steps, the skill was not loaded: check that agent skills are switched on in VS Code, that the folder is `.github/skills/add-unit/SKILL.md`, and ask again in a new chat.

## Task 2: prompt only, or spec and tests first

A possible spec, and the tests for it:

- the **sample** standard deviation (`statistics.stdev`), because the readings are a sample of the process,
- rounded to `decimals` like the other values,
- one value gives `0.0`, an empty list stays `{"count": 0}`.

```python
def test_summarize_std():
    assert summarize([7.0, 8.0, 9.0])["std"] == 1.0


def test_summarize_std_one_value():
    assert summarize([7.5])["std"] == 0.0


def test_summarize_std_rounded():
    assert summarize([7.1, 7.3, 7.9], decimals=1)["std"] == 0.4
```

These tests also change the existing tests of `summarize`, which compare the whole dictionary: add `"std"` to their expected values.

What the prompt-only version typically decided for you, without saying so:

- **Sample or population**: `statistics.pstdev` or a hand-written formula that divides by `n` gives a different number than `statistics.stdev`, which divides by `n - 1`. For `[7.0, 8.0, 9.0]`: 0.816 against 1.0.
- **One value**: `statistics.stdev([7.5])` raises `StatisticsError`, because a sample of one has no spread. The prompt-only version often crashes there, or returns 0 without a test that says so.
- **Rounding**: often missing, so `std` has 15 decimals while the other values have 2.
- **Its own tests**: often none, or a test that computes the expected value with the same formula as the code. That checks nothing: it is the snapshot problem of the pytest 02 open question.

## Task 3: your own skill

A good skill for your own work has:

- a description that says **when** to use it, with the words a colleague would type,
- numbered steps with real file names, commands and tools,
- the places where the agent must stop and ask,
- a last step that checks the result.

Test the description by asking for the task in two different ways, in two new chats. If the skill is not picked up, the description is too vague or uses other words than your request.

## Open question

Copilot changed a test, although the skill said not to. Today you would see it in two places, without reading every line:

- In the pull request, the **Files** tab lists every changed file. A file under `tests/` that you did not expect to change is the signal.
- The pipeline only proves that the tests pass, not that they are the same tests as before, so it does not catch this on its own. That is why the human review in the pull request stays.
