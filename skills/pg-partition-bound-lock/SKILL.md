---
name: pg-partition-bound-lock
description: "Checks that the years in a partition bound are the ones in the design. Use when writing a RANGE partition."
license: MIT
---

# Partition bounds

The years are the ones in the design.

This is for People writing partition bounds from the design. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "design partition bound 2026 to 2027",
  "anchor": "partition bound",
  "draft": "The partition bound runs 2026 to 2027."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
