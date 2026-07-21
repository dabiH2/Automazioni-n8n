> Versione italiana qui sotto. **English version at the end of this page.**

# Workflow n8n gratuiti in italiano: lead generation e lead scoring

Due workflow n8n pronti all'uso, in italiano, per non perdere più nessun lead e sapere subito quali valgono una telefonata: form sul sito, validazione email, arricchimento automatico dei dati aziendali, salvataggio su Google Sheet, notifica Telegram in tempo reale e punteggio automatico di priorità.

Gratuiti, licenza MIT. Importali, configurali in 10 minuti, funzionano.

## Cosa c'è dentro

| # | Workflow | Cosa fa |
|---|---|---|
| 01 | [Lead-gen: form, arricchimento, Sheet e notifica](README-01-lead-gen-form-crm.md) | Cattura ogni lead dal form e te lo manda su Telegram in tempo reale |
| 02 | [Lead scoring: punteggio e priorità automatici](README-02-lead-scoring-priorita.md) | Dà a ogni lead un punteggio da 0 a 100 e ti avvisa solo per quelli caldi |

I due workflow lavorano in coppia sullo stesso Google Sheet, ma ognuno funziona anche da solo.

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

Serve n8n: gratuito in self-host (Docker) oppure 14 giorni di prova su n8n.io. Tutti i dettagli, i problemi comuni e le soluzioni sono nei README dei singoli workflow.

## Vuoi gli altri 9?

Questi sono 2 workflow gratuiti. Il pack "Automazioni n8n pronte all'uso, in italiano" ne contiene altri 9: follow-up automatico post-form, promemoria pagamenti, report KPI settimanale, sync CRM-Sheet, preventivi automatici, onboarding clienti, monitoraggio menzioni, content repurposing e backup automatico. Più 32 prompt AI in italiano e la guida setup completa.

Pack completo: https://dabiengineer.gumroad.com/l/automazioni-n8n
Per i primi 50: tier Plus a 49 euro invece di 79 col codice PRIMI50.

## Chi lo ha costruito

Un AI engineer senior che di giorno costruisce sistemi AI in produzione per NASA. Questi workflow sono gli stessi pattern usati per automatizzare il lavoro quotidiano di freelance e PMI italiane. Testato end-to-end, non scaricato e rivenduto.

## Licenza

MIT per il contenuto di questo repository. Usalo, modificalo, usalo per i tuoi clienti.

---

## English

**Free n8n workflows: lead capture to Google Sheets, mini CRM, Telegram alerts and automatic lead scoring.**

Two ready-to-use n8n workflows that capture every lead the moment it arrives and tell you which ones are worth a call: a native form on your site, email validation, automatic company data enrichment, a row saved to Google Sheets as a lightweight CRM, a real-time Telegram notification, and an automatic 0 to 100 priority score. Free, MIT licensed, import and configure in about 10 minutes. Comments and field names in the JSON are in Italian, but the workflows themselves work in any language.

### What is inside

| # | Workflow | What it does |
|---|---|---|
| 01 | Lead-gen: form, enrichment, Sheet and alert | Captures every form lead and pushes it to Telegram in real time |
| 02 | Lead scoring: automatic score and priority | Scores each lead from 0 to 100 and alerts you only for the hot ones |

Both run on the same Google Sheet, and each one also works on its own.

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

You need n8n: free when self-hosted with Docker, or a 14-day trial on n8n.io. Full setup notes and common fixes are in each workflow README.

### More workflows

These 2 are free. The pack "Automazioni n8n pronte all'uso" (in Italian) adds 9 more: post-form auto follow-up, payment reminders, weekly KPI report, CRM-to-Sheet sync, automated quotes, client onboarding, mention monitoring, content repurposing and automated backup. Plus 32 AI prompts and a full setup guide.

Full pack: https://dabiengineer.gumroad.com/l/automazioni-n8n

### License

MIT for the content of this repository. Use it, modify it, use it with your clients.
