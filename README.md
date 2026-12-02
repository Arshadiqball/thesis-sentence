# thesis-sentence

Students who have a paragraph where a thesis should be.

One sentence. Forty words or fewer. The tension phrase appears. The abstract opens with a thesis word.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/thesis-sentence
```

Manual:

```bash
cp -r skills/thesis-sentence ~/.claude/skills/thesis-sentence
```

## Command

```bash
python skills/thesis-sentence/scripts/check.py check skills/thesis-sentence/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
