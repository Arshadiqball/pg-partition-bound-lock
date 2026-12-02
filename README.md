# pg-partition-bound-lock

People writing partition bounds from the design.

The years are the ones in the design.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-partition-bound-lock
```

Manual:

```bash
cp -r skills/pg-partition-bound-lock ~/.claude/skills/pg-partition-bound-lock
```

## Command

```bash
python skills/pg-partition-bound-lock/scripts/check.py check skills/pg-partition-bound-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
