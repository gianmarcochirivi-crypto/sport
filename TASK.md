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
