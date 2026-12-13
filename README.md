<img src="oxpecker-logo.png" width="160" alt="Oxpecker logo">

# Oxpecker

An AI skill that remembers what you never checked, and warns you before you build on it.

Most AI helps you move forward. Oxpecker notices the unchecked assumption you are standing on, gives you a small test for it, and brings it back when it matters.

## Example

> **You:** Plan $2,000 of ads. I'm sure we'll get 100 sales.

After the plan, Oxpecker is designed to add something like:

> **Tick:** the ads will bring 100 sales.
> **If it's wrong:** you spend $2,000 and cannot recover it from sales.
> **Scratch it:** run a small $100 test and count real purchases.

This is an illustration, not a recorded test result.

## What it does

- At most one "tick" per task, and silence when there is nothing to flag
- Warns you when new work depends on an unchecked tick
- `deep audit` and `devil's advocate` on request
- Extra checks for marketing decisions

## Install on Claude

1. Download this repository and zip the `oxpecker` folder.
2. In Claude, turn on code execution in Settings.
3. Go to Customize > Skills and upload the zip.

For other AI tools, paste `oxpecker/SKILL.md` (and `marketing.md` for marketing work) into their instructions.

## Keep your tick list

Copy `oxpecker-ticks-template.md`, add it to your project, and save the updates the AI gives you. Do not publish your filled list.

## Status

Early version. Feedback and test results are welcome in Issues.

It does not replace financial or legal advice.

## License

MIT
