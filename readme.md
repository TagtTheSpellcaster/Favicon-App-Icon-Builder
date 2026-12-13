# Favicon & App Icon Builder

![Version](https://img.shields.io/badge/version-1.0.6-blue.svg)
![License](https://img.shields.io/badge/license-GPL--3.0-green.svg)

Applicazione web single-page completamente autonoma (zero dipendenze esterne) per la generazione locale di asset grafici per il web e Progressive Web App (PWA). Converte qualsiasi immagine raster o vettoriale nei formati standard richiesti dai browser moderni, impacchettando i file in un archivio ZIP pronto per il deploy.

## Funzionalita principali

* **Zero dipendenze esterne**: fogli di stile CSS inline, encoder binario ICO e encoder ZIP (metodo STORE con CRC-32) scritti interamente in JavaScript nativo.

* **Acquisizione flessibile**: caricamento tramite finestra di selezione file, trascinamento diretto (Drag & Drop) o incolla immediata dagli appunti di sistema (`Ctrl+V` / `Cmd+V` e pulsante dedicato).

* **Avvio pulito e anteprime 1:1 reali**: nessuna immagine precaricata all'apertura; riquadri di anteprima calibrati al pixel fisico (`window.devicePixelRatio`) con margine interno predefinito a `0%` (regolabile da `0%` a `25%`).

* **Formati in ingresso supportati**: PNG, JPEG, WebP, SVG, GIF e BMP.

* **Adattamento e composizione**:

  * Modalita **Adatta (Contain)** con regolazione percentuale del margine interno (`0%` - `25%`).

  * Modalita **Riempi (Cover)** con ritaglio centrato automatico.

  * Gestione dello sfondo trasparente o riempimento con colore esadecimale personalizzato.

* **Generazione binaria ICO multi-risoluzione**: costruzione diretta in memoria tramite `ArrayBuffer` e `DataView` di un file `favicon.ico` conforme alle specifiche `ICONDIR` contenente i tre flussi `16x16`, `32x32` e `48x48` pixel.

* **Esportazione unificata**: creazione client-side dell'archivio `favicon-pack.zip` senza alcun invio di dati a server esterni.

* **Codice di integrazione**: generazione dello snippet HTML da inserire nella sezione `<head>` del documento principale.

## File generati nell'archivio ZIP

| Nome file | Formato | Dimensioni | Utilizzo |
| ----- | ----- | ----- | ----- |
| `icon-512.png` | PNG 32-bit | 512x512 px | Manifest PWA, splash screen e icone ad alta densita |
| `icon-192.png` | PNG 32-bit | 192x192 px | Manifest PWA, dispositivi Android e Apple Touch Icon |
| `favicon.ico` | ICO multi-entry | 16x16 px, 32x32 px, 48x48 px | Schede del browser, segnalibri, collegamenti desktop e compatibilita legacy |

## Utilizzo

1. Aprire il file `index.html` in un qualsiasi browser moderno.
2. Trascinare un'immagine nell'area dedicata, selezionarla dal disco oppure incollarla direttamente con `Ctrl+V` / `Cmd+V`.
3. Regolare le opzioni di proporzione, margine interno e sfondo verificando la resa nelle anteprime 1:1.
4. Premere **Scarica favicon-pack.zip** per ottenere i tre file oppure scaricare i singoli asset separatamente.
5. Copiare il codice HTML fornito e incollarlo nel tag `<head>` della propria applicazione web:

```html
<link rel="icon" href="/favicon.ico" sizes="16x16 32x32 48x48">
<link rel="icon" type="image/png" sizes="192x192" href="/icon-192.png">
<link rel="apple-touch-icon" sizes="192x192" href="/icon-192.png">
<link rel="icon" type="image/png" sizes="512x512" href="/icon-512.png">
```

## Licenza

Questo progetto e distribuito sotto i termini della **GNU General Public License v3.0 (GPL-3.0)**. E possibile ridistribuire e/o modificare il software secondo le condizioni della licenza GPL-3.0 pubblicata dalla Free Software Foundation.

Officina degli Enigmi
Copyright © 2026 by Alessandro Valli