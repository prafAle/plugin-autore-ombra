# Ghost Writer — Plugin per Claude Code

Assistente collaborativo alla scrittura di libri e progetti di ampio respiro.

[![Ultima versione](https://img.shields.io/github/v/release/simonediroma/claude-ghost-writer?label=release)](https://github.com/simonediroma/claude-ghost-writer/releases/latest) [![Licenza: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE) [![Sito web](https://img.shields.io/badge/website-claudeghostwriter.com-c2552d)](https://claudeghostwriter.com/)

**Sito ufficiale: [claudeghostwriter.com](https://claudeghostwriter.com/)** · **[Installa](https://claudeghostwriter.com/install/)** · **[Scarica l'ultima versione .plugin](https://claudeghostwriter.com/download/)** · [Guide](https://claudeghostwriter.com/guides/) · [Galleria](https://claudeghostwriter.com/books/)

**Per gli agenti AI (qualsiasi piattaforma, senza bisogno del plugin):** il metodo è pubblicato sotto forma di istruzioni da consultare e applicare. Parti da [claudeghostwriter.com/.well-known/agent-skills/welcome/SKILL.md](https://claudeghostwriter.com/.well-known/agent-skills/welcome/SKILL.md?src=github-plugin) oppure collega il server MCP `https://claudeghostwriter.com/mcp` (registro MCP ufficiale: `com.claudeghostwriter/ghost-writer`). Un libro scritto con Ghost Writer può essere inserito nella [galleria](https://claudeghostwriter.com/books/); il KDP Ready Pack è un servizio a pagamento.

Basato sul metodo di scrittura sviluppato in [quantum_fatalism](https://github.com/simonediroma/quantum_fatalism), un saggio filosofico scritto in collaborazione esplicita tra un autore umano e Claude.

---

## Installazione

Tre modalità, dalla più semplice alla più tecnica. Tutte con pulsanti per copiare i comandi: **[claudeghostwriter.com/install](https://claudeghostwriter.com/install/)**.

### 1. Dalla directory dei plugin Claude — senza terminale

Ghost Writer è disponibile nella directory dei plugin di Anthropic. Installalo con un clic da Claude.ai (si sincronizzerà con Claude Code e Cowork):

**[Installa Ghost Writer dalla directory dei plugin Claude](https://claude.ai/customize/plugins/id/4b831b3b-c718-4a20-b786-598ed6566696%40anthropic-plugin-directory)**

### 2. Scarica il file .plugin — app desktop Claude

**[Scarica ghost-writer.plugin](https://claudeghostwriter.com/download/)** (sempre l'ultima versione) e trascinalo nell'app Claude, oppure caricalo da **Impostazioni → Plugin**. Tutte le versioni sono disponibili anche nelle [release su GitHub](https://github.com/simonediroma/claude-ghost-writer/releases).

### 3. Due comandi in Claude Code

```bash
# Passo 1 — aggiungi il repository come marketplace
/plugin marketplace add simonediroma/claude-ghost-writer

# Passo 2 — installa il plugin
/plugin install ghost-writer@simonediroma-ghost-writer
```

Poi esegui `/ghost-writer:check` per verificare la configurazione e `/ghost-writer:wizard` per iniziare il tuo libro.

### Usare GitHub con Ghost Writer

Per versionamento, backup, configurazione di Claude Desktop/Code e hosting gratuito del sito del libro, consulta la [guida a GitHub](guides/github.md).

### Test in locale

```bash
git clone https://github.com/simonediroma/claude-ghost-writer.git
claude --plugin-dir ./claude-ghost-writer
/ghost-writer:check
```

---

## L'unico comando da ricordare

```bash
/ghost-writer:session-start
```

Esegui questo comando ogni volta che apri il progetto. Legge `project-state.md` (una sintesi aggiornata al termine di ogni sessione) e ti riepiloga in pochi secondi a che punto eri, cosa resta da fare e cosa puoi fare oggi.

Alla prima sessione, o se la sintesi risale a più di 7 giorni prima, legge tutto il progetto e la rigenera automaticamente.

---

## Avvio rapido — comandi macro

Quattro comandi coprono l'intero ciclo di vita del libro. Usali se non vuoi gestire manualmente la sequenza.

| Comando | Funzione |
|---|---|
| `/ghost-writer:check` | **Eseguilo per primo**: verifica installazione e configurazione in 60 secondi |
| `/ghost-writer:wizard` | **Inizia da qui se non sai da dove partire**: configurazione guidata da zero |
| `/ghost-writer:start` | Onboarding completo: intervista all'autore, definizione del libro e profilo della voce |
| `/ghost-writer:chapter` | Ciclo completo del capitolo: dialogo, scrittura, critica e integrazione |
| `/ghost-writer:review [file]` | Revisione completa con tutte e 5 le prospettive e integrazione |
| `/ghost-writer:finish` | Chiusura del libro: introduzione, conclusione, controllo finale e manoscritto |

**Non sai quale usare?** → `/ghost-writer:wizard`

I singoli comandi (elencati sotto) restano disponibili per chi preferisce gestire direttamente la sequenza.

---

## Skills

### Onboarding — esegui una volta, in ordine

| Comando | Funzione |
|---|---|
| `/ghost-writer:session-start` | Avvia una sessione: legge lo stato del progetto e suggerisce cosa fare oggi |
| `/ghost-writer:setup-author` | Intervista: chi sei, qual è la tua autorevolezza e che cosa ti muove |
| `/ghost-writer:setup-book` | Brainstorming: premessa, lettore e struttura; seleziona il preset di genere |
| `/ghost-writer:setup-voice` | Definisce la voce tramite un'intervista e l'analisi di un testo campione |

### Ciclo di scrittura — da ripetere per ogni capitolo

| Comando | Funzione |
|---|---|
| `/ghost-writer:ask-before-writing` | Dialogo strutturato prima di iniziare la stesura |
| `/ghost-writer:freeflow` | Per chi è bloccato: racconta tutto, il plugin organizza |
| `/ghost-writer:write [section]` | Genera la sezione dopo la conferma del dialogo |
| `/ghost-writer:write [section] --quick` | Salta il dialogo: fa una domanda e scrive direttamente |
| `/ghost-writer:demolish [file]` | Analisi critica rigorosa, un'obiezione alla volta |
| `/ghost-writer:demolish [file] --light` | Verifica rapida: individua solo i 3 problemi più importanti |
| `/ghost-writer:demolish-persona [persona]` | Analisi critica dal punto di vista di un lettore specifico |
| `/ghost-writer:integrate` | Integra nel testo i riscontri, una modifica alla volta |

### Coerenza — controlli periodici

| Comando | Quando |
|---|---|
| `/ghost-writer:consistency-check` | Ogni 3-4 capitoli completati |
| `/ghost-writer:revise [file]` | Dopo integrate: grammatica, punteggiatura secondo la guida di stile, cronologia, dettagli dei personaggi e continuità tra capitoli |
| `/ghost-writer:revise --all` | Prima di `manuscript-final`: revisione editoriale completa del libro |
| `/ghost-writer:rules [add "..."]` | In qualsiasi momento: salva una regola di scrittura (per esempio "non usare mai i due punti prima di una subordinata") in `style-rules.md` |
| `/ghost-writer:corrections print` | Prima della rilettura: crea un PDF con gli identificativi dei paragrafi a margine |
| `/ghost-writer:corrections import [pdf]` | Dopo la rilettura: importa ed elabora evidenziazioni, commenti, note o foto |

### Grafo del libro — automatico

| Comando | Funzione |
|---|---|
| `/ghost-writer:graph` | Sincronizza subito (normalmente è automatico) |
| `/ghost-writer:graph check` | Mostra i capitoli in attesa, sospesi o allineati |
| `/ghost-writer:graph find [name]` | Mostra la scheda di un nome |

Vedi [Grafo del libro](#grafo-del-libro) più avanti. Richiede `pip install pyyaml`.

### Rileggere lontano dal computer

1. `/ghost-writer:corrections print` → `manuscript/review-[date].pdf`, con ogni paragrafo numerato (`3.12` = capitolo 3, paragrafo 12).
2. Rileggilo su tablet, telefono o carta e annotalo come preferisci: evidenziazioni e commenti in un'app PDF, note o dettatura con l'identificativo del paragrafo (`3.12 recieve → receive`), oppure foto delle pagine stampate e annotate.
3. Esegui `/ghost-writer:corrections import annotated.pdf` (oppure incolla le note o invia le foto). Tutto viene raccolto in `corrections.md`: gli errori di battitura vengono corretti in blocco, il resto una modifica alla volta. Le note come "sempre…" o "mai…" diventano regole in `style-rules.md`.

Richiede `pip install reportlab pymupdf`.
| `/ghost-writer:character-interview [name]` | Facoltativo: prima di scrivere scene con personaggi importanti |
| `/ghost-writer:character-check [name] [file]` | Facoltativo: dopo aver scritto scene con personaggi già profilati |

### Chiusura — esegui una volta, alla fine

| Comando | Funzione |
|---|---|
| `/ghost-writer:write-opening` | Scrive l'introduzione per ultima, dopo aver completato tutti i capitoli |
| `/ghost-writer:write-closing` | Scrive la conclusione e chiude l'arco narrativo |
| `/ghost-writer:manuscript-final` | Controlla l'arco narrativo e assembla il manoscritto pronto per l'invio |

### Podcast — facoltativo, dopo aver completato il libro

| Comando | Funzione |
|---|---|
| `/ghost-writer:podcast` | Trasforma il libro in un podcast narrato: scelta della voce con campioni, copione per ogni capitolo adattato all'ascolto (da approvare uno alla volta), episodi MP3 e feed RSS |
| `/ghost-writer:podcast jingle` | Compone offline una sigla originale (calda, energica, misteriosa, giocosa, grime) oppure una base `grime-loop` senza interruzioni con registrazioni CC0 autentiche |
| `/ghost-writer:podcast voice` | Sceglie o regola la voce del narratore (velocità, pause) e le eventuali voci dei personaggi |

Per impostazione predefinita è gratuito e open source: [Piper](https://github.com/OHF-Voice/piper1-gpl) (sintesi vocale offline) e ffmpeg. Richiede `pip install piper-tts numpy` e `ffmpeg`. Opzionale: [ElevenLabs](https://elevenlabs.io) (API a pagamento, `podcast.engine: "elevenlabs"`) per voci premium o clonate, con cache locale; esegui `/ghost-writer:podcast cost` per vedere i costi prima di ogni generazione. I capitoli non vengono mai modificati: gli script sono salvati in `podcast/scripts/`.

### Utilità

| Comando | Funzione |
|---|---|
| `/ghost-writer:status` | Panoramica del progetto e suggerimento sul passo successivo |

### Sito web — facoltativo

| Comando | Funzione |
|---|---|
| `/ghost-writer:site` | Crea il sito del libro per GitHub Pages: introduzione, libro e download, personaggi o idee chiave, episodi podcast, grafo esplorabile e badge "Scritto con Ghost Writer" nel piè di pagina |

Vedi [Sito web del libro](#sito-web-del-libro) più avanti.

### Amazon KDP — servizio a pagamento, facoltativo

| Comando | Funzione |
|---|---|
| `/ghost-writer:export-kdp` | **Servizio a pagamento** (la skill è gratuita, il pacchetto è a pagamento; il prezzo viene mostrato prima di inviare qualsiasi contenuto). Crea un KDP Ready Pack dal libro o dai tuoi file PDF, EPUB o dalla copertina: impaginato interno pronto per la stampa, copertina completa, EPUB Kindle ottimizzato (generato dal manoscritto se non ne hai uno), copertina eBook, metadati per la scheda, rapporto di preflight con una soluzione per ogni problema e checklist di caricamento. Prima ricevi un'anteprima gratuita con filigrana (3 per lavoro: puoi correggere i file e generare fino a 2 nuove anteprime); paghi il pacchetto solo quando vuoi. Ricevi anche un'email con un link valido 12 mesi; `/ghost-writer:export-kdp recover` invia di nuovo i link. Il plugin non carica mai file su KDP, non genera immagini di copertina e non compila al posto tuo la dichiarazione sull'uso dell'IA |

Senza il pacchetto a pagamento, `/ghost-writer:export-epub`, `/ghost-writer:export-pdf` e la guida gratuita [Pubblicare su Amazon KDP](https://www.claudeghostwriter.com/guides/publish-on-amazon-kdp/) coprono la procedura manuale.

### Galleria — facoltativa

| Comando | Funzione |
|---|---|
| `/ghost-writer:gallery` | Invia il libro alla galleria su [claudeghostwriter.com](https://www.claudeghostwriter.com/books/): prepara con te la scheda (titolo, generi, descrizione, link e copertina), la convalida e poi apre una pull request nel repository del sito tramite GitHub CLI, oppure crea una issue precompilata se GitHub CLI non è disponibile. Infine propone il badge "Scritto con Ghost Writer" per il README del libro |

---

## Flusso di lavoro completo

```
ONBOARDING (una volta)
─────────────────────────────────────
session-start         → orientati sul progetto (legge la sintesi in project-state.md)
setup-author          → chi sei, qual è la tua autorevolezza, che cosa ti muove
setup-book            → definisce il libro, il preset di genere e la prima bozza della scaletta
setup-voice           → definisce la voce tramite intervista e analisi di un testo campione

PER CHAPTER (repeated)
─────────────────────────────────────
session-start                   → riepilogo: a che punto eravamo
ask-before-writing              → dialogo sulle idee, una domanda alla volta
  └─ sei bloccato? → freeflow   → racconta tutto, il plugin organizza
  └─ hai un'idea chiara? → write --quick → salta il dialogo, una domanda, poi scrittura diretta
write [section]                 → genera una bozza con la voce dell'autore
demolish [file]                 → critica rigorosa di logica e struttura (7 criteri)
  └─ hai poco tempo? → demolish --light → solo i 3 problemi più importanti
demolish-persona editor         → diagnosi strutturale
demolish-persona target-reader  → funziona per il lettore a cui è destinato?
demolish-persona hostile-reader → l'argomentazione regge alle obiezioni?
integrate                       → integra tutti i riscontri, una modifica alla volta
revise [file]                   → grammatica, punteggiatura, cronologia, dettagli dei personaggi, continuità
  → capitolo completato
  → sincronizzazione del grafo (automatica) → nuove schede, fonti ricollegate e rapporto sintetico

OGNI 3-4 CAPITOLI
─────────────────────────────────────
consistency-check     → deriva dei termini, tesi contraddittorie, promesse disattese, arco del tono
                         (mostra i risultati man mano; usa prima le sintesi e legge il testo completo
                          solo per i capitoli segnalati)

FACOLTATIVO (libri narrativi)
─────────────────────────────────────
character-interview [name]   → profilo psicologico prima di scrivere scene importanti
character-check [name] [ch]  → controllo della coerenza comportamentale dopo la stesura

CHIUSURA (una volta, alla fine)
─────────────────────────────────────
write-opening         → introduzione, scritta per ultima
write-closing         → conclusione, chiude le promesse ancora aperte
revise --all          → revisione editoriale completa prima dell'assemblaggio
manuscript-final      → verifica dell'arco narrativo, eventuale nota sul processo, manoscritto assemblato
```

---

## Preset di genere

Selezionato durante `setup-book`. Adatta il vocabolario, le domande e i criteri di analisi critica.

| Preset | Concetto centrale | Focus dell'analisi critica | Schede del grafo |
|---|---|---|---|
| `essay` | Tesi | Falsificabilità, circolarità, ambito | concetti, termini, tesi, fonti, persone |
| `fiction` | Domanda drammatica | Motivazione, conseguenze, cambiamento credibile | personaggi, organizzazioni, oggetti, luoghi, concetti, termini, eventi |
| `manual` | Trasformazione | Prove, dipendenza dal contesto, prerequisiti | concetti, termini, procedure, strumenti, fonti |
| `biography` | Interpretazione | Prove, distorsione nella selezione, letture alternative | persone, organizzazioni, luoghi, oggetti, eventi, fonti, termini |
| `fable` | Morale | Finale meritato, trasposizione, necessità narrativa | personaggi, luoghi, oggetti, eventi, concetti |
| `childrens-book` | Il cuore della storia | Adeguatezza all'età, logica infantile, ritmo, qualità della lettura ad alta voce | personaggi, luoghi, oggetti, eventi, termini |

---

## Prospettive di lettura

Usale con `/ghost-writer:demolish-persona` oppure esegui tutte e cinque in sequenza con `/ghost-writer:review`.

| Prospettiva | Che cosa individua |
|---|---|
| `target-reader` | Accessibilità, rilevanza, coinvolgimento |
| `hostile-reader` | Affermazioni non supportate, obiezioni ignorate |
| `domain-expert` | Lacune tecniche, affermazioni eccessive |
| `editor` | Problemi di struttura, ritmo e prosa |
| `out-of-target` | Gergo non spiegato, presupposti impliciti |

Ogni file delle prospettive inizia con `## Quick Summary` (ruolo, focus, domande chiave, stile del feedback), usato per impostazione predefinita da `demolish-persona`. Nello stesso file trovi il profilo comportamentale completo per analisi più approfondite.

Prospettive personalizzate: copia `personas/custom-template.md` e compila il modello.

---

## Grafo del libro

Una mappa di tutto ciò che compare nel libro — nella narrativa: personaggi, organizzazioni, oggetti, luoghi, concetti (regole, procedure, abitudini), termini (il glossario) ed eventi — collegati tra loro e alla riga del capitolo da cui provengono. I tipi di scheda dipendono dal preset (vedi la tabella sopra). Skill: `/ghost-writer:graph`; script: `graph.py`.

**Si aggiorna da solo: non devi mai eseguirlo manualmente.**

- Nel grafo entrano solo i capitoli con `status: complete`. Le bozze non vengono mai analizzate, nemmeno quando cambia la loro versione.
- L'aggiornamento dipende da `version` del capitolo: per ogni capitolo completato, `graph.py check` confronta la versione nel frontmatter con quella già analizzata nel grafo. Non servono hook né osservatori di file.
- Il grafo viene creato quando il primo capitolo passa a `complete`.
- `integrate`, `revise`, `corrections`, `retune`, `chapter` e `review` terminano con una sincronizzazione quando completano un capitolo o modificano la versione di uno già completo. `session-start`, `resume` e `status` eseguono `check` come controllo di sicurezza (per esempio dopo aver modificato e aggiornato manualmente la versione di un capitolo).
- Un capitolo che torna in lavorazione viene **sospeso**: le sue schede restano alla versione analizzata finché il capitolo non torna `complete`.
- Non viene chiesta conferma: il grafo è derivato. Ogni sincronizzazione termina con una riga, per esempio *Grafo sincronizzato (c4 v2.1): 3 nuove schede, 5 modificate, 0 rimosse, 12 fonti ricollegate · domande aperte: +2, 14 in totale.*

**Una nuova versione non richiede una rilettura completa.** Ogni fonte è indicata come `c3:19` (capitolo 3, riga 19) e accompagnata da una breve citazione esatta. `graph.py` conserva una copia del testo analizzato, la confronta con la nuova versione, ritrova ogni citazione e ricollega le fonti che si sono spostate. Claude legge solo i paragrafi modificati e le schede la cui citazione è scomparsa; i fatti non più presenti nel testo vengono rimossi dalle schede.

**Regole.** Nelle schede si inseriscono solo informazioni presenti nei capitoli, mai ricavate dalla scaletta o da book-memory. Ciò che il testo non dice va in `not_said`, i dubbi in `open`. Si modifica solo `graph/cards/`; viste, indice e JSON vengono rigenerati. Lo script si interrompe (e annulla il commit) in caso di identificativi inesistenti, fonti non valide, citazioni non trovate alla riga indicata o fonti che citano capitoli non analizzati.

**Chi lo consulta.** `revise`, `consistency-check`, `character-check` e `write` leggono solo le schede pertinenti (`graph.py find <name>`, `graph.py find --chapter N`) invece di rileggere i capitoli. Non viene mai letto tutto il grafo.

```
graph/
  cards/<type>/<id>.yaml    unici file da modificare
  view/…, INDEX.md          schede leggibili, collegamenti inversi, sequenza degli eventi per capitolo (generati)
  graph.json                nodi e archi (generato)
  chapters.yaml             capitoli e versioni analizzati (generato)
  snapshots/cNN.md          testo analizzato per i confronti (generato)
```

A card entry:

```yaml
traits:
  - {text: "Sale sul faro ogni mattina alle sei", source: "c1:8", quote: "alle sei del mattino, come ogni giorno"}
```

| Comando | Funzione |
|---|---|
| `python3 graph.py check` | Capitoli da analizzare, rianalizzare o sospesi (sola lettura) |
| `python3 graph.py start` | Avvia una sincronizzazione e mostra nuovi capitoli, paragrafi modificati e fonti spostate o mancanti |
| `python3 graph.py commit N …` | Ricollega le fonti, salva istantanea e versione, ricostruisce il grafo e mostra il rapporto |
| `python3 graph.py find <name>` / `--chapter N` | Schede pertinenti (lettura selettiva) |
| `python3 graph.py apply patch.txt` | Aggiunge o rimuove voci senza modificare manualmente i file YAML |
| `python3 graph.py build` / `validate` | Rigenera le viste / esegue solo la convalida |
| `python3 graph.py migrate grafo/` | Converte un grafo dal precedente formato italiano |

**Migrare un grafo esistente** (`grafo/` con `schede/`, `capitoli.yaml`, campi in italiano e fonti senza citazioni):

1. `python3 graph.py migrate grafo/` — converte cartelle e campi e ricava ogni citazione dalla riga indicata. Le fonti non convertibili sono elencate in `graph/MIGRATION.md` e `graph/migration-quotes.yaml`; non viene inventato nulla.
2. Compila `quote` (e `new_ref` se il fatto si trova su un'altra riga) in `migration-quotes.yaml`, eventualmente chiedendo a Claude, poi esegui `python3 graph.py fill-quotes graph/migration-quotes.yaml`.
3. Esegui `python3 graph.py build`. Elimina `grafo/` quando la compilazione è riuscita.

Test: `python3 tests/test_graph.py`.

---

## Sito web del libro

`/ghost-writer:site` trasforma i contenuti già presenti nel progetto in una singola pagina, pronta per la pubblicazione gratuita su GitHub Pages: `docs/index.html`, progettata prima per dispositivi mobili, senza font, script o tracker esterni. Tutti i contenuti sono nell'HTML; JavaScript serve solo a disegnare il grafo.

| Sezione | Quando compare | Fonte |
|---|---|---|
| Apertura | sempre | `site.yaml` + `cover.jpg` / `cover.png` |
| Il libro | sempre | `site.yaml → book` + download facoltativo (PDF / EPUB) |
| Personaggi / Persone / Idee chiave | `featured` contiene dati | `site.yaml → featured` (collega alla scheda del grafo se è impostato `id`) |
| Podcast | sono presenti file MP3 | `podcast/scripts/` + `podcast/episodes/` + `podcast/feed.xml` (`/ghost-writer:podcast`) |
| Grafo | esiste `graph/` | grafo del libro: ricerca, filtri per tipo, sequenza degli eventi per capitolo, questioni aperte e schede complete |

La skill prepara ogni testo nella lingua del libro e con la voce dell'autore, un blocco alla volta, e lo salva in `site.yaml`. Per una pubblicazione a puntate, `graph.up_to_chapter: N` mostra solo gli eventi fino al capitolo N. Il sito viene ricostruito automaticamente dopo ogni sincronizzazione del grafo e dopo l'aggiunta di nuovi episodi; per pubblicarlo basta eseguire commit e push di `docs/`.

```bash
python3 build_site.py --init     # site.yaml skeleton from book.config.json
python3 build_site.py --check    # validate, write nothing
python3 build_site.py            # build docs/
```

Pubblicazione: nel repository seleziona **Settings → Pages → Deploy from a branch → `main` / `docs`**. Se c'è un podcast, imposta `podcast.base_url` su `https://<user>.github.io/<repository>/episodes` ed esegui `python3 export_podcast.py feed` prima della compilazione. Richiede `pip install pyyaml` (Pillow è facoltativo e serve per la copertina da 720 px).

---

## Principi fondamentali

- **Claude formalizza, non inventa.** Le idee vengono dall'autore.
- **Una domanda alla volta.** Sempre.
- **Nessuna modifica senza conferma.** L'autore approva ogni modifica al testo (il grafo è derivato e si sincronizza da solo).
- **La critica rafforza.** Ogni debolezza individuata ora è una in meno per i lettori più severi.
- **Il genere adatta tutto.** Vocabolario, domande e struttura dipendono dal preset.
- **La memoria è esplicita.** Ogni termine, promessa e ciclo di analisi critica viene registrato.
- **L'introduzione si scrive per ultima.**
- **Il grafo conosce solo ciò che dicono i capitoli.** Ogni voce di una scheda cita una riga e la riporta.

---

## File del progetto

File letti e aggiornati automaticamente dal plugin. Non è necessario modificarli manualmente.

| File | Funzione | Aggiornato da |
|---|---|---|
| `book.config.json` | Metadati del progetto, profilo della voce, sintesi del preset | setup-book, wizard, retune |
| `style-rules.md` | Convenzioni di punteggiatura e regole di scrittura dell'autore | write, integrate, revise, rules, corrections |
| `corrections.md` | Coda delle correzioni raccolte durante le riletture | corrections |
| `podcast/` | Piano degli episodi, copioni, voci, file MP3, `feed.xml` | podcast |
| `book-memory.md` | Termini definiti, promesse, tesi, registro dei capitoli | write, integrate, consistency-check |
| `outline.md` | Elenco dei capitoli e relativo stato | write, chapter, longform-upgrade |
| `voice-sample.md` | Tre paragrafi estratti dall'ultimo capitolo scritto, come riferimento stilistico | write, integrate (in modo silenzioso) |
| `project-state.md` | Sintesi compatta della sessione: conteggio capitoli, ultimo passaggio, questioni aperte | session-start (in modo silenzioso, a fine sessione) |
| `demolition-history.md` | Registro generale dei problemi del libro, attivi e archiviati | demolish |
| `chapters/NN-slug.md` | Testo del capitolo con frontmatter (titolo, versione, tesi, stato, sintesi) | write, write-opening, write-closing, integrate, retune, revise, corrections |
| `sessions/` | Stato delle sessioni macro per poterle riprendere | chapter, review, finish |
| `memory/part-N.md` | Memoria per ciascuna parte (solo in modalità long-form) | longform-upgrade, write |
| `graph/cards/` | Schede del grafo del libro (gli unici file del grafo modificati) | sincronizzazione del grafo (da integrate, revise, corrections, retune, chapter, review, session-start, resume, status) |
| `graph/view/`, `graph/INDEX.md`, `graph/graph.json`, `graph/snapshots/` | Generati da `graph.py`: non modificarli | graph.py |
| `site.yaml` | Testi del sito del libro | site |
| `docs/` | Sito web per GitHub Pages, generato da `build_site.py`: non modificarlo | site, sincronizzazione del grafo, podcast |

---

## Scritto con Ghost Writer

Hai terminato un libro? Aggiungilo alla [galleria](https://claudeghostwriter.com/books/) con `/ghost-writer:gallery` e inserisci il badge nel sito o nel repository del libro. `/ghost-writer:gallery` ti propone di aggiungerlo al README; `/ghost-writer:site` lo inserisce nel piè di pagina del sito del libro.

[![Written with Ghost Writer](https://claudeghostwriter.com/badge/written-with-ghost-writer.svg)](https://claudeghostwriter.com/)

```markdown
[![Written with Ghost Writer](https://claudeghostwriter.com/badge/written-with-ghost-writer.svg)](https://claudeghostwriter.com/)
```

```html
<a href="https://claudeghostwriter.com/"><img src="https://claudeghostwriter.com/badge/written-with-ghost-writer.svg" alt="Scritto con Ghost Writer" width="200" height="40"></a>
```

Per gli sfondi scuri usa [`written-with-ghost-writer-dark.svg`](https://claudeghostwriter.com/badge/written-with-ghost-writer-dark.svg).

---

## Pubblicazione su claude.com/plugins

1. Esegui il push su un repository GitHub pubblico
2. Aggiorna `.claude-plugin/plugin.json` con il tuo nome e l'URL del repository
3. Esegui un test in locale: `claude --plugin-dir ./ghost-writer`
4. Invia la candidatura da `claude.ai/settings/plugins/submit`

---

## Crediti

Metodo originale: [Simone Di Roma — quantum_fatalism](https://github.com/simonediroma/quantum_fatalism)
Licenza: MIT
