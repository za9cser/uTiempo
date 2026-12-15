# Domain Docs

How engineering skills should consume this repo's domain documentation.

## Before exploring, read these

- `GLOSSARY.md` at the repo root.
- ADRs in `docs/adr/` that touch the area being changed.

If these files do not exist, proceed silently. Domain modeling creates them lazily when terms or decisions are resolved.

## Layout

This is a single-context repository:

- `GLOSSARY.md`
- `docs/adr/`
- `src/`

## Consumer rules

- Use glossary vocabulary in issues, specifications, proposals, and tests.
- Do not use synonyms listed under `Avoid` in the glossary.
- If a needed concept is absent, reconsider the language or identify a gap for domain modeling.
- Explicitly surface any contradiction with an existing ADR rather than silently overriding it.
