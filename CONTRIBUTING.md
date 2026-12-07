# Collaborare a questo libro

Questo libro è un repository Git. La collaborazione funziona come in qualsiasi progetto software.

---

## Scrittura individuale

Scrivi direttamente su `main`. Non servono branch.

---

## Scrittura a più mani

Ogni autore lavora sul proprio branch.

```bash
# L'autore A lavora al capitolo 3
git checkout -b chapter-03-draft

# Scrivi, sottoponi a critica e integra
# Al termine:
git add chapters/03-*.md book-memory.md demolition-history.md
git commit -m "Chapter 3: first complete cycle v1.1"
git push origin chapter-03-draft
```

Apri una PR quando il capitolo è pronto per la revisione dell'altro autore. Discutete nei commenti della PR eventuali divergenze sulle scelte di integrazione e risolvetele prima del merge.

---

## Coinvolgimento dell'editor

L'editor lavora su un branch di revisione:

```bash
git checkout -b editorial-review-ch3
# Esegui /ghost-writer:review oppure /ghost-writer:demolish-persona
# Proponi le modifiche tramite integrate
git commit -m "Editorial: persona review Ch.3 — 4 issues flagged"
git push
```

L'autore esamina la PR, accetta o rifiuta le modifiche ed esegue il merge.

---

## Cosa includere nel commit

Includi sempre insieme nel commit:
- Il file del capitolo (`chapters/NN-*.md`), con il registro dell'analisi critica e il campo `summary` nel frontmatter
- `book-memory.md` oppure il file pertinente `memory/part-N.md`
- `demolition-history.md`
- `outline.md` se è cambiato lo stato
- `project-state.md`: esegui il commit al termine di ogni sessione, così i collaboratori trovano una sintesi aggiornata
- `voice-sample.md` se è stato aggiornato (dopo write o integrate)

Convenzione per i messaggi di commit:
```
[chapter N] action: description
```

Esempi:
```
[ch3] draft: first version
[ch3] demolish: cycle 1 — 3 issues resolved, 1 deferred
[ch3] integrate: v1.1 — falsifiability issue resolved
[ch5] write-opening: introduction draft
[book] consistency-check: part 1 audit complete
[book] session: end of day — ch4 demolition in progress
```

---

## Risoluzione dei conflitti

È più probabile che si verifichino conflitti di merge in `book-memory.md` e `demolition-history.md`, perché entrambi gli autori potrebbero aggiornarli contemporaneamente.

Risolvi i conflitti manualmente: sono file di testo semplice e i conflitti sono leggibili; di solito la soluzione corretta è mantenere entrambe le voci.

I file in `sessions/` sono personali: non sono previsti conflitti se ogni autore usa nomi di sessione diversi.

## Pubblicazione di una release

1. Aggiorna `version` in `.claude-plugin/plugin.json` e `.claude-plugin/marketplace.json`, poi aggiungi una sezione `## [x.y.z]` a `CHANGELOG.md`.
2. Esegui il merge su `main`, poi crea e invia il tag:

   ```bash
   git tag vx.y.z && git push origin vx.y.z
   ```

Il workflow `Release` verifica che il tag corrisponda a entrambi i manifest, crea il file `.plugin` con `git archive` (escludendo `.github/`) e pubblica una release GitHub con le note del CHANGELOG. Link stabile per il download: `https://github.com/simonediroma/claude-ghost-writer/releases/latest/download/ghost-writer.plugin`.
