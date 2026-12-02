# job-must-split

People deciding whether a posting is a fit.

Every required and preferred line is copied from the posting. A line cannot sit in both lists.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/job-must-split
```

Manual:

```bash
cp -r skills/job-must-split ~/.claude/skills/job-must-split
```

## Command

```bash
python skills/job-must-split/scripts/check.py check skills/job-must-split/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
