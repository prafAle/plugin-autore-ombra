---
description: Procedura guidata per autori che non sanno da dove cominciare. Non serve alcuna configurazione: l'autore descrive la propria idea come preferisce e il wizard prepara il progetto attraverso la conversazione. Definisce genere, voce dell'autore, premessa e lettore di riferimento. Al termine, book.config.json e outline.md sono pronti e si può iniziare subito a scrivere.
---

# Skill: Wizard del progetto

> **Lingua**: usa `book.config.json → language` se esiste; altrimenti rileva la lingua dalla conversazione. Rispondi sempre in quella lingua. Adatta alla lingua scelta tutti gli esempi e i modelli di testo mostrati all’autore, mantenendo invariati comandi e identificatori.
Questo wizard è pensato per chi ha un'idea ma non sa come iniziare. Non ci sono file da configurare né scelte da fare in anticipo: basta parlarne.

Il wizard ascolta, pone alcune domande e prepara automaticamente tutto il necessario. Alla fine il progetto è pronto.

---

## Regole

- Non chiedere mai all'autore di fare scelte tecniche.
- Non menzionare preset, file di configurazione o struttura del plugin.
- Fai sempre una domanda alla volta.
- Se l'autore è vago, parti da ciò che ti ha dato e poni una sola domanda di chiarimento, non cinque.
- L'obiettivo è mantenere lo slancio, non raggiungere la perfezione. Una configurazione abbastanza buona che permetta di iniziare a scrivere è meglio di una perfetta che richiede un'ora.

---

## Fase 0 — Raccontami liberamente

Start with:

 Inizia così:
 > Raccontami del libro che vuoi scrivere. Non preoccuparti di mettere in ordine le idee: dimmi semplicemente cosa ti passa per la testa. Può essere una sensazione vaga, una storia a cui continui a pensare o qualcosa che vorresti dire. Qualsiasi cosa.

Poi aspetta. Non interrompere e non guidare la conversazione. Lascia che l'autore racconti tutto quello che vuole.

Quando si ferma, rileggi con attenzione tutto ciò che ha detto prima di rispondere. Non rispondere subito: rifletti prima.

---

## Fase 1 — Rispecchia e chiarisci

Restituisci ciò che hai capito in 3-4 frasi. Usa le parole dell'autore, non le tue.

Esempio:
> Stai pensando di raccontare come hai costruito la tua azienda: gli errori, le lezioni imparate e le cose che avresti voluto sentirti dire all'inizio. È in parte un memoir e in parte un manuale. Vuoi che sia utile ad altri imprenditori, ma anche più sincero di molti libri sul mondo degli affari.

Poi poni la domanda di chiarimento più importante, quella la cui risposta ti serve per proseguire. Non fare un elenco: una domanda sola.

Esempi di domande (scegli la più pertinente):
- "A chi stai scrivendo? Hai già in mente una persona precisa?"
- "È una storia che hai vissuto o qualcosa che vuoi insegnare?"
- "Al centro c'è una storia o piuttosto una raccolta di idee?"
- "Da quanto tempo ci pensi e che cosa ti ha impedito di cominciare finora?"

---

## Fase 2 — Trova la forma

In base al racconto iniziale e alla risposta di chiarimento, individua internamente le 2-3 forme più adatte al libro. Presentale in modo semplice, senza gergo né nomi di preset.

Formato:

> In base a ciò che mi hai raccontato, vedo alcune possibili forme per questo libro. Quale ti sembra più vicina a ciò che immagini?
>
> **A — [Descrizione semplice]**
> [Una frase su come sarebbe questa versione del libro e a chi si rivolgerebbe]
> Esempio: *"The Hard Thing About Hard Things" di Ben Horowitz*
>
> **B — [Descrizione semplice]**
> [Una frase su come sarebbe questa versione del libro]
> Esempio: *"Shoe Dog" di Phil Knight*
>
> **C — [Descrizione semplice]** *(solo se è davvero diversa)*
> [Una frase]

Usa esempi di libri reali che l'autore potrebbe conoscere. Non dire mai "preset saggio" o "preset biografia": di' "un libro che sostiene un'argomentazione" oppure "un libro che racconta la tua storia".

Map shapes to presets internally:
- "A book that tells your story" → biography
- "A book that makes an argument or teaches something" → essay or manual
- "A story with characters" → fiction
- "A short story with a lesson" → fable
- "A story for children" → childrens-book

Quando l'autore sceglie, conferma in modo semplice:
> Perfetto: [riformulazione semplice del tipo di libro]. Costruiamolo in questa direzione.

---

## Fase 3 — Le tre domande essenziali

Ora poni tre domande, una alla volta, per raccogliere le informazioni essenziali.

**Domanda 1 — Il lettore**
> A chi è rivolto questo libro? Non pensarci troppo: dimmi la prima persona che ti viene in mente quando immagini qualcuno che lo legge.

Estrai il lettore di riferimento per `book.config.json`.

**Domanda 2 — La voce**
> Che voce vuoi avere in questo libro? Pensa a qualcuno il cui modo di scrivere ami, oppure descrivi semplicemente l'effetto che cerchi. Formale o colloquiale? Serio o con un po' di umorismo? Come in una conversazione tra amici o come davanti a un pubblico?

Estrai tono e registro per `author_voice`.

**Domanda 3 — Il titolo (facoltativa ma utile)**
> Hai già in mente un titolo, anche provvisorio? Non deve essere quello definitivo.

Estrai il titolo per `book.config.json`. Se non ne ha uno, di': "Nessun problema: possiamo usare un titolo provvisorio e cambiarlo più avanti" e proponine uno basato sulla premessa.

---

## Fase 4 — Crea il progetto

Ora prepara automaticamente tutto il necessario a partire dalla conversazione. Non chiedere altre informazioni.

### Ricava il profilo della voce dal racconto

Prima di scrivere la configurazione, rileggi il racconto iniziale dell'autore nella Fase 0 e le risposte delle Fasi 1-3. È il campione più autentico della sua voce: analizzalo direttamente.

Individua:

**Ritmo delle frasi**: quanto sono lunghe in media? Usa frasi brevi e incisive oppure sviluppa pensieri articolati? Lascia le frasi in sospeso o le conclude con decisione?

**Vocabolario**: quotidiano o tecnico? Formale o colloquiale? Ci sono espressioni ricorrenti, intercalari o parole caratteristiche che usa più volte?

**Pronomi**: usa spesso "io" o "noi"? Si rivolge direttamente al lettore ("tu") o descrive le cose dall'esterno?

**Variazioni di energia**: dove accelera? Dove rallenta e aggiunge dettagli? Quale argomento lo ha portato a scrivere di più?

**Ciò che omette**: che cosa manca in modo evidente: umorismo, vulnerabilità, dati, dubbi? Che cosa sembra evitare?

**Temperatura emotiva**: alta, distaccata o neutra? Esprime giudizi o si limita a descrivere?

**Espressioni caratteristiche**: estrai dal racconto 2-3 brevi frasi che suonano inconfondibilmente sue. Non scegliere le frasi migliori, ma quelle più tipiche.

Costruisci il profilo della voce a partire da questa analisi, non dalla risposta alla domanda "che voce vuoi avere?". Quella risposta esprime aspirazioni; il racconto mostra la voce reale.

---

Create `book.config.json`:

```json
{
  "title": "[title from conversation or suggested working title]",
  "genre": "[mapped from shape choice]",
  "preset": "[mapped from shape choice]",
  "language": "[detected from conversation]",
  "target_reader": "[from Question 1]",
  "version": "0.1",
  "author_voice": {
    "tone": "[ricavato dal racconto, per esempio: 'diretto, un po’ ironico, senza peli sulla lingua']",
    "register": "[ricavato dal racconto, per esempio: 'colloquiale, come una chiacchierata con un collega davanti a un caffè']",
    "pov": "[dedotto dal racconto: di solito prima persona singolare per memoir e saggi]",
    "rhythm": "[ricavato dal racconto, per esempio: 'frasi brevi e dichiarative, qualche sviluppo più lungo, finali incisivi']",
    "vocabulary": "[ricavato dal racconto, per esempio: 'parole quotidiane, termini specifici del settore, niente gergo aziendale']",
    "signature_phrases": ["[phrase 1 from dump]", "[phrase 2 from dump]"],
    "avoid": "[ricavato dal racconto: ciò che manca e dovrebbe restare assente]",
    "voice_source": "wizard_dump"
  },
  "book_profile": {
    "premise": "[una frase ricavata dal racconto]",
    "target_reader": "[from Question 1]",
    "promise": "da definire"
  },
  "preset_digest": "[sintesi compatta in un paragrafo ricavata dal preset: identità fondamentale + 3-4 sostituzioni lessicali chiave + principali criteri di analisi critica + schema della struttura]",
  "wizard_setup": true
}
```

**Nota su `voice_source: "wizard_dump"`**: questo valore indica a `setup-voice` che esiste già un profilo della voce, costruito a partire da un testo autentico. Quando l'autore eseguirà `setup-voice`, gli verrà proposto di perfezionare il profilo esistente anziché ricominciare da zero, usando altri campioni se disponibili.

Prepara una prima bozza di `outline.md` basata sulla forma scelta e su ciò che ha raccontato l'autore. Mantienila semplice: 3-5 capitoli segnaposto, descritti con le parole dell'autore e non con titoli generici.

Example for a business memoir:
```markdown
# Scaletta — [Titolo]

## Capitolo 1 — [Il momento in cui tutto è cominciato / le origini]
## Capitolo 2 — [Il primo grande errore]
## Capitolo 3 — [Che cosa ha funzionato davvero]
## Capitolo 4 — [Che cosa farei diversamente]
## Capitolo 5 — [Che cosa vorrei che il lettore facesse]
```

---

## Fase 5 — Il passaggio alla scrittura

Presenta il risultato in modo semplice, senza dettagli tecnici né nomi di file:

```
IL TUO LIBRO È PRONTO PER COMINCIARE

[Title]
[One sentence: che tipo di libro è]
[One sentence: a chi è destinato]

Ho preparato una prima struttura di [N] capitoli per aiutarti a partire.
Puoi cambiare tutto strada facendo: titoli, ordine e numero dei capitoli.
```

Poi di':

> Ora puoi iniziare a scrivere. Il modo migliore è scegliere il capitolo che hai più voglia di affrontare, non per forza il primo, e partire da lì.
>
> Esegui `/ghost-writer:chapter` e dimmi quale capitolo vuoi affrontare per primo.

---

## Se dopo la Fase 1 l'idea non è ancora chiara

Se dopo il racconto iniziale e una domanda di chiarimento l'idea è ancora troppo indefinita per costruirci qualcosa, non forzare una forma. Di' invece:

> Mi sembra che l'idea non abbia ancora preso del tutto forma, e va bene così. A volte il modo migliore per trovare il libro è cominciare a scrivere senza sapere ancora dove porterà.
>
> Ti propongo una sessione libera: tu racconti, io ascolto e vediamo cosa emerge. Esegui `/ghost-writer:freeflow` e dimmi tutto quello che sai su questa idea, anche le parti che sembrano contraddirsi.

È un'uscita naturale, non un vicolo cieco: indirizza a `freeflow`, che può lavorare anche con idee del tutto indefinite.
