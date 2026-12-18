# TASK — Sport

Unico file di comando per le AI che lavorano su questo progetto.
Leggere prima `README.md` e `SPECIFICHE.md`. Il prodotto funzionante sta in questa repository (`index.html`, GitHub Pages):
https://gianmarcochirivi-crypto.github.io/sport/

## Regole per le altre AI
- Modifiche proposte tramite branch separato e pull request in bozza; approva Gianmarco. Non modificare direttamente `main` senza suo sì esplicito.
- Solo dati di prova. Mai dati reali di persone, mai numeri di telefono veri negli esempi.
- Nessuna spesa, account, server, API a pagamento o attivazione esterna senza approvazione di Gianmarco con costi dichiarati prima.
- Prima di consegnare: provare il percorso completo (crea partita → richiesta oraria e giornaliera → accetta/rifiuta → partita piena/lista d'attesa → libera posto) e riferire prove eseguite, non eseguite e residui.
- Rispettare le specifiche alla lettera: organizzatore decide numero massimo e accetta le richieste; nessuno entra automaticamente.

## Stato
- 2026-12-18: prima versione demo su main (localStorage, senza login/server), creata su richiesta di Gianmarco.

## Prossime lavorazioni possibili (da approvare, non eseguire)
1. Login vero organizzatore/partecipante e dati condivisi tra dispositivi (server/database: costi prima).
2. Notifiche all'organizzatore per nuove richieste e al partecipante per accettazione/rifiuto.
3. Mappa/luogo, chat partita, squadre/ruoli in campo, quota campo e pagamenti.
4. Calendario personale e promemoria partita.
- 2026-12-18: selezione per sport con conteggi; partite e richieste organizzatore divise per sport scelto, non tutte sulla stessa pagina.
- 2026-12-18: aggiunte zone, centri sportivi demo per sport, filtro/ordinamento distanza indicativa e apertura Google Maps senza API key/spese. API Maps reali solo dopo approvazione con costi verificati.

- Limite attuale: dati solo nel browser di ciascun telefono (localStorage), senza login/server. Le partite create da una persona non si vedono sul telefono di un'altra e le richieste non arrivano all'organizzatore su altro dispositivo. Il link va bene per provare l'interfaccia, non ancora per organizzare partite vere tra telefoni diversi.

## Proposte consigliate — verifica 2026-12-18 (DA APPROVARE, NON ESEGUIRE)
Stato: proposte consigliate da Muse, come per «Gestione AI azienda». **Non sono approvate e non vanno eseguite** finché Gianmarco non le approva una per una o in blocco. Limiti invariati: nessuna spesa/attivazione (server, Firebase, Supabase, API Maps, numeri, pagamenti) senza suo sì esplicito dopo costi di avvio/mantenimento dichiarati; solo dati di prova finché non c'è login vero e privacy a posto.

Principio: **l'organizzatore decide e accetta; il partecipante chiede e dichiara disponibilità; nessuno entra automaticamente.** Oggi non ci sono utenti veri: chiunque apre la pagina può fare tutto e i dati restano sul suo telefono.

### Ruoli consigliati
| Area | Organizzatore | Partecipante | Ospite (senza login) |
|---|---|---|---|
| Vede partite per sport/zona | Sì | Sì | Sì, solo pubbliche |
| Crea partita, numero massimo | Sì | Solo se diventa organizzatore | No |
| Accetta/rifiuta richieste, lista attesa | Sì, solo proprie partite | No | No |
| Invia richiesta con disponibilità oraria/giornaliera | Sì | Sì | No |
| Vede nomi/telefoni accettati | Sì, solo propria partita | Solo se accettato e se organizzatore lo consente | No |
| Modifica/annulla partita | Sì, con avviso agli accettati | No | No |
| Lascia partita / cancella richiesta | Vede | Sì | No |
| Segnala utente/partita, blocca | Sì | Sì | No |
| Pagamenti quota campo | Decide quota, vede chi ha pagato | Paga la propria quota | No |

### Priorità 0 — prima di usarla tra telefoni veri
1. **Dati condivisi tra dispositivi.** Confronto da verificare sui listini attuali prima della scelta:
   - **Firebase Spark (gratuito):** senza carta, database/Auth pronti, nessuna pausa per inattività; limiti gratuiti da verificare, contraente/privacy Google da dichiarare.
   - **Supabase Free:** database Postgres/Auth pronti in Europa; progetto gratuito può andare in pausa dopo circa una settimana di inattività, da verificare.
   - **Server piccolo Europa:** controllo totale, costo e manutenzione mensile a carico di Gianmarco.
   Nessun account/attivazione finché Gianmarco non sceglie dopo i costi.
2. **Login vero:** registrazione corta nome/email/password o accesso sicuro, un utente per persona, recupero password, uscita. Password mai salvate in chiaro e mai nel browser in localStorage.
   - Variante solo demo, se approvata separatamente: registrazione/login dimostrativi in localStorage con avviso chiaro «Versione di prova, le password non sono protette. Non usare password vere», nome precompilato nelle richieste, pagina «Le mie partite», pannello organizzatore solo proprie partite. Non è sicurezza vera.
3. **Permessi lato server:** richieste, telefoni e dati personali non devono arrivare al browser di chi non è organizzatore o accettato. Nascondere pulsanti non basta.
4. **Sicurezza/privacy:** informativa privacy, consenso, cancellazione account/dati, esportazione dati, telefono visibile solo agli accettati, niente dati reali negli esempi/repository pubblica, protezione da spam/abusi (limiti richieste, verifica email).
5. **Stati controllati:** Partita Bozza→Pubblicata→Piena→Confermata→Giocata/Annullata; Richiesta In attesa→Accettata/Rifiutata/Lista attesa→Ritirata. Annullamento/modifica orario-luogo avvisa accettati e lista attesa.

### Priorità 1 — flusso reale
6. **Notifiche:** nuova richiesta all'organizzatore, accettazione/rifiuto/lista attesa al partecipante, promemoria partita, annullamento/cambio luogo. Canale da scegliere con costi: notifiche web/app, email, WhatsApp solo con API ufficiali e approvazione costi.
7. **Google Maps vera:** centri sportivi reali per sport/zona con Places, geocoding indirizzo, distanza/tempo viaggio con Routes, mappa incorporata. Serve API key protetta, fatturazione Google e costi verificati prima; finché non approvata restano link Maps pubblici senza spese.
8. **Le mie partite e calendario:** partite create, richieste inviate con stato, aggiungi a calendario, promemoria, storico partite giocate.
9. **Squadre e ruoli in campo:** formazione, ruoli/posizioni per sport, livello dichiarato, sostituzioni dalla lista attesa con conferma organizzatore.
10. **Chat partita:** solo accettati, regole/moderazione, niente numeri esposti se non serve.

### Priorità 2 — soldi, fiducia, qualità
11. **Quota campo e pagamenti:** quota a persona, chi ha pagato, rimborsi se partita annullata, pagamenti online solo con servizio approvato e costi/commissioni dichiarati prima. Mai gestire carte direttamente nell'app.
12. **Moderazione e reputazione:** segnalazioni, blocco utenti, organizzatore può escludere, storico presenze/no-show, recensioni solo dopo partita giocata.
13. **Prove reali:** prova con amici su telefoni diversi (organizzatore crea, partecipante chiede da altro telefono, organizzatore accetta, notifiche, annullamento), non solo simulazioni. Annotare dove si bloccano.
14. **Accessibilità/semplicità:** testi grandi, pochi passaggi, guida «cosa faccio adesso?» per organizzatore e partecipante.

### Ordine intervento consigliato
1 Scegliere dati condivisi/login (Firebase/Supabase/server, costi prima) → 2 login vero e permessi server → 3 privacy/sicurezza/stati → 4 notifiche → 5 Maps vera centri sportivi → 6 Le mie partite/calendario/squadre → 7 pagamenti quota → 8 moderazione/reputazione → 9 prova vera tra telefoni diversi e rifiniture.

Residui noti: dati solo nel browser, nessun login, richieste non condivise tra dispositivi, centri sportivi demo, distanze indicative, nessuna notifica, nessun pagamento/moderazione.

### Sistema punteggio organizzatori (proposta da approvare, non implementare)
Obiettivo: aiutare l'organizzatore a decidere chi accettare e ridurre no-show/comportamenti scorretti, senza trasformarlo in una classifica punitiva pubblica.

- **Chi valuta:** solo l'organizzatore della partita, dopo la partita giocata, solo partecipanti accettati/presenti o assenti senza preavviso. Una valutazione per partecipante per partita, modificabile entro 48 ore con motivo.
- **Criteri separati, scala 1-5:** presenza/affidabilità, puntualità, comportamento/correttezza, livello sportivo rispetto a quello dichiarato. Il livello serve a equilibrare squadre/partite, non è un giudizio morale e va mostrato separato.
- **Fatti prima dei voti:** presente, assente con preavviso, assente senza preavviso (no-show), arrivato in ritardo, quota pagata/non pagata se prevista. I fatti pesano più delle opinioni.
- **Media e storico:** media per criterio, numero valutazioni, ultime partite, percentuale presenze/no-show. Con poche valutazioni mostrare «poche partite, dato non affidabile» invece di una media secca. Valutazioni vecchie pesano meno nel tempo.
- **Visibilità:** partecipante vede le proprie medie e può contestare fatti errati; organizzatore vede punteggio/storico quando riceve una richiesta; altri partecipanti vedono solo livello e affidabilità sintetica se Gianmarco approva, mai commenti privati/telefoni. Commenti liberi solo privati all'organizzatore/moderazione, con filtro insulti.
- **Anti-abuso:** niente valutazioni a chi non era accettato, niente auto-valutazione, un voto per partita, controllo account duplicati, segnalazione valutazioni vendicative, moderazione e annullamento voti abusivi, niente scambio voti tra organizzatori senza partita reale verificata.
- **Conseguenze su accettazione:** punteggio aiuta l'organizzatore ma non accetta/rifiuta automaticamente: resta lui a decidere numero massimo e richieste. Possibili soglie approvate da Gianmarco: avviso «2 no-show recenti», priorità lista attesa a chi è affidabile, richiesta conferma extra, esclusione temporanea solo dopo fatti ripetuti e possibilità di replica.
- **Recensioni organizzatore:** anche partecipanti possono valutare organizzazione, puntualità, luogo/campo e correttezza, con stesse regole anti-abuso e visibilità sintetica.
- **Privacy:** punteggi sono dati personali: informativa, consenso, cancellazione account, esportazione, conservazione limitata, niente punteggi reali in repository pubblica/esempi.

## Incarico approvato a Muse — 2026-12-18
Gianmarco ha approvato di avviare le modifiche dimostrative che non comportano spese o servizi esterni. Muse implementi il seguente primo blocco in `index.html`, usando solo dati fittizi:
1. Registrazione e login esclusivamente dimostrativi in `localStorage`, con avviso evidente che non è sicurezza reale e divieto di usare password vere.
2. Precompilazione del nome partecipante nelle richieste e pagina «Le mie partite» con partite create e richieste inviate e relativo stato.
3. Pannello organizzatore limitato alle partite create dall'utente demo corrente; solo l'organizzatore decide accettazione/rifiuto e gestione della lista d'attesa. Nessuna entrata automatica.

Usare un branch separato e draft PR secondo le regole sopra, verificare i flussi con test e dati di prova, e descrivere chiaramente i limiti del login demo. Non implementare né attivare database/server, notifiche esterne, API Maps, chat, pagamenti online o punteggi/reputazione. Prima di procedere con tali funzionalità, presentare a Gianmarco opzioni e costi aggiornati e attendere la sua scelta esplicita. Non avviare servizi o automazioni pianificate.

## Eseguito su main — 2026-12-18 (sì esplicito Gianmarco: effettuare tutte le modifiche demo)
Fattibili senza server/spese/login vero/Firebase e implementate in index.html: selezione sport in alto; registrazione/login/logout demo localStorage con avviso password non protette; ruoli/permessi demo ospite/partecipante/organizzatore/moderatore; nome precompilato; Le mie partite create/richieste con stato, cancella/lascia, calendario .ics; pannello organizzatore solo proprie partite; stati bozza/pubblicata/annullata/giocata/riapri; notifiche in-app; punteggio organizzatori presenza+4 criteri 1-5 e valutazione organizzatore; segnalazioni/blocchi/moderazione demo; chat partita demo solo accettati; squadre/ruoli; quota campo promemoria pagato; esporta/cancella account demo; guida cosa faccio adesso.
Residui server (da approvare con costi prima): dati condivisi tra telefoni, login vero/permessi server/privacy, notifiche push/email/WhatsApp, Google Maps API vera, pagamenti online, anti-abuso reale. Non attivare senza sì esplicito.

- 2026-12-18: ordine schermata corretto su richiesta Gianmarco: sport prima di tutto/sopra creazione evento; sezioni partite/disponibilità/richieste nascoste prima della scelta e aperte solo per lo sport selezionato.
- 2026-12-18: selezione sport apre pagina/vista eventi già creati di quello sport per vedere/partecipare, non la creazione; creazione separata con pulsante secondario, con ritorno a eventi e a selezione sport.
- 2026-12-18: sistema pubblicità/sponsor demo implementato su main su richiesta Gianmarco: slot home/eventi, sponsor locali per sport/zona con consenso placeholder, centri sponsorizzati etichettati, click locali, admin demo moderatore aggiungi/attiva/disattiva. Nessun AdSense/rete reale/spesa. Sponsor veri, contratti centri, privacy/consenso veri e pagamenti sponsor restano da approvare con costi prima.

## Eseguito 2026-12-18 — grafiche per sport
Sfondi CSS originali dedicati nella selezione e negli eventi, prova jsdom temi/header. Residuo demo localStorage invariato.

## Eseguito 2026-12-18 — Premium + calendario prenotazioni
Restyling premium e calendario completo demo integrati su main, prove jsdom 18/18.
DA APPROVARE, NON ESEGUIRE senza sì e costi: Firebase/login vero/database condiviso, notifiche push/email/WhatsApp, pagamenti, Maps API.
