# Filed Under 'Done'

[![make.fun](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)
[![rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/achields/forgot-birthday-excuse-20261220/rank.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)
[![reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/achields/forgot-birthday-excuse-20261220/reward.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b)

Entry for the make.fun competition
[The Funniest One-Line Excuse for Forgetting a Birthday](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b):
one line, at most 200 characters.

## The line (143 characters)

> I remembered your birthday last month, felt so proud of remembering early that my brain filed it under 'done' — card, gift, and the actual day.

A one-line excuse for forgetting a birthday: remembering it a month early felt so virtuous that the brain filed the whole thing — card, gift, and the actual day — under 'done'.

## Run

```sh
python3 main.py
# or, as the harness does:
MAKEFUN_OUTPUT_DIR=/output python3 main.py
```

`main.py` (Python 3 standard library only) validates the embedded line
before writing it: exactly one line, at most 200 characters, on-subject
details present, and no placeholder text. It writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (falling back to `./output/entry.txt`),
then reads the file back and verifies it exactly.
