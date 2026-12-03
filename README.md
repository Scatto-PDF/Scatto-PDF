# Scatto-PDF

Web app (un solo file `index.html`) per scansionare documenti dal telefono ed esportarli in PDF.

## Funzioni
- **Scatta** con la fotocamera posteriore, oppure importa da **Galleria** o **File** (immagini e PDF).
- **Rilevamento bordi automatico** del foglio all'import, con correzione prospettiva.
- Ritaglio manuale con 4 angoli, rotazione 90°.
- Filtri: Originale, Migliora, Grigi, Bianco e nero (soglia adattiva), luminosità e contrasto.
- Riordino ed eliminazione pagine (con Annulla).
- Esporta PDF: A4, Lettera o dimensione immagine; qualità alta/media/bassa.
- Le pagine restano salvate nel browser (IndexedDB) finché non le svuoti.

Tutto gira nel browser: nessun dato esce dal telefono.

## Uso
Apri `index.html` in un browser moderno, oppure pubblicalo con GitHub Pages
(Settings → Pages → Branch `main`, cartella `/`).

## Librerie (caricate da cdnjs solo quando servono)
- [jsPDF 2.5.1](https://github.com/parallax/jsPDF) — creazione PDF
- [pdf.js 3.11.174](https://github.com/mozilla/pdf.js) — import PDF

## Installare sul telefono
Apri il link di GitHub Pages:
- **Android (Chrome)**: menu ⋮ → *Installa app* / *Aggiungi a schermata Home*.
- **iPhone (Safari)**: Condividi → *Aggiungi alla schermata Home*.

Funziona anche offline dopo la prima apertura.
