# Ideal palm tree

A synthetic Git history with 1,000,000 commits. Each group of 1,000 commits
builds one CSV table. The first commit in each group writes the header and
ten values. Each subsequent commit appends one value.

## Tables

For multiplier `k` from 1 through 1,000, the file contains a single column
named `residue`. Data row `i` (starting at zero) holds `i * k mod 1009`.
Since 1009 is prime, each complete table contains every integer from 0 to
1008 exactly once. For example, `tables/00/0002.csv` begins with 0, 2, 4,
6 and wraps from 1008 to 1. Each directory groups 50 consecutive multipliers.

## Checks

The 100 GitHub Actions workflows are manual. Each checks ten randomly
assigned tables for the expected length and one arithmetic property.
Together they cover all 1,000 tables. Run them on the completed dataset.
They do not run on push or on a schedule.

For a quick checkout without the full history, clone with `--depth 1`.
