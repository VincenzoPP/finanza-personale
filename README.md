# Finanza personale

Web app per iPhone per segnare spese ed entrate al volo e vedere il report mensile e annuale per categoria.

- **Indirizzo:** https://vincenzopp.github.io/finanza-personale/
- **Funziona offline:** dopo la prima apertura con la connessione, l'app resta sul telefono.
- **I dati restano sull'iPhone:** in questo repository c'è solo il codice dell'app, nessun movimento.

## Installazione su iPhone

1. Apri l'indirizzo in Safari, con la connessione attiva.
2. Tocca i tre puntini accanto all'indirizzo, poi Condividi e «Aggiungi alla schermata Home».
3. Lascia attiva l'opzione per aprirla come web app e usala sempre dall'icona.

## Backup

In Impostazioni: «Salva un backup» crea un file JSON da tenere in iCloud Drive; «Ripristina da un backup» lo ricarica senza duplicare i movimenti già presenti.

## File

- `index.html`: l'app
- `sw.js`: tiene l'app nel telefono per l'uso offline
- `manifest.webmanifest` e `icon-*.png`: nome e icona sulla schermata Home
- `xlsx.mini.min.js`: [SheetJS](https://sheetjs.com) 0.18.5 (Apache 2.0), per l'export in Excel
