# Specifiche — Sport

## Obiettivo
App semplice per organizzare partite di tutti gli sport, pensata per essere usata da telefono.

## Ruoli
- **Organizzatore**: crea la partita, decide il numero massimo di persone, accetta o rifiuta le richieste, rimuove un accettato liberando il posto.
- **Partecipante**: cerca una partita, invia richiesta con la propria disponibilità, aspetta l'accettazione.

## Creazione partita
Campi obbligatori: nome organizzatore, sport (elenco + altro sport libero), titolo, luogo, quando, numero massimo persone (2–100).
Quando, due modi:
1. **Data e ora fisse**.
2. **Disponibilità giornaliera**: giorno + fascia (mattina/pomeriggio/sera/tutto il giorno/da concordare), orario esatto da concordare.
Facoltativi: livello, note.

## Richiesta di partecipazione
Campi obbligatori: nome, disponibilità:
1. **Oraria**: dalle–alle, con dalle prima delle alle.
2. **Giornaliera**: giorno + fascia.
Facoltativo: messaggio all'organizzatore.
Regole:
- Una sola richiesta attiva per nome nella stessa partita.
- La richiesta nasce **in attesa**; non si entra automaticamente.
- Se i posti accettati hanno raggiunto il massimo, la richiesta nasce in **lista d'attesa**.

## Accettazione
- Solo l'organizzatore accetta/rifiuta dal pannello organizzatore.
- Non si può accettare oltre il numero massimo.
- Rimuovere un accettato libera un posto; l'organizzatore può poi accettare dalla lista d'attesa (nessuna promozione automatica senza sua scelta).

## Visualizzazione
- **Selezione per sport**: schermata/sezione di scelta sport con conteggi (partite, posti liberi, richieste in attesa); partite e pannello organizzatore mostrano solo lo sport scelto, non tutto insieme.
- Dentro lo sport scelto: ricerca testo e filtro zona.
- Per ogni partita: sport, titolo, luogo, quando, organizzatore, livello, note, accettati/massimo, posti rimasti, lista d'attesa, nomi accettati con disponibilità.

## Dati e limiti demo
- Solo dati di prova in `localStorage`; pulsante ripristina esempi con conferma.
- Nessun login/password/server/notifiche/pagamenti. Uso vero = fase successiva con approvazione e costi dichiarati.

## Zone e centri sportivi
- Ogni partita ha una **zona** obbligatoria e può indicare un **centro sportivo**.
- Centri demo con sport praticabili, zona e indirizzo di prova; nella creazione, i centri adatti allo sport scelto sono consigliati per primi.
- Ricerca/filtri: selezione sport, poi testo e zona dentro lo sport; ordinamento facoltativo per distanza dalla zona dell'utente.
- Distanza demo: calcolo indicativo tra coordinate approssimative delle zone, senza API key, senza geolocalizzazione e senza spese. Non promettere tempi di percorrenza.
- Google Maps: apertura tramite link pubblico `google.com/maps/search/?api=1&query=...`, nessuna chiave API nel codice.

## Preparazione Google Maps API (solo se approvata)
Da valutare solo con sì di Gianmarco dopo costi aggiornati verificati sui listini Google:
- Places API per cercare centri sportivi reali e autocompletamento indirizzi.
- Geocoding per coordinate precise; Routes/Distance Matrix per distanza e tempo reali.
- Servono account Google Cloud, fatturazione attiva, chiave API limitata al dominio, quote e avvisi di spesa.
- Alternative senza spese: link Maps pubblico (già usato), elenco centri curato a mano, OpenStreetMap.

## Demo 2026-12-18
- Sport scelto in alto prima di tutto; partite/richieste divise per sport.
- Ospite guarda; utente demo loggato crea/chiede; organizzatore gestisce solo proprie partite, decide massimo e accetta/rifiuta, nessun automatismo dal punteggio.
- Punteggio: solo organizzatore, dopo giocata, presenza + affidabilità/puntualità/comportamento/livello 1-5; media con numero valutazioni e avviso poche partite.
- Notifiche solo in-app demo; moderazione base segnala/blocca; quota solo promemoria pagato/non pagato.

- Prima della selezione sport non mostrare disponibilità/partite/richieste né creazione evento. Scegliendo uno sport si apre la pagina/vista degli eventi già creati di quello sport, per vedere e partecipare, non la creazione. La creazione è separata con pulsante secondario; pulsanti per tornare agli eventi e alla selezione sport.

## Pubblicità/sponsor demo
- Slot: home selezione sport, pagina eventi dello sport scelto, centri sponsorizzati.
- Sponsor locali demo con nome, testo, link, sport (o Tutti), zona (o Tutte), slot, attivo/disattivo, click locali.
- Targeting sport/zona solo con consenso demo accettato; rifiuto/nessuna scelta = solo sponsor generici.
- Centri sponsorizzati sempre etichettati «Centro sponsorizzato», mai presentati come consigliati neutrali.
- Admin demo solo moderatore: aggiunge sponsor, attiva/disattiva, azzera click, elimina. Validazione nome/testo/link https.
- Click contati solo in localStorage; nessun AdSense/rete reale/tracciamento/spesa. Sponsor veri = fase successiva con contratti, informativa privacy, consenso vero e costi approvati.

## Grafiche per sport
Ogni sport ha tema grafico originale CSS nella scheda di selezione e nell'intestazione eventi; sport personalizzati usano tema generico. Nessun asset esterno/copyright, leggibilità prioritaria su mobile.

## Calendario prenotazioni e restyling premium
Analisi: app statica HTML/CSS/JS, localStorage, login demo, nessuna dipendenza. Integrazione senza ricostruzione.
Prenotazioni per centro/campo dello sport selezionato, viste giorno/settimana/mese, disponibilità da regole admin, notifiche in-app conferma/modifica/cancellazione/promemoria 24h.
Residuo backend: per anti-doppia reale tra dispositivi serve database condiviso con transazioni (Firebase Firestore consigliato gratuito Spark da verificare/approvare, regole sicurezza, login vero, privacy). Nessuna attivazione/spesa fatta.
