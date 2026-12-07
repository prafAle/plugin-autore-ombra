---
description: Riepilogo rapido di tutti i comandi disponibili di Ghost Writer. Mostra le skill raggruppate per fase del flusso di lavoro, con una breve descrizione e un esempio d'uso. Eseguilo quando non ricordi quali funzioni sono disponibili o quale passo fare.
---

# Skill: Aiuto

> **Lingua**: `book.config.json → language`. L’autore può scrivere in qualsiasi lingua; rispondi sempre in quella configurata. Predefinita: italiano. Adatta alla lingua scelta tutti gli esempi e i modelli di testo mostrati all’autore, mantenendo invariati comandi e identificatori.
Mostra tutti i comandi disponibili di Ghost Writer, raggruppati per fase del flusso di lavoro. È di sola lettura: non crea né modifica file.

---

## Prima di iniziare

Prova a leggere `book.config.json`. Se esiste:
- Usa `language` per scegliere la lingua della risposta
- Leggi `book_profile.preset` per mostrare le note specifiche del preset
- Verifica quali fasi di onboarding sono complete, così da indicare il passo successivo più logico

Se `book.config.json` non esiste, rispondi in italiano.

---

## Risposta

```
GHOST WRITER — ELENCO DEI COMANDI
─────────────────────────────────────────────────────────

CONFIGURAZIONE (una volta all'inizio del progetto)

  /ghost-writer:check            Verifica installazione e preparazione del progetto
  /ghost-writer:wizard           Configurazione guidata da zero (conversazionale)
  /ghost-writer:start            Onboarding completo: autore → libro → voce
  /ghost-writer:setup-author     Passo 1: percorso e autorevolezza dell'autore
  /ghost-writer:setup-book       Passo 2: premessa, struttura e preset di genere
  /ghost-writer:setup-voice      Passo 3: profilo della voce a partire dai tuoi testi

─────────────────────────────────────────────────────────

SCRITTURA (per ogni capitolo)

  /ghost-writer:chapter          Ciclo completo: dialogo → bozza → critica → integrazione
  /ghost-writer:ask-before-writing   Dialogo strutturato sulle idee prima della stesura
  /ghost-writer:freeflow         Per chi è bloccato: racconta tutto, organizzo io
  /ghost-writer:write [section]  Genera una sezione nella tua voce
  /ghost-writer:demolish [file]  Critica rigorosa: individua i punti deboli
  /ghost-writer:demolish-persona [persona] [file]   Critica dal punto di vista di un lettore
  /ghost-writer:integrate        Integra nel testo i riscontri della critica

─────────────────────────────────────────────────────────

REVISIONE E QUALITÀ

  /ghost-writer:review [file]    Revisione completa con tutte e 5 le prospettive
  /ghost-writer:consistency-check   Controllo tra capitoli: incoerenze, contraddizioni e promesse disattese
  /ghost-writer:proofread [file] Controllo di grammatica, stile, ritmo e ripetizioni
  /ghost-writer:character-interview [name]   Crea il profilo psicologico di un personaggio
  /ghost-writer:character-check [name] [file]   Verifica la coerenza del personaggio in una scena

─────────────────────────────────────────────────────────

CONCLUSIONE (una volta, alla fine)

  /ghost-writer:finish           Chiusura completa: introduzione → conclusione → controllo → manoscritto
  /ghost-writer:write-opening    Scrive l'introduzione (da eseguire dopo aver completato i capitoli)
  /ghost-writer:write-closing    Scrive la conclusione
  /ghost-writer:manuscript-final Verifica dell'arco narrativo e assemblaggio del manoscritto pronto per l'invio

─────────────────────────────────────────────────────────

ESPORTAZIONE

  /ghost-writer:export-pdf       Esporta il manoscritto in PDF (copertina, indice, impaginazione pulita)
  /ghost-writer:export-epub      Esporta il manoscritto in EPUB (per lettori digitali)
  /ghost-writer:export-docx      Esporta il manoscritto in DOCX (per editor e case editrici)

─────────────────────────────────────────────────────────

PUBBLICAZIONE

  /ghost-writer:site             Crea il sito del libro per GitHub Pages
  /ghost-writer:gallery          Invia il libro alla galleria su claudeghostwriter.com
  /ghost-writer:export-kdp       KDP Ready Pack per Amazon — servizio A PAGAMENTO, prezzo mostrato prima

─────────────────────────────────────────────────────────

STATO E UTILITÀ

  /ghost-writer:session-start    Riepilogo iniziale: a che punto sei e cosa resta da fare
  /ghost-writer:resume           Stato in una riga e un solo suggerimento per il prossimo passo
  /ghost-writer:status           Panoramica del progetto e stato dei capitoli
  /ghost-writer:retune           Modifica il profilo della voce durante il progetto
  /ghost-writer:longform-upgrade Attiva la modalità long-form (consigliata da 10 capitoli in poi)
  /ghost-writer:help             Mostra questo riepilogo

─────────────────────────────────────────────────────────

PROSPETTIVE DI LETTURA (da usare con demolish-persona o review)

  target-reader     Il lettore ideale: accessibilità, rilevanza, coinvolgimento
  hostile-reader    Il critico più severo: tesi infondate, obiezioni ignorate
  domain-expert     Lo specialista: lacune tecniche, affermazioni eccessive
  editor            Il lettore strutturale: ritmo, prosa, arco narrativo
  out-of-target     Chi è fuori dal pubblico: gergo, presupposti impliciti

─────────────────────────────────────────────────────────
```

Al termine del riepilogo, controlla lo stato del progetto e suggerisci il passo successivo più utile:

Se l'onboarding è incompleto:
> → Passo successivo: `/ghost-writer:start` per configurare il profilo autore, la struttura del libro e la voce.

Se ci sono capitoli in lavorazione:
> → Passo successivo: `/ghost-writer:resume` per vedere esattamente a che punto sei.

Se il progetto sembra pronto per l'esportazione:
> → Passo successivo: `/ghost-writer:finish` per concludere il libro e preparare il manoscritto.

Se `book.config.json` non esiste:
> → Nessun progetto trovato. Esegui `/ghost-writer:wizard` per iniziare un nuovo libro da zero.
