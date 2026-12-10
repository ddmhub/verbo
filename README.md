# Verbo

Web app per verbali di sopralluogo: foto con didascalia, note, esportazione PDF (A4 orizzontale) e backup .zip.

- Indirizzo: https://ddmhub.github.io/verbo/
- I dati (sopralluoghi e foto) restano solo nel browser del dispositivo: non vengono mai caricati qui.
- Funziona offline e si può installare sulla schermata Home.

## Aggiornare l'app
1. Modificare `index.html` e la costante `VER` (es. `V1.4`).
2. In `sw.js` cambiare `CACHE` con la stessa versione (es. `verbo-V1.4`).
3. Caricare i file: il telefono riceve l'aggiornamento alla riapertura successiva.
