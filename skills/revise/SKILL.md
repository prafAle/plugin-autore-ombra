---
description: Revisione editoriale. Controlla grammatica e ortografia, punteggiatura e regole di scrittura in style-rules.md, cronologia degli eventi, dettagli dei personaggi (età, aspetto, nomi, relazioni) e continuità tra capitoli di oggetti, luoghi, date, numeri e formulazioni. Eseguila su un singolo capitolo dopo integrate oppure sull'intero libro prima di manuscript-final. Propone ogni correzione e non ne applica nessuna senza conferma.
---

# Skill: Revisione

> **Lingua**: `book.config.json → language`. L’autore può scrivere in qualsiasi lingua; rispondi sempre in quella configurata. Predefinita: italiano. Adatta alla lingua scelta tutti gli esempi e i modelli di testo mostrati all’autore, mantenendo invariati comandi e identificatori.
Uso:
- `/ghost-writer:revise [file]` — revisiona un capitolo (e lo confronta con tutto ciò che è stato scritto prima)
- `/ghost-writer:revise --all` — revisiona l'intero libro
- `/ghost-writer:revise [file|--all] --only grammar,rules,timeline,characters,continuity` — esegue solo alcuni controlli

Non è demolish (analisi dell'argomentazione) né character-check (psicologia). È un passaggio da **correttore di bozze e revisore della continuità**: individua gli errori che fanno fermare il lettore e pensare «Aspetta, qui c'è qualcosa che non va».

---

## Prima di iniziare

Leggi `book.config.json` (`language`, `longform_mode`) e `style-rules.md`. Poi di' subito:

> Inizio la revisione — [capitolo / intero libro], controlli: [elenco]. Leggo...

Poi leggi:

1. `book-memory.md` — le sezioni `## Timeline`, `## Continuity Ledger`, `## Characters`, `## Defined Terms`
2. Se `longform_mode: true` → anche `memory/part-*.md` (le stesse sezioni)
3. `characters/*.md` — solo la sezione **Facts** (se presente) e i dati introduttivi (nome, età, ruolo)
4. Il o i capitoli da revisionare — **testo completo** (la correzione di bozze non può basarsi sulle sole sintesi)
5. Per controllare la continuità di un singolo capitolo, leggi le sintesi dei capitoli precedenti; consulta il testo completo di un capitolo precedente solo se devi verificare un dettaglio rispetto alla sua prima occorrenza
6. **Se esiste `graph/`**: per i controlli di cronologia, personaggi e continuità, usa il grafo invece di rileggere i capitoli precedenti. Esegui `python3 graph.py find --chapter [N]` per le schede citate nel capitolo e `python3 graph.py find <name>` per un personaggio o un oggetto; poi leggi solo quelle schede (`state` per capitolo, `traits`, eventi `when`/`after`). Ogni voce contiene `cN:line` e una citazione: per verificare la prima occorrenza, apri quel capitolo alla riga indicata, senza rileggerlo per intero. Il capitolo in revisione va comunque letto tutto.

Se manca `style-rules.md` o la sezione **Punctuation Conventions** contiene ancora segnaposto espliciti tra parentesi quadre (per esempio `[per esempio: …]`), poni **una sola** domanda:
> Non sono ancora state definite convenzioni di punteggiatura. Vuoi che (A) le ricavi dai capitoli già scritti oppure che (B) usi le convenzioni standard per [lingua]?

Se sceglie A: applica la logica `infer` di `/ghost-writer:rules`. Se sceglie B: compila la tabella con le convenzioni standard della lingua (vedi sotto). Salva dopo aver ricevuto conferma.

---

## I cinque controlli

### 1. Grammatica e ortografia
Segnala:
- Errori ortografici e refusi (doppie o lettere mancanti, parole scambiate o ripetute come «il il»)
- Errori di concordanza (soggetto-verbo, genere e numero, nome-aggettivo)
- Errori nei tempi verbali e cambi di tempo ingiustificati all'interno di una scena
- Uso errato del modo verbale (per esempio congiuntivo o condizionale in italiano, subjonctif in francese)
- Preposizioni e articoli errati, pronomi con antecedente ambiguo
- Accenti e apostrofi (per esempio: `perché`, non `perchè`; `po'`, non `pò`; `qual è`, non `qual'è`)

**Non** segnalare scelte intenzionali: dialetto, voce di un personaggio, frasi frammentarie usate come scelta stilistica o voci in `author_voice.signature_phrases`. Se hai dubbi, indica `[forse intenzionale]`.

### 2. Punteggiatura e regole di scrittura
Confronta il testo con `style-rules.md`:
- **Writing Rules** (`R1`, `R2`…): segnala ogni violazione e cita l'ID della regola. Interpreta la regola usando gli esempi ✅/❌ e rispettane l'ambito (una regola sui pensieri non si applica ai dialoghi).
- **Punctuation Conventions**: segnala ogni deviazione e ogni **incoerenza all'interno del libro** (anche se entrambe le forme sono corrette, alternarle è un errore):
- Segni di dialogo (`«»` rispetto a `""` o `—`) e posizione della punteggiatura rispetto ai segni
- Trattini (lineetta em `—`, lineetta en `–` o trattino `-`; con o senza spazi)
- Puntini di sospensione (`…` come singolo carattere o `...`; spazi prima e dopo)
- Virgolette annidate
- Virgola seriale (Oxford comma)
- Numeri (in cifre o in lettere), date e formati orari
- Maiuscole dopo i due punti, nei titoli e nei titoli onorifici
- Spaziatura (doppi spazi, spazio prima di `?`/`!` secondo la lingua)

### 3. Cronologia
Costruisci o aggiorna la cronologia degli eventi a partire dal testo: ogni evento datato o databile, ogni indicazione temporale relativa ("tre giorni dopo", "l'inverno successivo", "quando aveva dodici anni"), stagioni, giorni della settimana, età e durate.

Segnala:
- Sequenze impossibili (un evento viene descritto come passato prima che accada)
- Durate in conflitto ("due settimane dopo" rispetto a una data che implica due mesi)
- Incongruenze tra stagione, meteo e luce del giorno (neve ad "agosto", tramonto alle 17 a giugno)
- Giorni della settimana errati (una data indicata come lunedì che, se l'anno è noto, cade in un altro giorno)
- Errori di calcolo dell'età (un personaggio ha 30 anni nel 2010 e 38 nel 2015)
- Eventi simultanei incompatibili (un personaggio si trova in due luoghi nello stesso momento)
- Anacronismi storici (oggetti, tecnologie o espressioni non ancora esistenti all'epoca della storia), solo per biografie e narrativa

### 4. Dettagli dei personaggi
Per ogni personaggio presente, raccogli i dettagli **fattuali** indicati nel testo: nome completo e grafia, soprannomi, età o data di nascita, caratteristiche fisiche (occhi, capelli, altezza, cicatrici, occhiali), famiglia e relazioni, lavoro, abitazione, abitudini, oggetti posseduti e modo in cui si rivolge agli altri (tu/Lei, nome o cognome).

Confrontali con `characters/[name].md → Facts` e con ogni menzione precedente. Segnala qualsiasi discrepanza: occhi blu nel capitolo 2 e verdi nel capitolo 7; una sorella che diventa cugina; il nome scritto `Katia` e `Katya`; passaggio dal Lei al tu senza una ragione narrativa.

(Psicologia e comportamento non rientrano in questo controllo: per quelli usa `/ghost-writer:character-check`.)

### 5. Continuità tra capitoli
Per ogni **dettaglio specifico introdotto in un capitolo e ripreso più avanti**, verifica che sia coerente. Esempi tipici:
- Oggetti (un'auto rossa che in seguito diventa blu; un appartamento di tre stanze che poi ne ha quattro)
- Luoghi (nomi di strade e città, disposizione di una stanza, distanze)
- Numeri (importi, quantità, conteggi, prezzi, percentuali, statistiche)
- Testi citati e ripresi più avanti (una lettera, un motto, una battuta ricordata)
- Nomi di entità secondarie (negozi, animali domestici, aziende, navi, libri)
- Dati e cifre nella saggistica (un valore del 40% nel capitolo 1 e del 45% nel capitolo 6; una fonte attribuita a due autori diversi)
- Regole stabilite nell'universo narrativo (sistema magico, politica aziendale, procedura di un manuale)

Segnala ogni discrepanza e indica quale versione compare **per prima** (è quella canonica per impostazione predefinita, salvo diversa decisione dell'autore).

---

## Formato dell'output

Presenta i risultati **man mano che completi ciascun controllo**, senza aspettare di averli terminati tutti. Se un singolo capitolo contiene molti errori di grammatica o punteggiatura, raggruppali in un'unica tabella invece di creare un blocco per ciascuno.

```
REVISIONE — [Titolo del capitolo | Intero libro]
Controlli eseguiti: [elenco]
Problemi trovati: [N]   (grammatica [n] · punteggiatura [n] · cronologia [n] · personaggi [n] · continuità [n])

─────────────────────────────
1. GRAMMATICA E ORTOGRAFIA
| # | Cap. | Paragrafo | Testo | Correzione | Nota |
|---|---|---|---|---|---|
| G1 | 3 | §4 | "...ha scrivuto il..." | "...ha scritto il..." | ortografia |

2. PUNTEGGIATURA E REGOLE
| # | Cap. | Paragrafo | Testo | Correzione | Regola |
|---|---|---|---|---|---|
| P1 | 3 | §7 | "Vieni qui..." | "Vieni qui…" | puntini di sospensione: carattere singolo |
| P2 | 3 | §9 | "Lo sapeva: perché…" | "Lo sapeva, perché…" | R1 |

─────────────────────────────
3. CRONOLOGIA
T1 — [CRITICO]
   Cap. 2: "[citazione]" → [evento] nella primavera del 1998
   Cap. 5: "[citazione]" → suggerisce l'autunno del 1998
   Conflitto: [spiegazione]
   Possibili correzioni: (A) [...] (B) [...]

4. DETTAGLI DEI PERSONAGGI
C1 — [Personaggio] — colore degli occhi
   Cap. 2 §3: "[citazione]" → blu   (prima menzione)
   Cap. 7 §12: "[citazione]" → verdi
   Correzione: rendere blu gli occhi nel capitolo 7?

5. CONTINUITÀ
K1 — [dettaglio]
   Introdotto nel cap. 1 §5: "[citazione]"
   Ripreso nel cap. 4 §9: "[citazione]"
   Discrepanza: [differenza]
   Correzione: uniformare alla prima menzione?
```

Livelli di severità per cronologia, personaggi e continuità:
- **CRITICO** — un lettore attento se ne accorgerebbe e perderebbe fiducia (per esempio un elemento importante per la trama o una sequenza impossibile)
- **SIGNIFICATIVO** — si nota a una rilettura
- **MINORE** — lo noterebbe solo un correttore di bozze

Se un controllo non rileva problemi, scrivi `Nessun problema rilevato per [controllo].` e prosegui.

---

## Applicare le correzioni

Chiedi:
> Come vuoi procedere? (A) Applico tutte le correzioni grammaticali e di punteggiatura in un'unica volta e ti mostro il numero di modifiche per capitolo. (B) Le esaminiamo una alla volta. I problemi di cronologia, personaggi e continuità vengono sempre valutati singolarmente.

- Applica in blocco le correzioni grammaticali e di punteggiatura solo dopo un'esplicita scelta (A). Salta gli elementi contrassegnati `[forse intenzionale]`, a meno che l'autore non li confermi.
- Cronologia, personaggi e continuità: **un problema alla volta**. Chiedi quale versione considerare canonica, poi mostra la sostituzione esatta in ogni capitolo interessato prima di applicarla.
- Non modificare mai significato, voce o ritmo mentre correggi un errore meccanico.

---

## Dopo la revisione

1. Aggiorna `book-memory.md` (oppure `memory/part-[n].md` in modalità long-form):
   - `## Timeline` — aggiungi o correggi ogni evento individuato (solo la versione canonica)
   - `## Continuity Ledger` — aggiungi ogni dettaglio verificato, con il valore canonico e il capitolo della prima menzione
2. Aggiorna `characters/[name].md → Facts` con i dati fisici e biografici canonici (crea la sezione se manca)
3. Se le convenzioni sono state dedotte, salvale in `style-rules.md`. Se l'autore corregge lo stesso tipo di errore almeno 3 volte e non esiste una regola che lo copra, proponi di aggiungerne una (`/ghost-writer:rules add`)
4. Nel frontmatter di ogni capitolo revisionato, imposta `revised: [data]`; se è stata applicata almeno una correzione, incrementa anche `version`. Se una modifica riguarda un nome, una data o un dettaglio presente anche in `summary:`, aggiornalo allo stesso modo nella sintesi (senza segnalarlo separatamente)
5. Di' all'autore:

> Revisione completata: applicate [N] correzioni, [M] lasciate perché intenzionali. Cronologia e registro della continuità aggiornati: le prossime revisioni confronteranno automaticamente con questi dati i nuovi capitoli.

---

## Convenzioni predefinite per lingua

Usale solo se l'autore sceglie (B) e `style-rules.md` non contiene ancora convenzioni.

| Rule | it | en | es | fr | de | pt |
|---|---|---|---|---|---|---|
| dialogue | `«»` | `""` | `—` | `«»` con spazi | `„"` | `—` |
| nested quotes | `""` | `''` | `""` | `""` | `‚'` | `""` |
| dash | `—` con spazi | `—` senza spazi | `—` | `—` con spazi | `–` con spazi | `—` |
| ellipsis | `…` | `…` | `…` | `…` | `…` | `…` |
| serial comma | no | yes | no | no | no | no |
| space before `?!:;` | no | no | no | yes (thin) | no | no |
| numbers | in lettere fino a dieci | in lettere fino a dieci | in lettere fino a dieci | in lettere fino a dieci | in lettere fino a dodici | in lettere fino a dieci |

---

## Sincronizzazione del grafo

Ultimo passaggio, dopo tutto quanto sopra. Se questa skill ha impostato un capitolo su `status: complete` o ha modificato la `version` di un capitolo già completo, esegui la procedura **Sync** di `/ghost-writer:graph` (`skills/graph/SKILL.md → Sync`). Non chiedere conferma all'autore: termina con il report di una riga. Le bozze non vengono mai sincronizzate. Se `graph.py` non può essere eseguito perché manca PyYAML, segnalalo in una riga e prosegui.
