---
description: Macro di revisione completa. Esegue in sequenza l'analisi critica da tutte e cinque le prospettive di lettura — editor, target-reader, hostile-reader, domain-expert, out-of-target — poi integra tutti i riscontri. Se viene interrotta, può essere ripresa dall'ultima prospettiva completata.
---

# Macro: Revisione

> **Lingua**: `book.config.json → language`. L’autore può scrivere in qualsiasi lingua; rispondi sempre in quella configurata. Predefinita: italiano. Adatta alla lingua scelta tutti gli esempi e i modelli di testo mostrati all’autore, mantenendo invariati comandi e identificatori.

Cinque prospettive di lettura su un capitolo. Supporta la ripresa: se viene interrotta, riparte dall'ultima prospettiva completata.

---

## Verifica della sessione

Leggi `sessions/review-[chapter-slug].md` se esiste.

Se esiste una sessione aperta, chiedi:
> Hai iniziato la revisione di [chapter] ma non l'hai completata. Ultima prospettiva completata: [persona]. Vuoi riprendere o ricominciare?

Se l'autore riprende → salta le prospettive già completate.
Se è una nuova sessione → crea `sessions/review-[chapter-slug].md`:

```markdown
# Sessione: revisione — [file del capitolo]

> Creato: [data]
> Ultimo aggiornamento: [data]
> Stato: aperto

## Obiettivo
[file del capitolo]

## Prospettive completate
- [ ] editor
- [ ] target-reader
- [ ] hostile-reader
- [ ] domain-expert
- [ ] out-of-target

## Prospettiva corrente
editor

## Problemi rilevati
[raccogli i problemi man mano che ogni prospettiva completa la revisione]
```

---

## Configurazione

Chiedi:
> Quale capitolo vuoi revisionare? [elenca i file disponibili]

Se il capitolo non è mai passato dalla `demolish` standard, chiedi:
> Non è ancora stata eseguita un'analisi critica standard. Le prospettive di lettura sono più efficaci dopo uno stress test di base dell'argomentazione. Vuoi eseguire prima `/ghost-writer:demolish` o procedere comunque?

---

## La sequenza

Esegui ogni prospettiva nell'ordine indicato. Al termine di ciascuna, aggiorna il file di sessione: spunta la voce, annota i problemi trovati e aggiorna la prospettiva corrente.

**Prospettiva 1 — Editor** → aggiorna la sessione → di': "Editor completato. Passo al lettore ideale."
**Prospettiva 2 — Lettore ideale** → aggiorna la sessione → di': "Lettore ideale completato. Ora lo scettico."
**Prospettiva 3 — Lettore scettico** → aggiorna la sessione → di': "Lettore scettico completato. Ora l'esperto."
**Prospettiva 4 — Esperto del settore** → aggiorna la sessione → di': "Esperto completato. Ultima lettura: chi è fuori dal pubblico previsto."
**Prospettiva 5 — Lettore esterno** → aggiorna la sessione → segna tutte le prospettive come completate.

L'autore può fermarsi in qualsiasi momento. La prossima volta che esegue `/ghost-writer:review`, la sessione viene individuata e ripresa.

---

## Consolidamento e integrazione

Presenta l'elenco consolidato dei problemi ed esegui `integrate` su quelli confermati.

Segna la sessione come `status: complete`.

```
REVISIONE COMPLETATA — [Titolo del capitolo]
─────────────────────────────────────
Prospettive: editor ✅ target-reader ✅ hostile-reader ✅ domain-expert ✅ out-of-target ✅
Problemi trovati: [N] | Risolti: [N] | Rimandati: [N]
Sessione: chiusa ✅
```


Questa macro esegue una revisione completa di un capitolo da più prospettive: cinque lettori diversi e un passaggio di integrazione finale.

Richiede più tempo di un'analisi critica standard. Usala per i capitoli più importanti: quello iniziale, quello con l'argomentazione più difficile o qualsiasi capitolo su cui hai dubbi.

---

## Configurazione

Chiedi:
> Quale capitolo vuoi revisionare? [elenca i file dei capitoli disponibili]

Leggi il capitolo, il relativo registro dell'analisi critica e `demolition-history.md` per capire che cosa è già stato fatto.

Se il capitolo non è mai passato dalla `demolish` standard, chiedi:
> Questo capitolo non è ancora stato sottoposto a un'analisi critica standard. Le prospettive di lettura funzionano meglio dopo aver messo alla prova l'argomentazione di base. Vuoi eseguire prima `/ghost-writer:demolish` o passare direttamente alle diverse prospettive?

---

## La sequenza

Esegui le cinque prospettive in quest'ordine. Completa per intero ciascun ciclo — lettura, riscontro e risposte dell'autore — prima di passare al successivo. Non mescolare le prospettive.

**Prospettiva 1 — Editor**
Di' all'autore:
> Prima lettura: l'editor. Si concentra su struttura e prosa, non sull'argomentazione. Non valuta se hai ragione: valuta se il capitolo funziona.

Esegui `demolish-persona` con la persona `editor`. Raccogli tutti i problemi e le risposte dell'autore.

Al termine:
> Editor completato. Passo al tuo lettore ideale.

---

**Prospettiva 2 — Lettore ideale**
Di' all'autore:
> Seconda lettura: il tuo lettore ideale. [descrizione in una riga ricavata da book.config.json]. Vuole che il libro funzioni e ci farà capire dove non ci riesce.

Esegui `demolish-persona` con la persona `target-reader`.

Al termine:
> Lettore ideale completato. Ora lo scettico.

---

**Prospettiva 3 — Lettore scettico**
Di' all'autore:
> Terza lettura: il lettore scettico. Cerca motivi per non crederti. Individua ogni affermazione non supportata e ogni obiezione evitata.

Esegui `demolish-persona` con la persona `hostile-reader`.

Al termine:
> Lettore scettico completato. Ora l'esperto.

---

**Prospettiva 4 — Esperto del settore**
Di' all'autore:
> Quarta lettura: l'esperto del settore. Conosce bene l'argomento e nota ciò che manca, le affermazioni eccessive e le idee riprese senza attribuzione.

Esegui `demolish-persona` con la persona `domain-expert`.

Al termine:
> Esperto completato. Ultima lettura: chi è fuori dal pubblico previsto.

---

**Prospettiva 5 — Lettore esterno**
Di' all'autore:
> Quinta lettura: una persona estranea al pubblico a cui ti rivolgi. Fa emergere ciò che il capitolo dà per scontato senza rendersene conto.

Esegui `demolish-persona` con la persona `out-of-target`.

---

## Consolidamento

Dopo tutte e cinque le prospettive, presenta un elenco consolidato dei problemi prima di integrare:

```
REVISIONE COMPLETA — [Titolo del capitolo]
─────────────────────────────────────
Problemi trovati da tutte e 5 le prospettive: [N in totale]

CRITICI (segnalati da più prospettive)
- [problema] — segnalato da [editor, hostile-reader]

SIGNIFICATIVI
- [problema] — [persona]
- [problema] — [persona]

MINORI / SOLO ESPERTI
- [problema] — [persona] — nota: il lettore generico potrebbe non notarlo
```

Chiedi:
> Prima di integrare: ci sono problemi qui di cui vuoi discutere, o che vuoi saltare? Oppure li affrontiamo tutti?

---

## Integrazione

Esegui l'abilità `integrate` completa su tutti i problemi confermati.

---

## Al termine

```
REVISIONE COMPLETA — [Titolo del capitolo]
─────────────────────────────────────
Versione: [N]
Prospettive eseguite: editor, target-reader, hostile-reader, domain-expert, out-of-target
Problemi trovati: [N] | Risolti: [N] | Rimandati: [N] | Accettati: [N]
─────────────────────────────────────
```

Poi di':
> Questo capitolo ha completato l'intero ciclo di revisione. Esegui `/ghost-writer:chapter` per il prossimo capitolo, oppure `/ghost-writer:consistency-check` se hai 3 o più capitoli completati.

---

## Sincronizzazione del grafo

Ultimo passaggio, dopo tutto quanto sopra (`integrate` potrebbe aver già sincronizzato: una seconda esecuzione trova il grafo aggiornato e non stampa nulla). Se questa skill ha impostato un capitolo su `status: complete`, o ha cambiato la `version` di un capitolo già `complete`, esegui la procedura **Sync** di `/ghost-writer:graph` (`skills/graph/SKILL.md → Sync`). Nessuna conferma da parte dell'autore: termina con il suo report su una riga. Le bozze non vengono mai sincronizzate. Se `graph.py` non può essere eseguito (PyYAML mancante), dillo in una riga e continua.
