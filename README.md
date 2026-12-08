> Versione italiana qui sotto. **[English version](#english)**.

# Workflow n8n gratuiti in italiano: lead generation, lead scoring e scadenzario clienti

Tre workflow n8n pronti all'uso, in italiano. I primi due servono a non perdere più nessun lead e a sapere subito quali valgono una telefonata: form sul sito, validazione email, arricchimento automatico dei dati aziendali, salvataggio su Google Sheet, notifica Telegram in tempo reale e punteggio automatico di priorità. Il terzo è per gli studi professionali: manda da solo i promemoria di scadenza ai clienti e smette quando i documenti arrivano.

Gratuiti, licenza MIT. Importali, configurali in 10 minuti, funzionano.

## Cosa c'è dentro

| # | Workflow | Cosa fa |
|---|---|---|
| 01 | [Lead-gen: form, arricchimento, Sheet e notifica](README-01-lead-gen-form-crm.md) | Cattura ogni lead dal form e te lo manda su Telegram in tempo reale |
| 02 | [Lead scoring: punteggio e priorità automatici](README-02-lead-scoring-priorita.md) | Dà a ogni lead un punteggio da 0 a 100 e ti avvisa solo per quelli caldi |
| 03 | [Scadenzario clienti: promemoria e solleciti automatici](README-03-scadenzario-solleciti.md) | Ricorda ai clienti i documenti mancanti prima della scadenza, e si ferma da solo |

I primi due lavorano in coppia sullo stesso Google Sheet. Il terzo è indipendente e usa un foglio suo. Ognuno funziona anche da solo.

## 01 - Dal form al mini-CRM

1. Un visitatore compila il form (form nativo n8n, zero tool esterni)
2. Il workflow valida l'email e normalizza i dati
3. Arricchisce il sito web del contatto con la descrizione dell'azienda (microlink.io, gratis)
4. Salva tutto su un Google Sheet, il tuo mini-CRM
5. Ti avvisa su Telegram in tempo reale

Un lead che compila alle 15:03 è sul tuo telefono alle 15:03. I lead che aspettano ore nella inbox si raffreddano.

### Setup in 10 minuti

1. Scarica `01-lead-gen-form-crm.json` e importalo in n8n (Workflow -> Import from File)
2. Collega le credenziali Google Sheets e Telegram
3. Crea un Google Sheet con tab `Lead` e intestazioni: `nome, email, azienda, sito, fonte, data, descrizione_azienda`
4. Sostituisci le 2 variabili indicate in `README-01-lead-gen-form-crm.md`
5. Attiva il workflow e copia l'URL Production del form sul tuo sito

## 02 - Quale lead chiamo per primo

1. Ogni ora legge i nuovi lead dal foglio
2. Calcola un punteggio da 0 a 100 (email aziendale, sito, nome azienda, descrizione trovata online, canale)
3. Assegna priorità alta, media o bassa e riscrive le due colonne sul foglio
4. Ti avvisa su Telegram solo per i lead ad alta priorità

Dopo un mese il foglio ha 200 righe e non sai da chi ripartire. Ordini per punteggio e lo sai.

### Setup in 5 minuti

1. Scarica `02-lead-scoring-priorita.json` e importalo in n8n
2. Aggiungi al foglio `Lead` due colonne: `punteggio` e `priorita`
3. Collega le stesse credenziali Google Sheets e Telegram
4. Sostituisci le 2 variabili indicate in `README-02-lead-scoring-priorita.md`
5. Attiva il workflow

I pesi del punteggio sono cinque righe dentro un nodo Code: cambiali per la tua nicchia.

## 03 - Chi non ha ancora mandato i documenti

1. Ogni mattina legge lo scadenzario dal foglio
2. Tiene solo le scadenze a 10 e a 3 giorni di distanza, per i clienti che non hanno ancora consegnato
3. Manda a ognuno un promemoria con la data e l'elenco di cosa manca
4. Scrive sul foglio che il sollecito e' partito e avvisa lo studio su Telegram

Rincorrere i clienti per gli stessi documenti ogni mese non e' consulenza, e' segreteria. Questo workflow la fa al posto tuo e smette da solo quando segni che i documenti sono arrivati.

### Setup in 10 minuti

1. Scarica `03-scadenzario-solleciti.json` e importalo in n8n
2. Crea un Google Sheet con tab `Scadenze` e le intestazioni indicate in `README-03-scadenzario-solleciti.md`
3. Collega le credenziali Google Sheets, Gmail e Telegram
4. Sostituisci le 3 variabili nel nodo Code e il chat id nel nodo Telegram
5. Attiva il workflow

Una riga per scadenza, non per cliente. I giorni di preavviso sono una riga dentro il nodo Code: di default 10 e 3.

Serve n8n: gratuito in self-host (Docker) oppure 14 giorni di prova su n8n.io. Tutti i dettagli, i problemi comuni e le soluzioni sono nei README dei singoli workflow.

## Ti avviso quando ne esce uno nuovo

I tre workflow qui sopra restano gratis e senza registrazione: scarichi il JSON e li usi, oggi e fra sei mesi.

Se vuoi sapere quando ne pubblico di nuovi, lo stesso workflow lead-gen sta anche su Gumroad come download gratuito. Lasci l'email, scarichi, e i prossimi ti arrivano senza che tu debba ricontrollare questa pagina.

Download gratuito: https://dabiengineer.gumroad.com/l/lead-gen-gratis

## Vuoi gli altri 9?

Questi sono 3 workflow gratuiti. Il pack "Automazioni n8n pronte all'uso, in italiano" ne contiene altri 9: follow-up automatico post-form, promemoria pagamenti, report KPI settimanale, sync CRM-Sheet, preventivi automatici, onboarding clienti, monitoraggio menzioni, content repurposing e backup automatico. Più 32 prompt AI in italiano e la guida setup completa.

Pack completo: https://dabiengineer.gumroad.com/l/automazioni-n8n
Per i primi 50: tier Plus a 49 euro invece di 79 col codice PRIMI50.

## Preventivi AI (in arrivo)

Se fai preventivi a mano, sto testando uno strumento dedicato: descrivi il lavoro e ricevi un preventivo professionale pronto da inviare. Accesso anticipato, waitlist via email, nessun form.

Waitlist: https://dabih2.github.io/preventivi-ai/

## Chi lo ha costruito

Un AI engineer senior che di giorno costruisce sistemi AI in produzione per NASA. Questi workflow sono gli stessi pattern usati per automatizzare il lavoro quotidiano di freelance e PMI italiane. Testato end-to-end, non scaricato e rivenduto.

## Licenza

MIT per il contenuto di questo repository. Usalo, modificalo, usalo per i tuoi clienti.

---

## English

**Free n8n workflows: lead capture to Google Sheets, mini CRM, Telegram alerts, automatic lead scoring and client deadline reminders.**

Three ready-to-use n8n workflows. The first two capture every lead the moment it arrives and tell you which ones are worth a call: a native form on your site, email validation, automatic company data enrichment, a row saved to Google Sheets as a lightweight CRM, a real-time Telegram notification, and an automatic 0 to 100 priority score. The third one is for professional firms: it emails clients their upcoming deadlines and stops on its own once the paperwork arrives. Free, MIT licensed, import and configure in about 10 minutes. Comments and field names in the JSON are in Italian, but the workflows themselves work in any language.

### What is inside

| # | Workflow | What it does |
|---|---|---|
| 01 | Lead-gen: form, enrichment, Sheet and alert | Captures every form lead and pushes it to Telegram in real time |
| 02 | Lead scoring: automatic score and priority | Scores each lead from 0 to 100 and alerts you only for the hot ones |
| 03 | Client deadlines: automatic reminders | Reminds clients of missing documents before the deadline, and stops by itself |

The first two run on the same Google Sheet. The third one is independent and uses its own sheet. Each also works on its own.

### 01 - From form to mini CRM

1. A visitor fills in the form (native n8n form, no external tools)
2. The workflow validates the email and normalizes the data
3. It enriches the contact with the company description (microlink.io, free)
4. It saves everything to a Google Sheet, your mini CRM
5. It pings you on Telegram in real time

A lead who submits at 15:03 is on your phone at 15:03. Leads that sit in an inbox for hours go cold.

Setup: download `01-lead-gen-form-crm.json`, import it into n8n, connect Google Sheets and Telegram, create a Google Sheet with a `Lead` tab and the headers `nome, email, azienda, sito, fonte, data, descrizione_azienda`, replace the 2 variables noted in `README-01-lead-gen-form-crm.md`, then activate it and copy the form Production URL to your site.

### 02 - Which lead do I call first

1. Every hour it reads the new leads from the sheet
2. It computes a 0 to 100 score (business email domain, website, company name, description found online, channel)
3. It assigns high, medium or low priority and writes both columns back to the sheet
4. It pings you on Telegram only for high priority leads

After a month your sheet has 200 rows and you no longer know where to restart. Sort by score and you do.

Setup: download `02-lead-scoring-priorita.json`, import it, add two columns `punteggio` and `priorita` to the `Lead` tab, connect the same credentials, replace the 2 variables noted in `README-02-lead-scoring-priorita.md`, then activate it. The scoring weights are five lines inside a Code node, so you can tune them for your niche.

### 03 - Who has not sent the documents yet

1. Every morning it reads your deadline sheet
2. It keeps only the deadlines 10 and 3 days out, for clients who have not delivered yet
3. It emails each of them a reminder with the date and the list of what is missing
4. It records the reminder on the sheet and pings your team on Telegram

Chasing clients for the same documents every month is not advisory work, it is admin. This workflow does it for you and stops on its own when you mark the documents as received.

Setup: download `03-scadenzario-solleciti.json`, import it, create a Google Sheet with a `Scadenze` tab and the headers listed in `README-03-scadenzario-solleciti.md`, connect Google Sheets, Gmail and Telegram, replace the 3 variables in the Code node and the chat id in the Telegram node, then activate it. One row per deadline, not per client. The reminder windows are one line inside the Code node, 10 and 3 days by default.

You need n8n: free when self-hosted with Docker, or a 14-day trial on n8n.io. Full setup notes and common fixes are in each workflow README.

### Hear about the next ones

The three workflows above stay free and need no sign-up: download the JSON and use it.

If you want to know when new ones land, the lead-gen workflow is also on Gumroad as a free download. Leave your email, grab it, and the next ones reach you without checking back here.

Free download: https://dabiengineer.gumroad.com/l/lead-gen-gratis

### More workflows

These 3 are free. The pack "Automazioni n8n pronte all'uso" (in Italian) adds 9 more: post-form auto follow-up, payment reminders, weekly KPI report, CRM-to-Sheet sync, automated quotes, client onboarding, mention monitoring, content repurposing and automated backup. Plus 32 AI prompts and a full setup guide.

Full pack: https://dabiengineer.gumroad.com/l/automazioni-n8n

### Preventivi AI (new)

If you write quotes by hand, I am testing a dedicated tool: describe the job, get a professional quote ready to send. Early access, email waitlist, no form.

Waitlist: https://dabih2.github.io/preventivi-ai/

### License

MIT for the content of this repository. Use it, modify it, use it with your clients.
