# Roadmap Sessione Invernale 2026/27

App di organizzazione dello studio (un solo file, `index.html`), pubblicata con GitHub Pages.

## Pubblicazione (una volta sola)

1. Crea un repository su GitHub (es. `roadmap-sessione`). Può essere pubblico o privato, ma con un account gratuito Pages funziona solo sui repo pubblici.
2. Carica `index.html`, questo `README.md` e la **cartella `lezioni/`** nella radice del repository (da PC: trascina la cartella intera nella pagina "Upload files", GitHub conserva la struttura).
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**
4. Dopo 1–2 minuti l'app è online su `https://<tuo-utente>.github.io/roadmap-sessione/`.
   Su telefono e tablet aprila e usa "Aggiungi a schermata Home".

Quando aggiorni `index.html` su GitHub, tutti i dispositivi ricevono la nuova versione alla prossima apertura (GitHub può impiegare fino a ~10 minuti a propagarla).

## Sincronizzare i progressi tra i dispositivi

Il codice è su GitHub, ma i tuoi dati (spunte, giorni esclusi, tema, voti...) vengono salvati nel browser di ogni dispositivo.
Per averli uguali ovunque:

1. GitHub → **Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)**.
2. Spunta **solo** lo scope `gist` e imposta la scadenza almeno a fine marzo 2027.
3. Nell'app: **⚙ → Sincronizzazione → incolla il token → Collega**.
4. Sugli altri dispositivi incolla **lo stesso token**: l'app ritrova da sola il Gist privato con i tuoi dati.

⚠️ Non mettere mai il token dentro `index.html` né in nessun file del repository.

## Spotify

- **🎵 Player**: funziona subito, anche con Spotify Free. La tua playlist si imposta da ⚙ → "La mia playlist di studio", oppure scrivendola in `MY_STUDY_PLAYLIST` all'inizio dello script.
- **⚡ Controllo API** (Premium): nella Spotify Developer Dashboard aggiungi come Redirect URI l'indirizzo esatto della pagina GitHub Pages (l'app te lo mostra e lo copia).

## Lezioni

Le lezioni stanno in `lezioni/<materia>.js` e i quiz in `lezioni/quiz-<materia>.js`. L'app le carica solo quando apri una lezione, quindi `index.html` resta leggero.
Per aggiornare una materia basta sostituire il suo file nella cartella `lezioni/`. Se manca, l'app lo segnala con un messaggio, senza bloccarsi.

Struttura del repository:

```
index.html
README.md
lezioni/
  cdm.js            lezioni di Costruzione di Macchine
  quiz-cdm.js       quiz di CdM
  fmm.js            lezioni di Fondamenti di Macchine e Motori
  quiz-fmm.js       quiz di FMM
  quiz-inglese.js   quiz di Inglese
```

## Prestazioni

Su tablet e telefono l'app usa in automatico la grafica **Leggera** (sfocatura ridotta, niente animazioni pesanti).
Si può cambiare da ⚙ → Prestazioni grafiche: Alta, Leggera o Minima.
