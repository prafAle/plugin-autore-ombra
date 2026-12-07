---
description: Macro di onboarding guidato. Esegue l'intera sequenza di configurazione: intervista all'autore, definizione del libro con preset di genere e profilo della voce. Supporta la ripresa: se l'onboarding viene interrotto, riparte dall'ultima sessione completata.
---

# Macro: Avvio

> **Lingua**: `book.config.json → language`. L'autore può scrivere in qualsiasi lingua; rispondi sempre in quella configurata. Predefinita: italiano. Adatta alla lingua scelta tutti gli esempi e i modelli di testo mostrati all’autore, mantenendo invariati comandi e identificatori.

Questa macro esegue l'intera sequenza di onboarding. Supporta la ripresa: se l'autore si è fermato a metà, riparte dal punto raggiunto.

---

## Verifica della sessione

Read `sessions/start.md` if it exists.

Se esiste e `status: open`, di':
> Hai iniziato l'onboarding ma non l'hai completato. Ecco a che punto eri:
> [show completed steps and current step]
> Vuoi riprendere o ricominciare?

Se riprende → salta le sessioni completate e inizia dal passaggio corrente.
Se ricomincia → sovrascrivi `sessions/start.md`.

If no session file exists → create `sessions/start.md`:

```markdown
# Session: start

> Created: [date]
> Last updated: [date]
> Status: open

## Steps completed
- [ ] setup-author
- [ ] setup-book
- [ ] setup-voice

## Current step
setup-author
```

---

## Come funziona

Controlla `book.config.json` per determinare lo stato:
- Se il file non esiste, suggerisci prima `/ghost-writer:wizard`: > "Sembra che tu stia iniziando da zero. Se non sai ancora che tipo di libro vuoi scrivere, `/ghost-writer:wizard` è più semplice: configura tutto attraverso una conversazione. Oppure continua qui per seguire l'onboarding strutturato completo."
- `wizard_setup: true` exists → skip Session 2, go to Session 3 (voice only)
- `author_profile` missing → Session 1
- `book_profile` missing → Session 2
- `author_voice` incomplete → Session 3
- Tutto completato → di': > La configurazione è già completa. Esegui `/ghost-writer:chapter` per iniziare a scrivere.

Al termine di ogni sessione, aggiorna `sessions/start.md`: spunta il passaggio, aggiorna il passaggio corrente e la data.

When all three complete, mark `status: complete`.

---

## Sessione 1 — Chi sei

Di' all'autore:
> Configuriamo il tuo libro. Saranno tre brevi sessioni; cominciamo da te: chi sei come autore?

Esegui `setup-author`. Al termine, aggiorna il file della sessione. Di':
> Profilo autore salvato. Possiamo continuare ora oppure puoi eseguire `/ghost-writer:start` per riprendere più tardi.

---

## Sessione 2 — Di cosa parla il libro

Tell the author:
> Ora definiamo il libro: cosa sostiene, a chi si rivolge e come sarà strutturato.

Run `setup-book`. On complete, update session file. Say:
> Profilo del libro salvato. Possiamo continuare ora oppure puoi eseguire `/ghost-writer:start` per riprendere più tardi.

---

## Sessione 3 — Che voce avrà

Tell the author:
> Ultima sessione: la tua voce. Ti farò qualche domanda e, se ne hai uno, analizzeremo un tuo testo.

Esegui `setup-voice`. Al termine, imposta lo stato della sessione su `status: complete`.

---

## Al completamento

```
CONFIGURAZIONE COMPLETATA — [Titolo del libro]
─────────────────────────────
Preset di genere: [preset]
Autore:           [una riga]
Libro:             [premessa]
Voce:              [descrizione della voce]
Capitoli previsti: [N]
─────────────────────────────
```

Say:
> Esegui `/ghost-writer:chapter` per scrivere il tuo primo capitolo.
