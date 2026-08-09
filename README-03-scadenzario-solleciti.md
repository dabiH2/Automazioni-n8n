# 03 · Scadenzario clienti: promemoria e solleciti automatici

Il workflow legge il tuo scadenzario su Google Sheet, capisce chi non ha ancora consegnato i documenti e manda il promemoria al cliente. Due volte per scadenza: dieci giorni prima e tre giorni prima. Si ferma da solo quando segni che i documenti sono arrivati.

È pensato per studi commercialisti, consulenti del lavoro e studi professionali, cioè per chi ogni mese rincorre le stesse persone per gli stessi documenti.

Non serve cambiare gestionale. Il foglio di calcolo è l'unica cosa che il workflow legge e scrive.

## Nodi richiesti

- Schedule Trigger
- Google Sheets (lettura e aggiornamento)
- Code
- If
- Gmail
- Telegram

## Setup in 10 minuti

1. Scarica `03-scadenzario-solleciti.json` e importalo in n8n (Workflow -> Import from File)
2. Crea un Google Sheet con tab `Scadenze` e queste intestazioni esatte:
   `id, cliente, referente, email, scadenza_tipo, scadenza_data, documenti_attesi, documenti_ricevuti, ultimo_sollecito, solleciti_inviati`
3. Metti l'ID del foglio nei due nodi Google Sheets al posto di `INSERISCI_ID_GOOGLE_SHEET`
4. Nel nodo Code sostituisci `INSERISCI_NOME_STUDIO` e `INSERISCI_FIRMA`
5. Nel nodo Telegram metti il tuo chat id
6. Collega le credenziali Google Sheets, Gmail e Telegram
7. Attiva il workflow

## Come si compila il foglio

| colonna | cosa ci va | obbligatoria |
|---|---|---|
| `id` | un numero progressivo, serve a riscrivere la riga giusta | sì |
| `cliente` | nome del cliente, finisce solo nell'avviso Telegram | no |
| `referente` | nome di chi legge la mail, apre il messaggio | no |
| `email` | destinatario del promemoria | sì |
| `scadenza_tipo` | come si chiama la scadenza, esempio `IVA trimestrale` | sì |
| `scadenza_data` | `GG/MM/AAAA` oppure `AAAA-MM-GG`, funzionano entrambi | sì |
| `documenti_attesi` | cosa manca, esempio `fatture di giugno` | no |
| `documenti_ricevuti` | scrivi `si` quando arrivano e i solleciti si fermano | no |
| `ultimo_sollecito` | la scrive il workflow, non toccarla | no |
| `solleciti_inviati` | la scrive il workflow, non toccarla | no |

Una riga per scadenza, non per cliente. Lo stesso cliente con tre scadenze occupa tre righe con tre `id` diversi.

## Variabili da configurare

Sono tre, tutte nel nodo Code `Chi va sollecitato oggi`:

- `STUDIO`: il nome che compare nell'oggetto della mail
- `FIRMA`: la firma in fondo al messaggio, esempio `Studio Rossi, segreteria, 010 1234567`
- `FINESTRE`: i giorni di preavviso, di default `[10, 3]`

Se vuoi un solo sollecito metti `[5]`. Se ne vuoi tre metti `[15, 7, 2]`. Il workflow manda una mail per ogni finestra che centra esattamente quel numero di giorni.

## Perché non manda mai due volte la stessa mail

Ci sono tre blocchi, in ordine:

1. Se `documenti_ricevuti` contiene `si` la riga viene saltata
2. Il giorno deve coincidere esattamente con una delle finestre, quindi a 9 o 4 giorni dalla scadenza non parte niente
3. Se `ultimo_sollecito` è già la data di oggi la riga viene saltata, così un'esecuzione manuale non duplica il messaggio

Le date sono calcolate sull'ora locale, non su UTC. In Italia la differenza è di una o due ore e senza questa accortezza la data scritta sul foglio finirebbe indietro di un giorno.

## Cosa vede il cliente

```
Oggetto: IVA trimestrale: mancano 10 giorni (Studio Rossi)

Buongiorno Marco,
un promemoria dallo studio: la scadenza IVA trimestrale e' tra 10 giorni, il 19/08/2026.

Ci servono ancora: fatture di giugno.

Se avete gia' inviato tutto, ignorate pure questa mail: il promemoria parte in automatico
e si ferma appena registriamo i documenti.

Grazie,
Studio Rossi, segreteria, 010 1234567
```

L'ultima frase serve a te più che al cliente: dice che il messaggio è automatico e toglie l'imbarazzo di aver sollecitato qualcuno che aveva già consegnato.

## Problemi comuni

**Non parte nessuna mail.** Controlla che `scadenza_data` sia a 10 o 3 giorni esatti da oggi. A 9 giorni non parte niente, è voluto.

**Errore sul nodo di aggiornamento.** La colonna `id` deve essere piena e senza duplicati: è quella che identifica la riga da riscrivere.

**Le date non vengono lette.** Se il foglio formatta la colonna come data, Google può restituire un valore diverso da quello che vedi. Metti la colonna in formato testo e scrivi `19/08/2026`.

**Arrivano due mail allo stesso cliente.** Sono due scadenze diverse sulla stessa email, ed è il comportamento corretto. Se vuoi un messaggio unico raggruppa le righe prima del nodo Gmail.

**Gmail rifiuta l'invio.** Le credenziali Gmail in n8n richiedono OAuth2, non la password dell'account.

## Vuoi gli altri 9 workflow

Il pack "Automazioni n8n pronte all'uso, in italiano" contiene altri 9 workflow: follow-up automatico post-form, promemoria pagamenti, report KPI settimanale, sync CRM-Sheet, preventivi automatici, onboarding clienti, monitoraggio menzioni, content repurposing e backup automatico. Più 32 prompt AI in italiano e la guida setup completa.

Pack completo: https://dabiengineer.gumroad.com/l/automazioni-n8n
Per i primi 50: tier Plus a 49 euro invece di 79 col codice PRIMI50.

## Licenza

MIT. Usalo, modificalo, usalo per i tuoi clienti.
