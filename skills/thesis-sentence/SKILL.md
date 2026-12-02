---
name: thesis-sentence
description: "The thesis is one sentence of 40 words or fewer and contains the tension phrase. The abstract's first sentence uses a thesis word. Use when writing a thesis sentence or an abstract opener."
license: MIT
---

# Thesis sentence

One sentence. Forty words or fewer. The tension phrase appears. The abstract opens with a thesis word.

This is for Students who have a paragraph where a thesis should be. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the tension in a few words, then the thesis and the abstract.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "tension": "hand typed totals",
  "thesis": "Hand typed totals fail because the lines are the only source of the amount.",
  "abstract": "Hand typed totals drifted from the lines in three of the invoices we reviewed."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the thesis first.

Ask: Ship it, or change it?
