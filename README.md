# Sport — Organizza partite

Prototipo per organizzare partite di qualsiasi sport.

Prova l'app:
https://gianmarcochirivi-crypto.github.io/sport/

Repository:
https://github.com/gianmarcochirivi-crypto/sport

## Cosa fa

- **Selezione per sport**: partite e richieste non stanno tutte sulla stessa pagina; si sceglie lo sport (con conteggi di partite, posti liberi e richieste in attesa) e si vedono solo quelle di quello sport.
- L'organizzatore crea una partita: sport, titolo, luogo, data e ora fisse oppure giorno/fascia da concordare, livello, note e **numero massimo di persone**.
- I partecipanti chiedono di partecipare indicando **disponibilità oraria** oppure **disponibilità giornaliera**.
- La richiesta resta **in attesa** finché l'organizzatore non la **accetta o rifiuta** dal pannello organizzatore.
- L'app mostra partecipanti accettati, **posti rimasti** e, quando la partita è piena, **lista d'attesa**.
- L'organizzatore può rimuovere un accettato per liberare un posto e poi accettare dalla lista d'attesa.

## Limiti della demo

- Solo dati di prova, salvati in `localStorage` nel singolo browser.
- Nessun account, nessuna password, nessun server: chi apre la pagina può usare anche il pannello organizzatore.
- I dati non sono condivisi tra telefoni/computer diversi. Per l'uso vero servono login, database condiviso e notifiche, da approvare prima con costi dichiarati.

## File

- `index.html` — app funzionante (GitHub Pages)
- `SPECIFICHE.md` — specifiche del prodotto
- `TASK.md` — unico file di comando per le altre AI

## Zone, centri sportivi e Google Maps
- Partite filtrabili per **zona** (Triggiano, Bari e comuni limitrofi) e ordinabili per **distanza indicativa** dalla propria zona.
- Elenco demo di **centri sportivi dedicati ai vari sport**: scegliendo lo sport, i centri consigliati compaiono per primi e compilano zona/indirizzo.
- Pulsante **Apri in Google Maps** su ogni partita e centro: usa il link pubblico di ricerca Google Maps, **senza API key e senza spese**.
- La distanza è indicativa tra centri zona (coordinate approssimative), non è navigazione né tempo di viaggio.
- Centri e indirizzi in demo sono di prova: prima dell'uso vero vanno sostituiti/verificati con centri reali.
