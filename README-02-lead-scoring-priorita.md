# 02 · Lead scoring: punteggio e priorità automatici

**Cosa fa:** ogni ora legge il foglio `Lead` riempito dal workflow 01 → calcola per ogni nuovo lead un punteggio da 0 a 100 e una priorità → riscrive le due colonne sul foglio → ti avvisa su Telegram solo quando arriva un lead ad alta priorità.

**Perché ti serve:** dopo qualche settimana il foglio ha 200 righe e non sai da chi ripartire. Con punteggio e priorità apri il foglio, ordini per punteggio e sai chi chiamare per primo. E smetti di ricevere una notifica per ogni curioso che compila il form.

Funziona in coppia con il workflow 01, ma va bene anche su un foglio riempito a mano: servono solo le colonne giuste.

## Nodi richiesti
- Schedule Trigger (nativo, gratis)
- Google Sheets (credenziale OAuth2, la stessa del workflow 01)
- Code (nativo)
- Telegram (bot token, lo stesso del workflow 01)

## Setup in 5 minuti
1. Importa il JSON (`Workflow → Import from File`)
2. Aggiungi al foglio `Lead` due colonne: `punteggio` e `priorita`
3. Collega le credenziali Google Sheets e Telegram
4. Sostituisci le variabili qui sotto
5. Attiva il workflow

Intestazioni complete attese sul foglio: `nome, email, azienda, sito, fonte, data, descrizione_azienda, punteggio, priorita`

## Variabili da configurare
| Dove | Variabile | Cosa mettere |
|---|---|---|
| Nodi *Leggi lead dal CRM* e *Aggiorna punteggio sul Sheet* | `INSERISCI_ID_GOOGLE_SHEET` | ID del foglio (dalla URL del foglio) |
| Nodo *Avviso lead caldo* | `INSERISCI_CHAT_ID` | Chat ID Telegram (chiedi a @userinfobot) |

## Come si calcola il punteggio
| Segnale | Punti |
|---|---|
| Email su dominio aziendale (non gmail, libero, hotmail...) | +30 |
| Sito web indicato | +25 |
| Nome azienda indicato | +20 |
| Descrizione azienda trovata online (dal workflow 01) | +15 |
| Arrivato da un canale diverso dal form del sito | +10 |

Da 60 in su la priorità è `alta`, da 30 a 59 `media`, sotto 30 `bassa`.

I pesi sono cinque righe dentro il nodo *Calcola punteggio*. Cambiali: se lavori solo con partite IVA, alza il peso dell'email aziendale; se il sito non ti dice niente, azzeralo. Il punto non è il mio punteggio, è avere un criterio scritto invece che a occhio.

## Perché non riscrive sempre tutto
Il nodo *Calcola punteggio* salta le righe che hanno già un valore in `punteggio`. Così il workflow può girare ogni ora senza toccare i lead già lavorati e senza consumare quota API. Se vuoi ricalcolare un lead, svuota la sua cella `punteggio`.

## Problemi comuni
- **Niente si aggiorna sul foglio** → la colonna `email` deve esistere ed essere identica su tutte le righe: il nodo di update usa l'email per trovare la riga giusta.
- **Errore "column not found"** → hai dimenticato di aggiungere le colonne `punteggio` e `priorita` nella prima riga del foglio.
- **Nessuna notifica Telegram** → normale se nessun lead arriva a 60. Abbassa la soglia nel nodo *Calcola punteggio* oppure guarda direttamente il foglio.
- **Punteggi tutti bassi** → controlla che il workflow 01 stia scrivendo `azienda` e `sito`: se quei campi del form sono opzionali e nessuno li compila, mancano 45 punti su 100.

## Vuoi gli altri 9 workflow
Follow-up automatico post-form, promemoria pagamenti, report KPI settimanale, sync CRM-Sheet, preventivi automatici, onboarding clienti, monitoraggio menzioni, content repurposing, backup automatico. Più 32 prompt AI in italiano e la guida setup completa.

Pack completo: https://dabiengineer.gumroad.com/l/automazioni-n8n
Per i primi 50: tier Plus a 49 euro invece di 79 col codice PRIMI50.

## Licenza
MIT. Usalo, modificalo, usalo per i tuoi clienti.
