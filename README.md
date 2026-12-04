# natas-withhelp

Reusable solutions to the OverTheWire [natas](https://overthewire.org/wargames/natas/) web-security wargame (`http://natasN.natas.labs.overthewire.org`).

## What's here

- `skills/natas-N/` — one self-contained skill per level (currently natas0–natas29). Each `SKILL.md` explains the weakness and, given natasN's current credentials, reproduces the exploit and prints natasN+1's password. Skills derive the password live; they never hardcode it.
- `PASSWORDS.md` — a table of the current login password for each level. OverTheWire rotates passwords, so re-run the skills to refresh this file.

## How to use

Run a level's skill with the current natasN username and password. It recovers the next level's password. Confirm by authenticating to natasN+1 (HTTP 200).

These skills target only the natas wargame hosts (`natasN.natas.labs.overthewire.org`).
