# I tuoi workflow gratuiti: lead-gen completo e lead scoring

Questi sono 2 workflow della collezione "Automazioni n8n pronte all'uso, in italiano". Te li regalo perché la qualità si giudica provandola, non leggendo una pagina di vendita.

## 01 - Lead-gen completo
Form sul sito → validazione email → arricchimento automatico dei dati aziendali → salvataggio su Google Sheet (il tuo mini-CRM) → notifica Telegram in tempo reale. Un lead che compila alle 15:03 è sul tuo telefono alle 15:03.

Come attivarlo:
1. Serve n8n: gratis in self-host o 14 giorni di prova su n8n.io (se non l'hai mai installato, nel pack completo c'è la guida passo-passo in italiano)
2. Importa `01-lead-gen-form-crm.json` (menu → Import from File)
3. Segui `README-01-lead-gen-form-crm.md`: credenziali + 2 variabili → 10 minuti

## 02 - Lead scoring automatico
Ogni ora legge i nuovi lead dal foglio, assegna un punteggio da 0 a 100 e una priorità, riscrive le colonne sul Sheet e ti avvisa su Telegram solo per i lead caldi. Dopo un mese il foglio ha 200 righe: ordini per punteggio e sai chi chiamare per primo.

Come attivarlo:
1. Importa `02-lead-scoring-priorita.json`
2. Aggiungi al foglio `Lead` le colonne `punteggio` e `priorita`
3. Segui `README-02-lead-scoring-priorita.md`: stesse credenziali + 2 variabili → 5 minuti

I pesi del punteggio sono cinque righe dentro un nodo Code: cambiali per la tua nicchia.

Versione sempre aggiornata su GitHub: https://github.com/dabiH2/Automazioni-n8n

## Ti sono stati utili?
Nel pack completo trovi gli altri 9 workflow (follow-up automatico, promemoria pagamenti, report KPI, sync CRM, preventivi automatici e altri) + 32 prompt AI in italiano + la guida setup completa con troubleshooting.

Early-bird: 49 euro invece di 79 per i primi 50, col codice PRIMI50.
Pack completo: https://dabiengineer.gumroad.com/l/automazioni-n8n

Costruito e testato da un AI engineer che di giorno lavora su sistemi in produzione per NASA. Garanzia 14 giorni, senza domande.
