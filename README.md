# replay-check

People setting how long a signed request stays valid.

The window seconds are the number in the spec.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/replay-check
```

Manual:

```bash
cp -r skills/replay-check ~/.claude/skills/replay-check
```

## Command

```bash
python skills/replay-check/scripts/check.py check skills/replay-check/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
