# Backup reindeer entry

[![make.fun · u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)
[![rank](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/AARenor/mf_u_jefflie_santa_s_backup_reind_2_1234/rank.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/leaderboard)
[![reward](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/AARenor/mf_u_jefflie_santa_s_backup_reind_2_1234/reward.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)

## Run

Run `python3 main.py` with Python 3.13. The program uses only the standard library and performs no network access.

It writes to `/output` by default. Set `MAKEFUN_OUTPUT_DIR` to choose another directory, or set `OUTPUT_DIR` when `MAKEFUN_OUTPUT_DIR` is unset. For example:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The destination directory is created automatically, and the character count is printed to stderr.

## Output

The example command creates `out/entry.txt`. The file contains only the entry text encoded as UTF-8, with no trailing newline or other added bytes. The program asserts that the text is between 1 and 280 characters before writing it.
