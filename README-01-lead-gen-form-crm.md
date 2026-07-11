# 01 · Lead-gen: Form → Arricchimento → Sheet + Notifica

**Cosa fa:** un visitatore compila il form (nativo n8n, zero tool esterni) → i dati vengono normalizzati, la mail validata, il sito arricchito con descrizione azienda → il lead finisce su un Google Sheet (il tuo mini-CRM) → tu ricevi la notifica su Telegram in tempo reale.

**Perché ti serve:** i lead che aspettano ore nella inbox si raffreddano. Qui li vedi in 5 secondi, già arricchiti.

## Nodi richiesti
- n8n Form Trigger (nativo, gratis)
- Google Sheets (credenziale OAuth2)
- Telegram (bot token - 2 min per crearlo con @BotFather)
- HTTP Request → microlink.io (gratis, opzionale: se fallisce il flusso continua)

## Setup in 10 minuti
1. Importa il JSON (`Workflow → Import from File`)
2. Collega le credenziali Google Sheets e Telegram
3. Crea un Google Sheet con tab `Lead` e intestazioni: `nome, email, azienda, sito, fonte, data, descrizione_azienda`
4. Sostituisci le variabili qui sotto
5. Attiva il workflow e copia l'URL **Production** del form → mettilo sul tuo sito

## Variabili da configurare
| Dove | Variabile | Cosa mettere |
|---|---|---|
| Nodo *Salva su Google Sheet* | `INSERISCI_ID_GOOGLE_SHEET` | ID del foglio (dalla URL del foglio) |
| Nodo *Notifica Telegram* | `INSERISCI_CHAT_ID` | Chat ID Telegram (chiedi a @userinfobot) |

## Problemi comuni
- **Il form non risponde** → stai usando l'URL di test con workflow spento: attiva il workflow e usa l'URL Production.
- **Righe vuote sul foglio** → le intestazioni della prima riga devono corrispondere esattamente ai nomi colonna.
- **Arricchimento sempre vuoto** → il campo "Sito web" è opzionale: senza sito, la descrizione resta vuota (voluto).
