# Language pack format (draft 0.1)

**Status: early draft for discussion. Nothing here is final or implemented yet.**

A language pack lets a community teach an assistant how to speak with its people. It is plain text, human-readable, and designed so a non-programmer, such as a teacher or a community volunteer, can write and review one.

## Goals

1. Anyone can create a pack without writing code.
2. A pack works with any model, local or online.
3. A pack is small, versionable and easy to share and review.
4. A pack says who made it, under what license, and what it covers.

## Layout

```
my-language-pack/
  pack.yaml        # name, language, version, license, authors
  voice.md         # tone and manners in this language
  glossary.csv     # words and phrases, with preferred forms
  local-knowledge/ # optional notes: services, customs, places
  tests/           # optional small checks (prompts + expected qualities)
  README.md        # plain-language description for users
```

## pack.yaml (draft)

```yaml
name: hebrew-everyday
language: he
script_direction: rtl
version: 0.1.0
license: CC-BY-4.0        # content license
authors:
  - name: Example Author
summary: Everyday Hebrew for home and very small businesses.
```

## voice.md

Plain prose in the target language, with a few headings:

- **How to address people** (formal or informal, gender, respect for age).
- **Tone** (warm, direct, never pushy).
- **Things to avoid** (machine-translated phrasing, wrong idioms).
- **Examples** of good and bad replies.

## glossary.csv

Columns: `term`, `preferred`, `avoid`, `note`. For example, preferred Hebrew words for common tech and banking terms where models often choose awkward translations.

## local-knowledge/

Short markdown notes a community wants the assistant to know: how to book a local clinic, public holidays, common forms. Notes should be sourced and dated, because they go stale.

## tests/ (optional)

Small prompt-and-expectation files, so a pack author can check that a model follows the pack. Test items for the Hebrew test set will use the same style.

## How the assistant uses a pack (planned)

The assistant loads the pack's voice, glossary and notes into the model's instructions, within the model's limits. Users can switch packs, stack a base language with a local pack, and see exactly what a pack tells the assistant, because it's all plain files.

## Open questions

- How should packs handle regional variants and dialects?
- How do we keep local knowledge fresh and reviewed?
- What's the simplest honest way to show a pack's quality to users?
- How do we credit and license community contributions fairly?

Feedback welcome through issues.
