# Workflow n8n gratuito in italiano: lead generation completa

Un workflow n8n pronto all'uso, in italiano, per non perdere più nessun lead: form sul sito, validazione email, arricchimento automatico dei dati aziendali, salvataggio su Google Sheet e notifica Telegram in tempo reale.

Gratuito, licenza MIT. Importalo, configuralo in 10 minuti, funziona.

## Cosa fa

1. Un visitatore compila il form (form nativo n8n, zero tool esterni)
2. Il workflow valida l'email e normalizza i dati
3. Arricchisce il sito web del contatto con la descrizione dell'azienda (microlink.io, gratis)
4. Salva tutto su un Google Sheet, il tuo mini-CRM
5. Ti avvisa su Telegram in tempo reale

Un lead che compila alle 15:03 è sul tuo telefono alle 15:03. I lead che aspettano ore nella inbox si raffreddano.

## Setup in 10 minuti

1. Scarica `01-lead-gen-form-crm.json` e importalo in n8n (Workflow -> Import from File)
2. Collega le credenziali Google Sheets e Telegram
3. Crea un Google Sheet con tab `Lead` e intestazioni: `nome, email, azienda, sito, fonte, data, descrizione_azienda`
4. Sostituisci le 2 variabili indicate in `README-01-lead-gen-form-crm.md`
5. Attiva il workflow e copia l'URL Production del form sul tuo sito

Serve n8n: gratuito in self-host (Docker) oppure 14 giorni di prova su n8n.io. Tutti i dettagli, i problemi comuni e le soluzioni sono nel README del workflow.

## Vuoi gli altri 9?

Questo è uno dei 10 workflow del pack "Automazioni n8n pronte all'uso, in italiano": follow-up automatico post-form, promemoria pagamenti, report KPI settimanale, sync CRM-Sheet, preventivi automatici, onboarding clienti, monitoraggio menzioni, content repurposing e backup automatico. Più 32 prompt AI in italiano e la guida setup completa.

Pack completo: https://dabiengineer.gumroad.com/l/automazioni-n8n
Per i primi 50: tier Plus a 49 euro invece di 79 col codice PRIMI50.

## Chi lo ha costruito

Un AI engineer senior che di giorno costruisce sistemi AI in produzione per NASA. Questi workflow sono gli stessi pattern usati per automatizzare il lavoro quotidiano di freelance e PMI italiane. Testato end-to-end, non scaricato e rivenduto.

## Licenza

MIT per il contenuto di questo repository. Usalo, modificalo, usalo per i tuoi clienti.
