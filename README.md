# CROP

**Keep the core, crop the rest.**

A way to build software with AI agents. Keep a small core. Make everything else easy to throw away. Let scripts, not memory, enforce the rules.

Read it at **https://alexandertriukhan.github.io/crop/**

## We value

- **Deleting** over reusing
- **Checking by script** over writing rules down
- **Removing** over adding
- **Asking the source** over keeping a copy

The right side matters too. When they clash, the left side wins.

## The four rules

- **C — Core and throwaway areas.** Keep the core small. Everything else is an area you can delete. Areas talk only to the core, through what it offers — never its storage.
- **R — Ratchet.** Grow only by removing.
- **O — One truth.** Every fact lives in one place. Ask the source. Never keep a copy of a fact. Copied code is fine: it is the price of deletable areas.
- **P — Programmatic checks.** If a script can check it, a script does.

Need to break a rule? Write it down: in the area's own description if it concerns one area, otherwise in `EXCEPTIONS.md`.

[How CROP compares with Agile, XP and Twelve-Factor](https://alexandertriukhan.github.io/crop/compare.html)

## License

Text: [CC BY 4.0](LICENSE).
