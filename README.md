# mongo-db-name-shape

People naming a MongoDB database.

The name is lowercase snake case.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/mongo-db-name-shape
```

Manual:

```bash
cp -r skills/mongo-db-name-shape ~/.claude/skills/mongo-db-name-shape
```

## Command

```bash
python skills/mongo-db-name-shape/scripts/check.py check skills/mongo-db-name-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
