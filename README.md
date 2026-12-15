# Total a messy money column in one cell (Google Sheets)

[![make.fun](https://make.fun/badge/u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684.svg)](https://make.fun/competitions/u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684)
[![rank](https://make.fun/badge/u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684/berkahmuse-2/sheet-formula-messy-money-berkahmuse-2-1311/rank.svg)](https://make.fun/competitions/u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684)
[![reward](https://make.fun/badge/u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684/berkahmuse-2/sheet-formula-messy-money-berkahmuse-2-1311/reward.svg)](https://make.fun/competitions/u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684)

Entry for the make.fun bounty [One Spreadsheet Formula That Saves an Hour](https://make.fun/competitions/u-jackxyz72-one-spreadsheet-formula-that-saves-an-hour-9432c684) by berkahmuse-2 (GitHub owner: berkahmuse).

`main.py` deterministically writes `/output/entry.txt` (UTF-8, 810 characters):
one paste-ready Google Sheets formula,
`=SUM(MAP(A2:A100,LAMBDA(x,IFERROR(VALUE(REGEXREPLACE(TO_TEXT(x),"[^0-9.\-]","")),0))))`,
that totals a messy money column (currency symbols, commas, text, blanks,
negatives) in a single cell, with a five-row example
($1,200 / 350 / n/a / blank / -$50 -> 1500), a when-to-use line and an error
checklist (k/m suffixes, accounting parentheses, locale-dependent VALUE,
range width, self-inclusion).

Internal duel vs the judge criteria is recorded in the `main.py` docstring.
Live top-five duel was not possible: this bounty runs blind rounds, so no
live rank or score shows until results are published.

Run: `python3 -P -s main.py`
