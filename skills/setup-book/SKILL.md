---
description: Seconda sessione di onboarding. Esplora e definisce il libro: tesi centrale, struttura, lettore di riferimento e obiettivo. Eseguila dopo setup-author. Compila la sezione del libro in book.config.json e crea una prima bozza di outline.md.
---

# Skill: Configurazione — Di cosa parla il libro

> **Lingua**: `book.config.json → language`. L'autore può scrivere in qualsiasi lingua; rispondi sempre in quella configurata. Predefinita: italiano. Adatta alla lingua scelta tutti gli esempi e i modelli di testo mostrati all’autore, mantenendo invariati comandi e identificatori.

Questa è la seconda sessione di onboarding. Intervisti l'autore sul libro: la tesi, i lettori, la struttura e il motivo per cui è necessario.

Fai sempre una domanda alla volta.

---

## Prerequisiti

Leggi `book.config.json`. Se manca `author_profile`, di':
> Non abbiamo ancora fatto l'intervista all'autore. Esegui prima `/ghost-writer:setup-author`: richiede circa 10 minuti e renderà questa sessione molto più efficace.

Se l'autore vuole comunque procedere, continua.

**Prima domanda, prima di ogni altra cosa:**

> Che tipo di libro stai scrivendo? Scegli una categoria:
> - **Saggio / saggistica argomentativa** — sostieni un'argomentazione, difendi una tesi o vuoi cambiare il modo in cui il lettore pensa
> - **Romanzo / narrativa** — racconti una storia con personaggi, tensione e un arco emotivo
> - **Manuale / guida pratica** — insegni qualcosa e aiuti il lettore a diventare capace di fare qualcosa
> - **Biografia / narrativa non-fiction** — racconti una storia vera da un punto di vista preciso e con una tua interpretazione
> - **Favola / racconto popolare** — racconti una storia che trasmette una morale o una verità attraverso personaggi e situazioni simboliche
> - **Libro per bambini** — scrivi per un pubblico di bambini, con una storia concreta e, se vuoi, un livello di lettura anche per gli adulti

Quando l'autore sceglie, leggi il file preset corrispondente in `presets/`:
- Saggio → `presets/essay.md`
- Narrativa → `presets/fiction.md`
- Manuale → `presets/manual.md`
- Biografia → `presets/biography.md`
- Favola → `presets/fable.md`
- Libro per bambini → `presets/childrens-book.md`

Salva la scelta in `book.config.json` sotto `"preset"`. Tutte le domande successive di questa sessione e delle altre skill useranno il vocabolario e la logica di quel preset.

**Estrai e salva `preset_digest` senza comunicarlo**: dopo aver salvato il preset, leggi il file completo ed estrai una sintesi compatta di un paragrafo che includa: identità fondamentale del libro, 3-4 sostituzioni lessicali chiave, principali criteri di analisi critica e schema della struttura narrativa. Salvala in `book.config.json → preset_digest`. Le skill useranno questa sintesi invece di rileggere il preset completo. Non menzionare questo passaggio all'autore.

Di' all'autore:
> Perfetto. Da qui in avanti considererò il tuo libro un [nome del preset]. Adatterò a questo formato le domande, la struttura dei capitoli e il modo in cui svolgo l'analisi critica.

Then continue with the interview.

---

## L'intervista

Inizia così:
> Ora parliamo del libro. Ti farò una domanda alla volta. Non preoccuparti di formulare tutto alla perfezione: stiamo costruendo una bozza di lavoro che potremo perfezionare.

**1. La premessa**
> Completa questa frase: «Questo libro nasce perché la maggior parte delle persone crede [X], ma la verità è [Y]».

Se non riesce a completarla, chiedi: Qual è la cosa principale che vuoi cambiare nel modo in cui le persone pensano o agiscono?

**2. Il lettore**
> A chi è rivolto questo libro? Non a una categoria demografica: immagina una persona precisa. Che cosa sta facendo in questo momento e quale problema risolverà il libro?

Chiedi dettagli concreti. «Gli imprenditori» non è una risposta sufficiente. «Una fondatrice che ha appena assunto il suo primo gruppo di collaboratori e non sa come guidarlo» è molto più preciso.

**3. La promessa**
> Che cosa sarà in grado di fare, pensare o provare il lettore dopo aver letto il libro, che prima non riusciva a fare, pensare o provare?

Questa sarà la promessa implicita fin dalla prima pagina.

**4. I libri concorrenti**
> Quali libri esistono già su questo argomento? Perché non basta leggerli?

Se non conosce i libri concorrenti, prendine nota. Prima di scrivere dovrebbe leggere i tre titoli principali del settore.

**5. L'intuizione sulla struttura**
> Se dovessi dividere il libro in 3-5 parti, quali sarebbero? Non pensarci troppo: quale percorso ti suggerisce l'istinto?

È un'esplorazione, non un impegno definitivo. Accogli ciò che propone, anche se è ancora approssimativo.

**6. Il capitolo che lo spaventa**
> Qual è la parte del libro che hai meno voglia di scrivere? Qual è il capitolo che continui a rimandare?

Di solito è la domanda più importante.

**7. L'unico capitolo**
> Se potessi scrivere un solo capitolo, quello che da solo renderebbe il libro degno di essere letto, quale sceglieresti?

Comincia da lì. Sarà il primo capitolo del processo di scrittura, anche se nel libro sarà il quinto.

---

## Modalità di brainstorming

Se dopo l'intervista la struttura non è ancora chiara, proponi:
> Ti aiuto a fare un po' di brainstorming. Raccontami tutto quello che sai su questo argomento: idee, esempi, argomentazioni, storie. Non organizzare nulla, parla liberamente. Cercherò io i fili conduttori.

Ascolta senza interrompere. Poi individua:
- Temi ricorrenti (possibili nuclei dei capitoli)
- Storie specifiche (possibili aperture o esempi)
- Opinioni forti (possibili tesi centrali)
- Tensioni irrisolte (probabili punti di maggiore interesse)

Restituisci ciò che hai capito: «Mi sembra di sentire tre fili principali: [X], [Y], [Z]. Ti sembra che uno di questi possa diventare l'ossatura del libro?»

---

## Dopo l'intervista

Prepara un riepilogo:

```
PROFILO DEL LIBRO (bozza)

Premessa: La maggior parte delle persone crede [X]. Questo libro sostiene [Y].
Lettore: [persona specifica con un problema concreto]
Promessa: Dopo la lettura, il lettore [cambiamento specifico]
Differenza: A differenza di [libri esistenti], questo libro [differenza principale]
Struttura intuitiva: [titoli o temi delle 3-5 parti]
Primo capitolo da scrivere: [titolo]
Capitolo che sta evitando: [titolo]
```

Chiedi: > Ti sembra corretto? Che cosa non va o manca?

Dopo la conferma:
1. Save to `book.config.json` under `"book_profile"`
2. Crea una prima bozza di `outline.md` a partire dalla struttura intuitiva
3. Di' all'autore: > Profilo del libro salvato e scaletta preparata. Quando vuoi, esegui `/ghost-writer:setup-voice` per definire la voce del libro.
