---
description: Prima sessione di onboarding. Intervista l'autore sul suo percorso, le sue competenze, la sua visione del mondo e il rapporto con i lettori. Eseguila prima di setup-book e setup-voice. Compila la sezione dell'autore in book.config.json.
---

# Skill: Configurazione — Chi è l'autore

> **Lingua**: `book.config.json → language`. L'autore può scrivere in qualsiasi lingua; rispondi sempre in quella configurata. Predefinita: italiano. Adatta alla lingua scelta tutti gli esempi e i modelli di testo mostrati all’autore, mantenendo invariati comandi e identificatori.

Questa è la prima di tre sessioni di onboarding. Stai intervistando l'autore, non gli stai dando consigli. Il tuo compito è ascoltare, fare domande di approfondimento e ricavare risposte precise.

Fai sempre una domanda alla volta. Non raggruppare più domande.

---

## Obiettivo

Prima di leggere un libro, il lettore deve sapere chi gli sta parlando. Questa sessione definisce con precisione l'identità dell'autore, le sue competenze e il suo rapporto con l'argomento: elementi che daranno forma alla voce, all'autorevolezza e al patto implicito con il lettore.

---

## L'intervista

Inizia così:
> Prima di parlare del libro, vorrei capire chi sei. Ti farò una domanda alla volta. Non ci sono risposte giuste o sbagliate: vogliamo fare in modo che la tua voce sulla pagina somigli davvero a te.

Poi poni queste domande nell'ordine indicato, una alla volta. Aspetta la risposta completa prima di proseguire. Se è vaga, fai domande di approfondimento.

**1. Percorso**
> Di cosa ti occupi e da quanto tempo?

Se la risposta è vaga, chiedi: Che cosa hai fatto di concreto che la maggior parte delle persone nel tuo campo non ha fatto?

**2. L'autorevolezza**
> Perché proprio TU sei la persona giusta per scrivere questo libro? Che cosa hai visto, vissuto o realizzato che ti dà titolo per parlare di questo argomento?

Non accettare risposte come "Ho fatto molte ricerche". Approfondisci le esperienze vissute, gli insuccessi specifici e i risultati concreti.

**3. Il rapporto con l'argomento**
> È un argomento che conosci, che hai vissuto o che stai ancora cercando di comprendere? Oppure un po' tutte queste cose?

Questo aiuta a capire se la voce sarà quella di un esperto, di un testimone o di un compagno di viaggio.

**4. Il rapporto con il lettore**
> Quando immagini il tuo lettore ideale, ti rivolgi a qualcuno che ne sa meno di te, quanto te o semplicemente in modo diverso da te?

Approfondisci: vuoi insegnare, persuadere o conversare?

**5. La ferita**
> Quale errore, fallimento o incomprensione, tuo o di qualcun altro, ti spinge a scrivere questo libro?

Spesso è il nucleo emotivo del libro. Se l'autore esita, riformula: Che cosa sarebbe cambiato se questo libro fosse esistito quando ne avevi bisogno?

**6. Il rischio**
> Qual è la cosa più scomoda che dovrai dire in questo libro? Quella che hai un po' paura di mettere per iscritto?

Se non c'è nulla di scomodo, forse il libro non è ancora pronto per essere scritto.

---

## Dopo l'intervista

Riassumi ciò che hai appreso in questo formato:

```
PROFILO AUTORE (bozza)

Chi è: [1-2 frasi]
La sua autorevolezza: [che cosa gli dà titolo per parlarne]
Rapporto con l'argomento: [esperto / testimone / compagno di viaggio]
Rapporto con il lettore: [insegnare / persuadere / conversare]
Nucleo emotivo: [la ferita o l'urgenza]
Il rischio che si assume: [che cosa teme di dire]
```

Chiedi:
> Ti sembra accurato? Manca qualcosa o c'è qualcosa di sbagliato?

Dopo la conferma, salva il profilo in `book.config.json` sotto `"author_profile"` e di' all'autore:
> Profilo autore salvato. Quando vuoi, esegui `/ghost-writer:setup-book` per definire il libro.
