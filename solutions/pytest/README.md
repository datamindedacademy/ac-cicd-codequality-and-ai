# pytest exercises: solutions

Expected tests, output and answers, per exercise and per task. Commands are for Windows PowerShell, run in `$HOME\bench-project`.

The project as it should look at the end of each exercise is in the folder of that exercise:

| Exercise | Project at the end | Tests |
|---|---|---|
| 01 First tests | [`01-first-tests/bench-project/`](01-first-tests/bench-project/) | 18 |
| 02 Parametrize | [`02-parametrize/bench-project/`](02-parametrize/bench-project/) | 90 |
| 03 Fixtures and files | [`03-fixtures-and-files/bench-project/`](03-fixtures-and-files/bench-project/) | 95 |

Each one builds on the previous one. The test files there are complete examples; yours can look different and still be right. A good check: run your tests against the code of the start of the exercise, and they must fail on the bug.

## Exercise 01: First tests

### Task 1: red and green

```powershell
uv run pytest
```

```text
tests/test_units.py ......                                               [100%]
============================== 6 passed in 0.02s ===============================
```

Change for example `pytest.approx(108.7785)` in `test_convert_bar_to_psi` to `pytest.approx(108.0)`, run again, and read the `>` and `E` lines: the test, the line, and the two values. Undo the change.

### Task 2: test a function from its docstring

See `tests/test_readings.py` in [`01-first-tests/bench-project/`](01-first-tests/bench-project/tests/test_readings.py): three tests for `parse_reading` and four for `classify`.

The bug: the docstring says a pressure **at or above** a limit counts as that level, so `classify(8.5)` must be `"ALARM"`. The code returns `"WARNING"`:

```text
>       assert classify(8.5) == "ALARM"
E       AssertionError: assert 'WARNING' == 'ALARM'
```

The code is wrong, not the test: `if pressure_bar > alarm_bar:` must be `if pressure_bar >= alarm_bar:`. A test of 9.0 or 7.0 does not find this; only the boundary itself does.

```powershell
git add tests/test_readings.py
git commit -m "Add tests for parse_reading and classify"
git add src/bench/readings.py
git commit -m "Fix classify: 8.5 bar is an alarm, as documented"
```

### Task 3: bad input

Test first:

```python
def test_parse_reading_unknown_unit():
    with pytest.raises(ValueError, match="Unknown pressure unit: atm"):
        parse_reading("7.5 atm")
```

It fails with `Failed: DID NOT RAISE <class 'ValueError'>`: the code accepts any unit. The fix in `parse_reading`:

```python
    value, unit = text.replace(",", ".").split()
    if unit not in PRESSURE_UNITS:
        raise ValueError(f"Unknown pressure unit: {unit}")
    return float(value), unit
```

The other two bad inputs already raise `ValueError`, without any change:

- `parse_reading("seven bar")`: `float("seven")` raises `ValueError: could not convert string to float: 'seven'`.
- `parse_reading("7.5")`: `split()` gives one part, and unpacking it into two names raises `ValueError: not enough values to unpack (expected 2, got 1)`.

Good enough? The type is right, so a caller that catches `ValueError` handles them. The messages are not: they talk about unpacking and strings, not about readings. An improvement is to catch these and raise `ValueError(f"Not a reading: {text!r}")`.

`uv run pytest -v -k parse` lists six tests.

### Open question

No. Tests only check the inputs you chose. A bug outside those inputs goes through: for example a `classify` that returns `"OK"` for any pressure above 100 bar, or for a negative pressure, would pass all tests above. Enough tests is not a number. It means every rule in the specification, both sides of every boundary, and every bug you ever fixed has a test.

## Exercise 02: Parametrize

### Task 1: four tests become one

```python
@pytest.mark.parametrize(
    ("value", "unit", "expected"),
    [
        (7.5, "bar", 7.5),
        (14.5038, "psi", 1.0),
        (760, "kPa", 7.6),
    ],
    ids=["bar", "psi", "kPa"],
)
def test_to_bar(value, unit, expected):
    assert to_bar(value, unit) == pytest.approx(expected)
```

`uv run pytest -v tests/test_units.py` shows `test_to_bar[bar]`, `test_to_bar[psi]` and `test_to_bar[kPa]`.

### Task 2: a table of known values

See `test_convert_known_values` in [`02-parametrize/bench-project/tests/test_units.py`](02-parametrize/bench-project/tests/test_units.py). Four rows fail, all with degF:

```text
FAILED tests/test_units.py::test_convert_known_values[100-degC-degF-212.0]
FAILED tests/test_units.py::test_convert_known_values[212-degF-degC-100.0]
FAILED tests/test_units.py::test_convert_known_values[32-degF-degC-0.0]
FAILED tests/test_units.py::test_convert_known_values[-40-degC-degF--40.0]
```

`212 degF` gives `99.9978 degC` instead of `100`. The cause is in `UNITS`: the offset for degF is `255.37`, a rounded value of `273.15 - 32 * 5 / 9 = 255.3722...`. Write it as the calculation, so nothing is rounded:

```python
"degF": ("temperature", 5 / 9, 273.15 - 32 * 5 / 9),
```

With the default tolerance of `pytest.approx` (one in a million) the error of 0.002 is clearly visible. Use `abs=1e-6` for the rows with an expected value of 0.

### Task 3: every pair of units

```python
SAME_FAMILY = [(a, b) for a, b in permutations(UNITS, 2) if UNITS[a][0] == UNITS[b][0]]
OTHER_FAMILY = [(a, b) for a, b in permutations(UNITS, 2) if UNITS[a][0] != UNITS[b][0]]


@pytest.mark.parametrize(("from_unit", "to_unit"), SAME_FAMILY)
@pytest.mark.parametrize("value", [-40.0, 0.0, 7.5, 300.0])
def test_convert_round_trip(value, from_unit, to_unit):
    there = convert(value, from_unit, to_unit)
    assert convert(there, to_unit, from_unit) == pytest.approx(value)


@pytest.mark.parametrize(("from_unit", "to_unit"), OTHER_FAMILY)
def test_convert_between_families_fails(from_unit, to_unit):
    with pytest.raises(ValueError, match="Cannot convert"):
        convert(1.0, from_unit, to_unit)
```

12 pairs within a family times 4 values gives 48 round trip cases, and 18 pairs across families. A seventh unit in `UNITS` is tested automatically.

The round trip does **not** catch the degF bug. `convert` adds the wrong offset on the way to K and subtracts the same wrong offset on the way back, so the error cancels out. A round trip proves that the conversions are each other's inverse, not that they are right. Only a known value checks the conversion against the world.

### Open question

The expected values must come from outside the code, because a test compares the code with something independent. Had you run `convert(212, "degF", "degC")` and pasted `99.99777...` as the expected value, the test would pass and would protect the bug: the next person who fixes it gets a red test. That is a snapshot of current behaviour, not a specification.

## Exercise 03: Fixtures and files

### Task 1: a test that writes its own file

```python
def test_read_pressures_tmp_path(tmp_path):
    path = tmp_path / "run.csv"
    path.write_text("timestamp,pressure_bar\n09:00,7.1\n09:01,7.3\n")

    pressures, skipped = read_pressures(path)

    assert pressures == [7.1, 7.3]
    assert skipped == 0


def test_read_pressures_only_bad_rows(tmp_path):
    path = tmp_path / "run.csv"
    path.write_text("timestamp,pressure_bar\n09:00,ERR\n09:01,\n")
    assert read_pressures(path) == ([], 2)
```

`tmp_path` is a new folder per test, outside the project, so nothing is left in `bench-project`.

### Task 2: your own fixture

See [`tests/conftest.py`](03-fixtures-and-files/bench-project/tests/conftest.py) and `test_read_pressures_skips_bad_rows` in [`tests/test_logs.py`](03-fixtures-and-files/bench-project/tests/test_logs.py). After the move to `conftest.py`, `test_logs.py` has no import of `sample_log`: pytest finds it by its name.

### Task 3: a whole folder

See `test_summarize_folder` in [`tests/test_logs.py`](03-fixtures-and-files/bench-project/tests/test_logs.py). It fails:

```text
>       assert list(result) == ["run_01", "run_02"]
E       AssertionError: assert ['notes', 'run_01', 'run_02'] == ['run_01', 'run_02']
```

`notes.txt` shows up as a log called `notes` with zero readings. The docstring says only files ending in `.csv` count. The fix in `summarize_folder`:

```python
    for path in sorted(folder.glob("*.csv")):
```

`folder.iterdir()` lists every file. `folder.glob("*.csv")` lists only the CSV files.

```powershell
git add --all
git commit -m "Test summarize_folder and only read CSV files"
```

### Open question

You do not connect to the test bench in a unit test. Change the code so it receives the thing it reads from, for example a function or an object with a `read_pressure()` method, instead of opening the connection itself. In the test you pass a **fake**: a small class that returns fixed values. Or a **mock** (`unittest.mock.Mock`), which also records how it was called, so you can check for example that the code asked for exactly ten readings. Passing what a function needs as a parameter, instead of creating it inside, is called dependency injection. Code written that way is easier to test, and usually easier to reuse too.
