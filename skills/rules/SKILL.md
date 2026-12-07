---
description: Gestisce le regole di scrittura del libro in style-rules.md: convenzioni di punteggiatura e regole personalizzate come "non usare mai i due punti prima di una subordinata" o "racchiudi sempre i pensieri tra virgolette doppie". Consente di aggiungere, elencare, modificare e rimuovere regole, applicate da write, integrate e revise.
---

# Skill: Rules

> **Lingua**: `book.config.json → language`. L’autore può scrivere in qualsiasi lingua; rispondi sempre in quella configurata. Predefinita: italiano. Adatta alla lingua scelta tutti gli esempi e i modelli di testo mostrati all’autore, mantenendo invariati comandi e identificatori.
Usage:
- `/ghost-writer:rules` — list current rules
- `/ghost-writer:rules add "[rule in natural language]"` — add a rule
- `/ghost-writer:rules remove R[n]` / `edit R[n]`
- `/ghost-writer:rules infer` — fill the Punctuation Conventions from the chapters already written

All rules live in `style-rules.md`. If it doesn't exist, create it from the plugin template.

---

## Adding a Rule

1. Read the author's sentence. Decide whether it is a **punctuation convention** (one value for one element: dialogue marks, dashes, ellipsis…) or a **writing rule** (anything else).
2. Rewrite it as a precise, checkable rule and propose:
   - **Scope**: narration / dialogue / thoughts / all
   - **✅ Right** and **❌ Wrong** example — taken from the book if possible, otherwise invented in the author's voice
3. Ask: *"Is this the rule? (yes / change)"* — one question only.
4. On yes: save with the next ID (`R[n]`) and `Source: author, [date]`.
5. Search the chapters for existing violations and say how many:
   > Saved as R[n]. Found [N] existing violations in [chapters]. Run `/ghost-writer:revise --only rules` to fix them.

If the new rule conflicts with an existing one, show both and ask which wins before saving.

---

## Inferring Conventions

For each row of **Punctuation Conventions**, count the forms used in `chapters/` and propose the dominant one, with counts:
> Dialogue: "" 142 times, '' 9 times → "". Confirm?

Save after confirmation. If the book has no chapters yet, propose the defaults for `book.config.json → language` (see the table at the end of `skills/revise/SKILL.md`).

---

## Listing

Show the two tables compactly. For each writing rule, one line: `R[n] — [rule] ([scope])`.
