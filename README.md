# Ideal palm tree

A synthetic Git history with 2,000,000 commits. In the first million, each group of 1,000 commits
builds one CSV table. The first commit in each group writes the header and
ten values. Each subsequent commit appends one value.

## Palm Tree Webring

Open [web/index.html](web/index.html) in a browser to explore 998 fictional
personal homepages in the style of 2004. Use the site list to find a page by
name or number. The guestbooks have fictional sample messages. New messages
and visit counts stay in your browser. The pages need no external resources.

The second million commits build 1,000 files in groups of 1,000 commits.
The shared stylesheet defines the scene palettes and the script contains
the member list. Each HTML file starts with the page and the first 153
pixels of a 48 by 24 drawing. Each remaining commit adds a single pixel.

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
