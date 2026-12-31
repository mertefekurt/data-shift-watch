# data-shift-watch

Compares two CSV files and reports columns whose distribution has changed.

It uses the Population Stability Index (PSI), missing-value rates, and categories that were not in the baseline.

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/data-shift-watch.git
cd data-shift-watch
python -m pip install .
```

## Example

```bash
data-shift-watch examples/baseline.csv examples/current.csv
```

```text
# Data Shift Report

**Overall severity:** `high`

| Input | Rows |
| --- | ---: |
| Baseline `examples/baseline.csv` | 10 |
| Current `examples/current.csv` | 10 |

Checked `5` columns. Showing the top `5` by risk.

| Column | Type | Severity | PSI | Missing delta | Notes |
| --- | --- | --- | ---: | ---: | --- |
| `plan` | categorical | `high` | 11.0942 | 0.0 | 0.2 of current values are unseen categories |
| `monthly_spend` | numeric | `high` | 10.5262 | 0.0 |  |
| `support_tickets` | numeric | `high` | 6.2851 | 0.0 |  |
| `age` | numeric | `high` | 5.852 | 0.1 | missing rate changed by 0.1 |
| `churned` | categorical | `high` | 0.7167 | 0.0 |  |
...
```

## Details

- `--include` and `--exclude` choose columns. ID-like columns are skipped unless you pass `--include-id-like`.
- `--fail-on low|medium|high` exits with `2` at the chosen severity.
- `--numeric-bins` and `--max-categories` control the PSI buckets.
- `--format json` and `-o FILE` are available for scripts.
- PSI is noisy on small files. The ten-row example only demonstrates the output.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
```

## License

[MIT](LICENSE)
