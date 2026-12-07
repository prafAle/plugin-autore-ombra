---
description: Esporta il manoscritto assemblato in formato DOCX. Genera un documento Word pulito e corredato di stili appropriati, pronto da inviare a un editor, a un agente letterario o a una casa editrice tradizionale. Eseguila dopo che manuscript-final ha assemblato il manoscritto.
---

# Skill: Export DOCX

> **Lingua**: `book.config.json → language`. L’autore può scrivere in qualsiasi lingua; rispondi sempre in quella configurata. Predefinita: italiano. Adatta alla lingua scelta tutti gli esempi e i modelli di testo mostrati all’autore, mantenendo invariati comandi e identificatori.
Converts the assembled manuscript into a standard DOCX document. The format expected by most literary agents, editors, and traditional publishers.

---

## Prerequisites

Check that `manuscript/[title]-final.md` exists. If not:
> The manuscript hasn't been assembled yet. Run `/ghost-writer:finish` first, then export to DOCX.

---

## What it generates

- **Document styles**: Title, Heading 1 (chapters), Heading 2 (sections), Normal (body text), Block Quote
- **Standard manuscript formatting**: 12pt Times New Roman, double-spaced, 1-inch margins (industry standard for submissions)
- **Cover page**: title, author name, word count
- **Output**: `manuscript/[title]-final.docx`

---

## How to run

This skill generates a Python script and executes it using the computer tool.

Read from `book.config.json`:
- `title` — book title
- `author_profile.name` or `author_voice` — author name  
- `language` — for locale-aware formatting
- `version` — for cover page

Read the manuscript file at `manuscript/[title]-final.md`.

If `export_docx.py` does not exist in the project root, generate it now (see Script section below), then run:

```bash
pip install python-docx --quiet
python3 export_docx.py .
```

---

## Script: export_docx.py

If the file doesn't exist, generate a full Python script and write it to `export_docx.py`. The script must:

- Read `book.config.json` for `title`, `author_profile.name` (or `author_voice`), `language`, `version`
- Locate `manuscript/[title]-final.md`
- Parse the markdown: `# ` headings become Heading 1, `## ` become Heading 2, paragraphs become Normal (body), `> ` blockquotes become Block Quote style
- Build a DOCX using `python-docx`: cover page (title, author, word count), standard manuscript formatting (12pt Times New Roman, double-spaced, 1-inch margins)
- Write the output to `manuscript/[title]-final.docx`

---

## After export

Tell the author:
> DOCX exported to `manuscript/[title]-final.docx`. Ready to send to editors, agents, or collaborators.
>
> The document uses standard manuscript formatting (12pt Times New Roman, double-spaced). If a publisher specifies different requirements, the formatting can be adjusted — just ask.
