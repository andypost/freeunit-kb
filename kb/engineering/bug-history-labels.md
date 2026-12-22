---
title: "Bug history labels: which commits fixed a defect, 2017 to 1.37.3"
description: "One label for each of 1,759 commits of NGINX Unit and FreeUnit: defect or not, class, component; how good the labels are and how to add new ones"
format: "open-knowledge-format-v1"
updated: "2026-12-22"
maintainer: "andypost"
---

# Bug history labels

The data file is
[data/bug-labels/commits.csv](https://github.com/andypost/freeunit-kb/blob/main/data/bug-labels/commits.csv).
It has one row for each commit up to release 1.37.3 (`b8796ec7`) whose message has a
word such as "fix", "leak" or "crash": 1,161 commits of NGINX Unit and 598 of FreeUnit.
619 of them fixed a defect of the code.

| Class | Defects | Meaning |
|---|---|---|
| `logic` | 182 | wrong result or protocol behaviour |
| `race` | 90 | concurrency, ordering, timer, process-death or lifecycle bug |
| `leak` | 69 | memory, descriptor or reference leak |
| `errorpath` | 64 | missing or wrong cleanup or check on an error path, unchecked return value |
| `lifetime` | 59 | use after free, double free, dangling pointer, wrong ownership |
| `bounds` | 56 | buffer or integer overflow, out of range, off by one |
| `parsing` | 49 | malformed or unexpected input handled wrongly |
| `config` | 31 | configuration or API validation, or reconfiguration bug |
| `trust` | 19 | privilege, ownership, isolation or injection problem |

A commit has one class, the cause of the defect. Security is not a class: a
vulnerability is counted under its cause.

## Columns

| Column | Content |
|---|---|
| `id`, `date`, `era` | commit, date when it reached master (UTC), `nginx` or `freeunit` |
| `bug` | 1 if the commit fixed a defect of the code. This is the number to count |
| `fix` | 1 if the commit corrected anything, also the build, a test or the documentation |
| `class`, `component` | empty if `fix` is 0. The classes `build`, `test`, `docs` and `other` are not defects of the code |
| `second_reader` | `agrees` or `differs`: Gemini Decision 2, on "defect or not" and on the class. Empty if it did not read the commit |
| `model`, `rules` | who made the label, and the version of the [labelling rules](https://github.com/freeunitorg/freeunit-harness/blob/main/docs/bug-statistics/labelling-rules.md) |
| `note` | a reason, for example a patch that was merged twice |

Claude Sonnet gives no confidence value, so there is no such column. The nearest
thing is `second_reader`, which is filled for 198 commits.

## How far to trust it

A model made these labels from the message and a shortened diff. Nobody checked all
of them.

- On 48 commits that Claude Opus labelled from the full diffs, it found 15 of 15
  defects, with none wrong. The class was the same for 13 of 15.
- A second run on 40 random commits agreed on "defect or not" for 39, and on the
  class for 14 of 18.

So use the number of defects with confidence, and a single class label with care. A
fix without one of the keywords in its message is not in the file.

## Add new commits

The script and the full method are in freeunit-harness,
[docs/bug-statistics.md](https://github.com/freeunitorg/freeunit-harness/blob/main/docs/bug-statistics.md).
A commit is labelled once, and a later run reads only the commits that are not in the
file:

```bash
D=data/bug-labels/commits.csv
bug-history.py select -s UNIT_CLONE --release origin/master -o new.jsonl
bug-history.py batch  -s UNIT_CLONE -i new.jsonl --skip $D -o batches
bug-history.py decide -s UNIT_CLONE -i new.jsonl --skip $D -o second.csv
bug-history.py join   -i new.jsonl -o $D --model "NAME" --second second.csv labels/*.csv
```

`join` adds the new rows at the end and prints the commits on which the two readers
differ. A stronger model or a person reads these again. Do not add a commit that is
not public, and do not write in `note` that a public fix is an unpublished
vulnerability.
