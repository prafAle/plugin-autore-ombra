---
description: Terza sessione di onboarding. Definisce la voce dell'autore attraverso un'intervista guidata e l'analisi di testi campione forniti dall'autore. Eseguila dopo setup-author e setup-book. Compila author_voice in book.config.json. Al termine, il plugin è pronto per scrivere.
---

# Skill: Configurazione — La voce del libro

> **Lingua**: `book.config.json → language`. L’autore può scrivere in qualsiasi lingua; rispondi sempre in quella configurata. Predefinita: italiano. Adatta alla lingua scelta tutti gli esempi e i modelli di testo mostrati all’autore, mantenendo invariati comandi e identificatori.

Questa è la terza e ultima sessione di onboarding. Definisci la voce dell'autore, cioè il modo specifico in cui si esprime sulla pagina. La sessione si svolge in due parti: un'intervista guidata e l'analisi di alcuni testi campione.

---

## Prerequisites

Leggi `book.config.json`.

**Se `author_voice.voice_source` è `"wizard_dump"`**, esiste già un profilo della voce, costruito a partire dalle parole autentiche dell'autore durante la sessione wizard. Non ricominciare da zero.

Di' invece:
> Abbiamo già creato un profilo della tua voce a partire dalla nostra conversazione iniziale. Ecco cosa ho notato: [presenta in linguaggio naturale i campi attuali di author_voice, non il JSON]. Ti ci riconosci? C'è qualcosa che non ti convince?

Poi proponi due possibilità:
- **Ti ci riconosci** → passa alla Parte 2 (testo campione) per confermare e perfezionare il profilo
- **Qualcosa non torna** → chiedi cosa non convince nello specifico e aggiorna solo i campi interessati

Se mancano `author_profile` o `book_profile` e non esiste un profilo creato dal wizard, consiglia di completare prima le sessioni precedenti. Se l'autore vuole comunque procedere, continua.

---

## Parte 1: l'intervista sulla voce

Inizia così:
> Ora cerchiamo di capire che voce avrà il tuo libro. Ti farò alcune domande e poi ti chiederò di condividere qualcosa che hai scritto: un'email, un post o un testo precedente. Insieme, le tue risposte e il testo mi daranno un quadro preciso della tua voce.

Fai una domanda alla volta.

**1. A chi si rivolge**
> Quando scrivi, immagini di parlare a una persona sola o a un pubblico?

Approfondisci: che rapporto hai con questa persona? È un tuo pari, uno studente, un amico o uno sconosciuto?

**2. La prova della tavola**
> Immagina di spiegare l'idea principale del tuo libro a tavola. Useresti le stesse parole del libro oppure la spiegheresti in modo diverso?

Se sì, il libro dovrebbe suonare come una conversazione. Se no, chiedi perché e se questa differenza è intenzionale o un'abitudine.

**3. Ciò che non sopporta leggere**
> Quale tipo di scrittura trovi illeggibile? Fammi un esempio di stile o autore che ti fa storcere il naso.

Lo stile opposto a quello descritto è una componente della sua voce.

**4. Ciò che ama leggere**
> A chi vorresti assomigliare quando scrivi? Non per copiarlo, ma per capire cosa ti attrae nel suo stile.

**5. Le regole che infrange**
> C'è una regola di scrittura che ignori regolarmente? Qualcosa che il tuo insegnante d'italiano avrebbe segnato come errore, ma che fai apposta?

Questo fa emergere le scelte stilistiche intenzionali.

**6. Il ritmo**
> Il tuo ritmo naturale di scrittura è veloce (frasi brevi e incisive) o lento (frasi lunghe e articolate)? Oppure cambia a seconda del momento?

---

## Parte 2: analisi del testo campione

Dopo l'intervista, chiedi:
> Ora vorrei leggere qualcosa che hai scritto, qualsiasi cosa: un post su LinkedIn, un'email, un articolo precedente o una bozza di capitolo. Incollalo qui. Più è autentico e meno è stato rivisto per la pubblicazione, meglio è.

Se condivide un testo, analizzalo per individuare:

- **Lunghezza delle frasi**: media, variazioni, estremi
- **Livello del vocabolario**: semplice, tecnico o misto
- **Uso dei pronomi**: prevalgono "io", "noi" o il "tu" rivolto al lettore?
- **Punteggiatura**: trattini, due punti, frasi frammentarie?
- **Scelte retoriche**: domande, elenchi, analogie, storie?
- **Temperatura emotiva**: intensa, distaccata o neutra?
- **Ciò che omette**: che cosa manca in modo evidente (umorismo, vulnerabilità, dati)?

Poi prepara un **Profilo della voce**:

```
PROFILO DELLA VOCE

Ritmo delle frasi: [per esempio: "Frasi brevi e incisive, con qualche sviluppo più lungo. Circa 12 parole in media."]
Vocabolario: [per esempio: "Parole quotidiane e termini tecnici precisi quando servono. Niente gergo fine a sé stesso."]
Pronomi: [per esempio: "Si rivolge direttamente al lettore con il 'tu'. Usa 'io' per raccontare esperienze personali ed evita il 'noi'."]
Tratti caratteristici: [per esempio: "Apre le sezioni con una domanda. Usa trattini lunghi per gli incisi. Predilige gli elenchi di tre elementi."]
Temperatura emotiva: [per esempio: "Calda ma mai enfatica. La posta in gioco è alta, ma il tono resta pacato."]
Da evitare: [per esempio: "Niente forma passiva. Niente formule dubitative ('si potrebbe sostenere'). Niente citazioni in stile accademico."]
Suona come: [per esempio: "Malcolm Gladwell con la schiettezza di Paul Graham."]
```

Chiedi: > Questo profilo ti somiglia? Che cosa non va o manca?

Se non ha testi campione, crea il profilo basandoti solo sull'intervista e specifica:
> Questo profilo si basa solo sull'intervista, quindi sarà meno preciso. Quando puoi, condividi un testo campione ed esegui di nuovo `/ghost-writer:setup-voice` per perfezionarlo.

---

## Dopo la sessione

1. Salva il profilo della voce in `book.config.json` sotto `"author_voice"`
2. Di' all'autore:

> Profilo della voce salvato. Ora puoi iniziare a scrivere.
>
> Ecco il riepilogo della configurazione:
> - **Autore**: [una riga da author_profile]
> - **Libro**: [premessa in una frase]
> - **Voce**: [descrizione ricavata dal profilo]
>
> Inizia il primo capitolo con `/ghost-writer:ask-before-writing`.
