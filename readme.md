# Favicon & App Icon Builder

![Version](https://img.shields.io/badge/version-1.0-blue.svg)
![License](https://img.shields.io/badge/license-GPL--3.0-green.svg)
![Client-Side](https://img.shields.io/badge/architecture-client--side-lightgrey.svg)

Applicazione web single-page per la generazione locale di asset grafici per il web e Progressive Web App (PWA). Converte qualsiasi immagine raster o vettoriale nei formati standard richiesti dai browser moderni, impacchettando i file in un archivio ZIP pronto per il deploy.

## Funzionalita principali

- **Acquisizione flessibile**: caricamento tramite finestra di selezione file, trascinamento diretto (Drag & Drop) o incolla immediata dagli appunti di sistema (`Ctrl+V` / `Cmd+V`).
- **Formati in ingresso supportati**: PNG, JPEG, WebP, SVG, GIF e BMP.
- **Adattamento e composizione**:
  - Modalita **Adatta (Contain)** con regolazione percentuale del margine interno.
  - Modalita **Riempi (Cover)** con ritaglio centrato automatico.
  - Gestione dello sfondo trasparente o riempimento con colore esadecimale personalizzato.
- **Generazione binaria ICO multi-risoluzione**: costruzione diretta in memoria tramite `ArrayBuffer` e `DataView` di un file `favicon.ico` conforme alle specifiche `ICONDIR` contenente entrambi i flussi `16x16` e `32x32` pixel.
- **Esportazione unificata**: creazione client-side dell'archivio `favicon-pack.zip` tramite JSZip senza alcun invio di dati a server esterni.
- **Codice di integrazione**: generazione dello snippet HTML da inserire nella sezione `<head>` del documento principale.

## File generati nell'archivio ZIP

| Nome file | Formato | Dimensioni | Utilizzo |
| :--- | :--- | :--- | :--- |
| `icon-512.png` | PNG 32-bit | 512x512 px | Manifest PWA, splash screen e icone ad alta densita |
| `icon-192.png` | PNG 32-bit | 192x192 px | Manifest PWA, dispositivi Android e Apple Touch Icon |
| `favicon.ico` | ICO multi-entry | 16x16 px, 32x32 px | Schede del browser, segnalibri e compatibilita legacy |

## Utilizzo

1. Aprire il file `index.html` in un qualsiasi browser moderno.
2. Trascinare un'immagine nell'area dedicata, selezionarla dal disco oppure incollarla direttamente con `Ctrl+V`.
3. Regolare le opzioni di proporzione, margine interno e sfondo verificando la resa nelle anteprime (incluso lo zoom pixel-perfect per `16x16` e `32x32`).
4. Premere **Scarica favicon-pack.zip** per ottenere i tre file oppure scaricare i singoli asset separatamente.
5. Copiare il codice HTML fornito e incollarlo nel tag `<head>` della propria applicazione web:

```html
<link rel="icon" href="/favicon.ico" sizes="32x32">
<link rel="icon" type="image/png" sizes="192x192" href="/icon-192.png">
<link rel="apple-touch-icon" sizes="192x192" href="/icon-192.png">
<link rel="icon" type="image/png" sizes="512x512" href="/icon-512.png">
```

## Tecnologie utilizzate

- HTML5 Canvas API (`imageSmoothingQuality: 'high'`)
- JavaScript ES6+ (`DataView`, `ArrayBuffer`, `Blob`, Clipboard API)
- Tailwind CSS (via CDN)
- JSZip 3.10.1 (via CDN)

## Licenza

Questo progetto e distribuito sotto i termini della **GNU General Public License v3.0 (GPL-3.0)**. E possibile ridistribuire e/o modificare il software secondo le condizioni della licenza GPL-3.0 pubblicata dalla Free Software Foundation.

---

Officina degli Enigmi
Copyright © 2026 by Alessandro Valli