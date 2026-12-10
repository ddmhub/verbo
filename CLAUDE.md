# Verbo – note di progetto (per Claude)

Versione corrente: **V1.3** (10/12/2026)
Indirizzo: https://ddmhub.github.io/verbo/ — repository ddmhub/verbo (pubblico)

## Cos'è
Web app spartana per verbali di sopralluogo, usata soprattutto su telefono Android
(Firefox o Chrome), installabile e funzionante offline. Dati solo nel browser del
dispositivo (IndexedDB), nessun server. L'utente è un architetto e non programma:
spiegare in modo semplice, risposte sintetiche.

## Regole per ogni modifica
1. Aumentare la versione: costante `VER` in index.html (formato `V1.4`, mai `V.1.4`)
   e `CACHE` in sw.js con la stessa versione (`verbo-V1.4`), altrimenti il telefono
   non riceve l'aggiornamento. Se si aggiungono file, inserirli in `FILES` di sw.js.
2. Provare l'app (anche offline: PDF e backup) prima di caricare.
3. Aggiornare questo file (versione, funzioni, storico).
4. Fare commit e push su `main`: GitHub Pages pubblica da `main`, cartella root.
5. Non cambiare l'indirizzo né il nome dell'account: cambierebbe l'archivio del browser
   e l'app risulterebbe vuota (recuperabile solo dal backup).

## Struttura
- `index.html` – tutta l'app (HTML, CSS, JS in un file)
- `lib/` – jsPDF 2.5.1, JSZip 3.10.1 (inclusi, niente CDN)
- `fonts/` – Barlow 400/500/600, Barlow Condensed 500/600 (woff2, latin)
- `icons/` – icona "3b": mirino bianco, V arancio e due righe di note, fondo blu
  (normale, maskable, favicon, svg)
- `manifest.webmanifest`, `sw.js` – installazione e offline

## Funzioni
- Home: titolo "Verbo"; elenco sopralluoghi con caselle di selezione; sotto ogni voce:
  data · n. foto · MB. Barra in basso: cestino | PDF | + arancione.
  In alto: info (guida, spazio occupato totale, versione) e ingranaggio (impostazioni).
- Sopralluoghi vuoti (senza titolo, foto e note) eliminati da soli tornando all'elenco.
- Sopralluogo: titolo (via), data, "Aggiungi foto" (fotocamera o file), campo "Note".
  Salvataggio automatico. Tocco su foto: didascalia, sposta su/giù, elimina.
  Avviso rosso se la didascalia è troppo lunga per il PDF (anche sulla scheda foto).
- Menu ⋮: Esporta PDF, Carica su MEGA (apre il link richiesta file), Duplica, Elimina.
- Impostazioni: link MEGA; Backup (.zip) e Ripristino.
- Backup: zip con `dati.json` + foto JPG in cartelle per sopralluogo; contiene codici
  di sopralluoghi e foto. Ripristino = AGGIUNGI, mai sostituire: identico (stesso codice e
  stesso contenuto, compresi codici foto) → saltato; titolo già esistente →
  "Titolo (2 import)", "(3 import)"...; ripristina il link MEGA se vuoto.
- Tasto indietro Android chiude la finestra aperta. Foto ridotte a 1600 px JPEG.

## PDF (non cambiare senza richiesta esplicita)
- A4 orizzontale, bianco e nero, Helvetica, una cornice a 0,5 cm dal bordo.
- Intestazione: titolo (troncato con "…") | data | pagina (es. 2/5).
- 2 foto per pagina, intere e centrate; sotto, riquadro "Foto N" + didascalia
  (riquadro fisso: oltre 4 righe testo più piccolo, oltre ~5 tagliato con "…").
- Ultima pagina: "Note" su tutta la larghezza ("Note (segue)" se continua),
  in fondo campi vuoti "Data" e "Firma" solo sull'ultima pagina.
- Nome file: Sopralluogo_AA.MM.GG_Titolo.pdf

## Grafica
Blu #37718E, arancio #F27731; font Barlow / Barlow Condensed.

## Da NON aggiungere (scelta dell'utente: app spartana)
Ricerca, cartelle, modifica foto, sincronizzazione online.

## Idee rimandate
- Dettatura con pulsante microfono: solo con l'APK. Per ora si usa il microfono della tastiera.
- APK Android con Capacitor (fase successiva): stesso codice, salvataggio PDF in una
  cartella del telefono. Archivio separato: i dati si spostano col backup.

## Storico versioni
- V1.1–V1.2 (artefatto Claude): backup zip, MB, pulizia vuoti, avviso didascalie,
  nome "Verbo", "Note" al posto di "Note aggiuntive", versione in Info.
- V1.3: pubblicazione su GitHub Pages; offline, installabile, librerie e font inclusi;
  PDF e backup scaricati direttamente nei Download.
