---
name: job-must-split
description: "Splits a job post into required and preferred lines, and both lists must be copied from the post. Use when reading a job description or deciding what is required versus preferred."
license: MIT
---

# Job must-have split

Every required and preferred line is copied from the posting. A line cannot sit in both lists.

This is for People deciding whether a posting is a fit. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the posting. Copy lines, do not paraphrase them into new skills.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "posting": "Required: SQL. Preferred: Tableau. Required: Excel.",
  "required": [
    "SQL",
    "Excel"
  ],
  "preferred": [
    "Tableau"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show required, then preferred. The person can see what the post did not say.

Ask: Ship it, or change it?
