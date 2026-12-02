# ci-no-secret-print

People writing a workflow that must not print secrets.

The note does not contain secrets. and every number is in the spec.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/ci-no-secret-print
```

Manual:

```bash
cp -r skills/ci-no-secret-print ~/.claude/skills/ci-no-secret-print
```

## Command

```bash
python skills/ci-no-secret-print/scripts/check.py check skills/ci-no-secret-print/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
