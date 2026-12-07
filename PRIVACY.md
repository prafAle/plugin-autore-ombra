# Informativa sulla privacy — Ghost Writer

_Last updated: December 3, 2026_

Ghost Writer è un plugin open source per Claude Code. Questa informativa spiega quali dati vengono trattati dal plugin.

## Raccolta dei dati

Il plugin **non** raccoglie, conserva, trasmette né vende dati personali. Non include strumenti di analisi, telemetria, tracciamento o account. L'unico server coinvolto appartiene al servizio facoltativo e a pagamento KDP Ready Pack descritto sotto, utilizzato solo su tua richiesta.

## Dove vengono conservati i dati

Tutto ciò che crea il plugin — profilo dell'autore, configurazione del libro, campione della voce, capitoli, file di memoria, note di sessione ed esportazioni — viene salvato come file di testo **nella cartella locale del progetto**. Questi file sono tuoi e puoi modificarli o eliminarli in qualsiasi momento.

## Claude e Anthropic

Il plugin viene eseguito in Claude Code. I testi che scrivi e i file letti dal plugin vengono elaborati da Claude, secondo l'[Informativa sulla privacy di Anthropic](https://www.anthropic.com/legal/privacy) e i termini del tuo piano Claude. Il plugin non invia i tuoi dati altrove, tranne al servizio facoltativo KDP Ready Pack se scegli di utilizzarlo (vedi sotto).

## Download e pubblicazione facoltativi

- **Podcast** (`/ghost-writer:podcast`): la sintesi vocale viene eseguita offline (Piper). Al primo utilizzo, alcune funzioni musicali facoltative scaricano da GitHub librerie audio gratuite (per esempio VCSL e Growlybass). Questi download non contengono dati che ti riguardano.
- **Sito web e feed del podcast** (`/ghost-writer:site`, `/ghost-writer:podcast`): i contenuti vengono pubblicati solo se scegli di inviarli a un servizio di hosting a tua scelta (per esempio GitHub Pages). In tal caso si applica l'informativa sulla privacy di quel servizio.

## Servizio facoltativo a pagamento: KDP Ready Pack

`/ghost-writer:export-kdp` è l'unica funzione che invia i tuoi file a un server gestito dall'autore di Ghost Writer, e solo dopo averti mostrato il prezzo e aver ricevuto il tuo consenso. Invia i file elencati sullo schermo (manoscritto o PDF dell'interno, EPUB, immagine della copertina) e le opzioni e i testi della scheda che hai approvato, per creare un'anteprima gratuita e, se paghi, il tuo KDP Ready Pack. I file e l'anteprima vengono eliminati 7 giorni dopo il caricamento. Se non acquisti il pacchetto, il record del lavoro (opzioni e testi della scheda, senza file) viene eliminato dopo 30 giorni. Un pacchetto acquistato viene conservato per 12 mesi, così puoi scaricarlo di nuovo. Il pagamento è gestito da Stripe (merchant of record), che riceve i tuoi dati di pagamento secondo la propria informativa sulla privacy e comunica al servizio l'indirizzo email usato per il pagamento. L'indirizzo serve solo per inviarti il link al pacchetto, ricordarti la data di eliminazione e rimandarti i link su richiesta (`/ghost-writer:export-kdp recover`). Il token che consente di accedere al pacchetto è conservato solo in `kdp/.job.json` nel progetto, file escluso da git.

## Servizi di terze parti

Oltre al servizio facoltativo KDP Ready Pack descritto sopra, il plugin non richiede chiavi API né servizi a pagamento. Gli strumenti di terze parti che installi autonomamente (per esempio ffmpeg, Pandoc, ACE-Step) sono regolati dalle rispettive licenze e informative.

## Modifiche

Le modifiche a questa informativa vengono pubblicate in questo file e registrate nella cronologia del repository.

## Contatti

Per domande o richieste, apri una issue su https://github.com/simonediroma/claude-ghost-writer/issues
