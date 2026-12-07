# Ghost Writer + GitHub — guida pratica

Come usare GitHub con il plugin Ghost Writer: perché conviene, come collegarlo a Claude (Desktop e Code) e quali funzioni GitHub usare per il sito del libro.

---

## 1. Perché usare GitHub

Un libro scritto con Ghost Writer è una cartella di file di testo (`chapters/`, `book.config.json`, `book-memory.md`, `outline.md`, `graph/`, `podcast/`…). Pubblicarlo su GitHub offre diversi vantaggi:

| Vantaggio | Cosa significa per l'autore |
|---|---|
| **Cronologia delle versioni** | Ogni ciclo `demolish` → `integrate` modifica il testo. Con git puoi rivedere o ripristinare qualsiasi versione precedente di un capitolo, anche dopo mesi. |
| **Backup automatico** | Il libro non è solo sul tuo computer. Se il disco si rompe, esegui `git clone` e riprendi a lavorare. |
| **Lavoro da più dispositivi** | Scrivi con Claude Desktop a casa, rivedi con Claude Code sul portatile o usa claude.ai/code nel browser: la stessa cartella, sempre aggiornata. |
| **Collaborazione** | Coautori, editor e lettori beta possono proporre modifiche (pull request) o lasciare note (issue) senza intervenire direttamente sul testo principale. |
| **Sito web gratuito** | `/ghost-writer:site` genera un sito pronto per **GitHub Pages**, con hosting gratuito e HTTPS incluso. |
| **Distribuzione** | PDF, EPUB e MP3 del podcast possono essere pubblicati nelle **release** di GitHub, con un link stabile per ogni versione. |
| **Galleria** | `/ghost-writer:gallery` apre una pull request su claudeghostwriter.com per inserire il libro nella galleria del sito. Senza un account GitHub viene proposto un modulo; con l'account, la procedura è automatica. |

**Repository privato o pubblico?** Le bozze dovrebbero essere in un repository **privato**. Nota: GitHub Pages su un repository privato richiede un piano a pagamento (GitHub Pro). Alternativa gratuita: repository privato per il libro e repository pubblico solo per il sito (vedi §3.5).

---

## 2. Configurazione

### 2.1 Prerequisiti (una volta sola)

1. Crea un account su [github.com](https://github.com).
2. Installa **git** ([git-scm.com](https://git-scm.com)) e **GitHub CLI** ([cli.github.com](https://cli.github.com)).
3. Accedi dal terminale:

   ```bash
  gh auth login        # GitHub.com → HTTPS → accedi dal browser
  gh auth setup-git    # consenti a git di usare le credenziali di gh
   ```

4. Trasforma la cartella del libro in un repository:

   ```bash
   cd my-book
   git init
   git add .
   git commit -m "Start of the book"
   gh repo create my-book --private --source . --push
   ```

Il plugin include già un `.gitignore` che esclude le voci Piper, i campioni audio e i kit musicali (file grandi che si possono rigenerare).

### 2.2 Claude Code (terminale, IDE, app desktop)

Claude Code usa direttamente `git` e `gh` installati sul computer: dopo aver completato il §2.1 non serve altro.

**Installa il plugin da GitHub:**

```bash
/plugin marketplace add simonediroma/claude-ghost-writer
/plugin install ghost-writer@simonediroma-ghost-writer
/ghost-writer:check
```

**Aggiorna il plugin** quando è disponibile una nuova versione:

```bash
/plugin marketplace update simonediroma-ghost-writer
```

**Uso quotidiano** — basta chiedere con parole semplici:

- *"Esegui il commit del capitolo 3 con un messaggio che riassuma le modifiche integrate"*
- *"Mostrami cosa è cambiato nel capitolo 5 da ieri"*
- *"Ripristina il capitolo 2 alla versione precedente all'analisi critica"*
- *"Esegui il push su GitHub"*

Abitudine consigliata: un commit al termine di ogni ciclo `/ghost-writer:chapter` e dopo ogni `integrate`.

**Facoltativo — Claude dentro GitHub.** `/install-github-app` installa l'app Claude GitHub nel repository: potrai poi menzionare `@claude` in una issue o pull request (per esempio *"@claude applica al capitolo 4 le correzioni indicate in questa issue"*).

**Claude Code sul web (claude.ai/code).** Collega GitHub nelle impostazioni e seleziona il repository del libro: Claude lavora su una copia nel cloud ed esegue il push su un branch. Comodo per lavorare dal telefono o da un computer senza installare nulla.

### 2.3 Claude Desktop (Chat e Cowork)

**Installa il plugin:**
- con un clic dalla [directory dei plugin Claude](https://claude.ai/customize/plugins/id/4b831b3b-c718-4a20-b786-598ed6566696%40anthropic-plugin-directory) (si sincronizza con Claude Code e Cowork), oppure
- scarica il file `.plugin` da [claudeghostwriter.com](https://claudeghostwriter.com) e trascinalo nell'app (oppure caricalo da **Settings → Plugins**).

**Collega GitHub:**
1. Seleziona **Settings → Connectors → GitHub → Connect** e autorizza l'accesso.
2. In una chat o in un Project, seleziona **+** → **Add from GitHub** e scegli il repository e i file (per esempio `outline.md`, `book-memory.md` e i capitoli).

Il connettore fornisce a Claude il **contesto** del libro (capitoli, scaletta e memoria) per discuterne, fare brainstorming o revisionarlo. Per **scrivere** file ed eseguire commit, usa Cowork sulla cartella locale del libro oppure la scheda **Code** dell'app Desktop (cioè Claude Code, che funziona come descritto al §2.2).

Flusso di lavoro misto tipico: scrivi ed esegui il commit con Claude Code o Cowork → poi discuti in Chat il capitolo appena inviato, usando il connettore GitHub.

---

## 3. Funzioni GitHub per il sito web

`/ghost-writer:site` genera `docs/index.html`: una pagina singola senza dipendenze esterne, con copertina, presentazione, download, personaggi o idee chiave, podcast e grafo del libro.

### 3.1 GitHub Pages — hosting gratuito

Il metodo più semplice, senza configurazione:

1. Commit and push `docs/`.
2. Repo → **Settings → Pages → Build and deployment → Deploy from a branch** → branch `main`, folder `/docs` → **Save**.
3. After about a minute the site is live at `https://<user>.github.io/<repo>/`.

Limiti: 1 GB per sito, 100 MB per file e circa 100 GB di traffico al mese. Un episodio a 96 kbps occupa circa 0,7 MB al minuto.

### 3.2 Dominio personalizzato

1. **Settings → Pages → Custom domain** → `www.mybook.com` → Save (GitHub crea il file `CNAME`).
2. Nel pannello del tuo provider DNS, crea un record `CNAME` da `www` a `<user>.github.io`.
3. Quando disponibile, seleziona **Enforce HTTPS**.

### 3.3 GitHub Actions — sito sempre aggiornato

Invece di ricostruire e inviare `docs/` manualmente, lascia che GitHub lo rigeneri a ogni push. Crea `.github/workflows/site.yml`:

```yaml
name: Sito del libro
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install pyyaml pillow
      - run: python3 build_site.py
      - uses: actions/upload-pages-artifact@v3
        with:
          path: docs

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

Poi seleziona **Settings → Pages → Source: GitHub Actions**. Da quel momento ogni push (nuovo capitolo, sincronizzazione del grafo o nuovo episodio) aggiorna automaticamente il sito e non sarà più necessario eseguire il commit di `docs/`.

### 3.4 Release — PDF, EPUB e podcast

Le release accettano file fino a 2 GB, non rientrano nel limite di 1 GB di Pages e forniscono un link stabile per ogni versione del libro:

```bash
gh release create v1.0 manuscript/my-book.pdf manuscript/my-book.epub \
  --title "Prima edizione" --notes "Capitoli 1–12"
```

Link diretto al file: `https://github.com/<user>/<repo>/releases/download/v1.0/my-book.pdf`. Usalo come `book.download` in `site.yaml`, oppure carica gli MP3 in una release e usa quell'indirizzo come `podcast.base_url` (vedi `/ghost-writer:podcast`). È utile quando il podcast supera qualche centinaio di MB.

### 3.5 Libro privato, sito pubblico

Se il repository del libro è privato e non hai GitHub Pro:

1. Crea un secondo repository **pubblico**, per esempio `my-book-site`.
2. Dopo ogni generazione, copiane i contenuti da `docs/` (oppure chiedi a Claude: *"copia docs/ nel repository del sito ed esegui il push"*).
3. Attiva Pages nel repository pubblico (§3.1).

Bozze, analisi critiche e memoria restano private: online viene pubblicato solo ciò che hai approvato in `site.yaml`.

### 3.6 Issues e Discussions — commenti dei lettori

- **Issues**: aprine una per capitolo e chiedi ai lettori beta di lasciare lì i commenti. Poi incolla il testo in `/ghost-writer:corrections import` per trasformarlo in correzioni.
- **Discussions** (Settings → Features): uno spazio pubblico per i lettori del sito. Aggiungi il link in `site.yaml` o nel piè di pagina.

### 3.7 Galleria claudeghostwriter.com

Quando il sito è online, `/ghost-writer:gallery` prepara la scheda del libro e, se `gh` è autenticato, apre una pull request nel repository ufficiale (fork, branch e PR). Se `gh` non è disponibile, genera un link a un modulo issue precompilato. Non viene inviato nulla senza il tuo consenso.

---

## Riepilogo rapido

| Obiettivo | Strumento |
|---|---|
| Versioni e backup del libro | repository privato + commit dopo ogni `integrate` |
| Scrivere con Claude | Claude Code (CLI, IDE, scheda Code) o Cowork |
| Discutere il libro in chat | Claude Desktop + connettore GitHub |
| Sito web gratuito | `/ghost-writer:site` + GitHub Pages |
| Sito aggiornato automaticamente | GitHub Actions |
| Download pesanti e podcast | GitHub Releases |
| Commenti dei lettori | Issues / Discussions |
| Vetrina pubblica | `/ghost-writer:gallery` |
