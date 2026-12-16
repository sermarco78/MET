# MET Allenamento

App di allenamento in un unico file HTML, offline e senza dipendenze: schede a blocchi → set → esercizi, libreria esercizi con link video, timer per ripetizioni, pause e plank con suoni, misure del corpo e obiettivi.

I dati restano nel browser del dispositivo (localStorage). Esporta ogni tanto un backup da **Dati**.

## Pubblicazione su GitHub Pages
1. Carica tutti i file di questa cartella nella radice del repository (compreso `.nojekyll`).
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.
3. Apri `https://<utente>.github.io/<repo>/`.

## Su iPhone
Apri il link in Safari → Condividi → **Aggiungi alla schermata Home**. Funziona anche senza rete.

## Aggiornare l'app
Dopo aver modificato `index.html`, cambia il numero di versione in `sw.js` (`met-allenamento-v1` → `v2`), così i dispositivi scaricano la nuova versione.

## File
- `index.html` – l'app
- `manifest.webmanifest`, `sw.js` – installazione e uso offline
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` – icone
- `.nojekyll` – disattiva Jekyll su Pages
