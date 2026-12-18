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

## Aggiornamento 2026-12-18 — demo completa senza server
Selezione sport in alto alla schermata. Login/registrazione solo dimostrativi in localStorage (password non protette, non usare password vere), ruoli demo partecipante/organizzatore/moderatore, Le mie partite, pannello solo proprie partite, notifiche in-app, punteggio organizzatori dopo partita giocata, valutazione organizzatore, segnalazioni/blocchi, chat partita demo, squadre/ruoli, quota campo come promemoria (nessun pagamento online), bozza/pubblicata/annullata/giocata, calendario .ics.
Limite: dati solo in questo browser, non condivisi tra telefoni. Login vero/dati condivisi/notifiche esterne/Maps API/pagamenti online richiedono scelta server/Firebase/Supabase con costi prima.

Ordine schermata: selezione sport prima di tutto; scegliendo uno sport si apre la pagina degli eventi già creati di quello sport, per vedere e partecipare. La creazione evento è separata, con pulsante secondario, e si può tornare agli eventi o alla selezione sport.

## Pubblicità e sponsor (demo, 2026-12-18)
Sistema sponsor configurabile solo dimostrativo: slot banner in home selezione sport e nella pagina eventi, sponsor locali filtrati per sport/zona (con consenso demo), centri sponsorizzati con etichetta «Centro sponsorizzato», conteggio click solo in questo browser, admin demo (moderatore@prova.it / prova123) per aggiungere/attivare/disattivare sponsor e azzerare click. Placeholder consenso privacy: senza consenso o con rifiuto si vedono solo sponsor generici. Nessuna rete pubblicitaria reale (niente AdSense), nessuno sponsor vero, nessuna spesa, nessun tracciamento esterno. Per sponsor veri servono contratti, privacy/consenso veri e approvazione di Gianmarco con costi prima.

## Grafiche per sport
Selezione ed eventi hanno sfondi originali CSS leggeri dedicati a ogni sport (campo, parquet, rete, terra, vetro padel, spiaggia, pista, strada), senza immagini esterne o asset coperti da copyright. Testo con velo scuro per leggibilità mobile.

## Aggiornamento premium + calendario prenotazioni (2026-12-18)
- Restyling premium professionale, responsive smartphone/tablet/desktop, funzioni esistenti mantenute: selezione sport prima, eventi/partecipa, punteggio, sponsor.
- Calendario prenotazioni giornaliero/settimanale/mensile, fasce orarie, conferma, modifica/cancellazione, Le mie prenotazioni future/storico.
- Admin demo disponibilità: giorni/orari apertura, durata fascia, blocco date/fasce, tutte le prenotazioni.
- Anti doppia prenotazione demo transazionale in localStorage: rilettura dati prima del salvataggio e blocco sovrapposizioni stesso campo. Non è ancora database condiviso tra telefoni: backend vero Firebase/server da approvare con costi prima.

## Anteprima nuovi stili (2026-12-18)
Pagina `stili.html` con 3 varianti premium da provare sulla stessa app: Nero Premium (`?style=nero`), Bianco Minimal (`?style=chiaro`), Blu Notte (`?style=blu`). Selettore stile anche in alto nell'app; la scelta resta salvata in quel browser, `?style=attuale` torna allo stile corrente. Cambia solo l'aspetto, nessuna funzione modificata.

## Stile predefinito 01 Nero Oro (2026-12-18)
Scelto da Gianmarco lo stile **01 nero oro lusso editoriale** come predefinito (`?style=oro`): fondo nero, accenti oro, titoli serif editoriali, grande carta sport editoriale e lista verticale con miniature circolari, divisori e bordi oro come nel mockup 01. Le altre varianti restano selezionabili dal menu Stile in alto. Funzioni invariate: selezione sport prima, pagina eventi/Partecipa, calendario prenotazioni, punteggio e sponsor.
