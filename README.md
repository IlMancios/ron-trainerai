# Ron TrainerAI

Web app personale per **analizzare, pianificare e registrare** i miei allenamenti.
Progetto personale, costruito partendo da centinaia di note di allenamento (da agosto 2022) poi strutturate in un unico database.

🔗 **App live:** https://ilmancios.github.io/ron-trainerai/ron_trainer.html

> Aprendo il link vedrai la schermata **"Dati privati"**: è voluto. Qui è pubblico il codice, non i miei dati. Vedi [Come sono separati codice e dati](#come-sono-separati-codice-e-dati).

---

## Cos'è

Un'unica pagina web (nessun framework, nessun backend) che legge uno storico di allenamenti in formato JSON e offre strumenti per:

- vedere statistiche e progressioni nel tempo,
- pianificare la sessione del giorno,
- registrare l'allenamento e salvarlo,
- tenere traccia delle misure corporee.

Tutto gira nel browser. Funziona anche da telefono come PWA (installabile sulla Home).

---

## Come sono separati codice e dati

Immagina una casa: **la struttura è pubblica, l'arredamento è privato.**

| | Dove sta | Chi lo vede |
|---|---|---|
| **Struttura** (il codice dell'app) | Questo repository | Tutti |
| **Arredamento** (allenamenti, misure, report, video) | Un secondo repository, **privato** | Solo io |
| **Chiave** (il token GitHub) | Solo nel browser dei miei dispositivi | Nessun altro |

Cosa succede quando si apre l'app:

1. Il browser carica il codice da GitHub Pages.
2. L'app cerca il token salvato su quel dispositivo.
3. **Con il token** legge lo storico dal repository privato tramite GitHub API, e i salvataggi tornano lì.
4. **Senza token** mostra la schermata "Dati privati" e si ferma.

Nessun dato personale e nessun token sono scritti nel codice.

---

## Funzionalità principali

| Sezione | Cosa fa |
|---------|---------|
| **Home** | Riepilogo, streak, KPI, report nutrizione, frasi motivazionali |
| **Stats** | Grafici di progressione e di frequenza per ogni esercizio |
| **Log** | Storico completo delle sessioni, con filtri |
| **PR** | Record personali (peso, tempi, distanze) |
| **Guide** | Link e note tecniche per ogni esercizio |
| **Plan** | Pianificatore in 2 step: scelta esercizi → schemi e pesi |
| **Train** | Inserimento dell'allenamento (con AMRAP e tipo di presa) e salvataggio |
| **Body** | Misure corporee su silhouette anatomica |
| **Impostazioni** | Token, promemoria, effetti e gestione esercizi |

In più: **promemoria push** (via [ntfy](https://ntfy.sh)) per ricordarmi di salvare l'allenamento, e animazioni per record e traguardi.

---

## Vuoi usarla per te?

Puoi copiare la struttura e arredarla con i tuoi dati.

1. **Copia questo repository** nel tuo account e attiva GitHub Pages (Settings → Pages → Source: *GitHub Actions*).
2. **Crea un repository privato** per i dati, con branch `main`.
3. **Aggiungi al repository privato** un file `ron_trainer_storico.json` con il contenuto di partenza qui sotto.
4. **Collega i due repository:** in `ron_trainer.html` cerca `const GH_REPO` e metti `'tuo-utente/tuo-repo-privato'`.
5. **Crea un token GitHub** di tipo *fine-grained*, limitato al solo repository privato, con permesso *Contents: Read and write*.
6. **Apri l'app** e incolla il token nella schermata "Dati privati".

<details>
<summary>File di partenza: <code>ron_trainer_storico.json</code></summary>

```json
{
  "meta": {},
  "esercizi_canonici": [
    { "id": "squat", "nome": "Squat", "categoria": "compound", "stato": "attivo", "link_tecnica": [], "famiglia": "squat_quad" },
    { "id": "curl", "nome": "Curl con manubri", "categoria": "isolato", "stato": "attivo", "link_tecnica": [], "famiglia": "bicipiti" }
  ],
  "schemi_globali": ["5x5", "3x10"],
  "soglie_n": { "compound": 1, "isolato": 1 },
  "sessioni": [
    {
      "title": "Esempio", "data": "2026-01-01", "luogo": "Casa", "note_sessione": [],
      "esercizi": [
        { "esercizio_id": "squat", "schema": "5x5", "peso_kg": 50, "unita": "kg", "bodyweight": false, "tipo_riga": "standard", "data": "2026-01-01", "luogo": "Casa" }
      ]
    }
  ],
  "misure_corporee": [],
  "peso_corporeo": []
}
```

Serve almeno una sessione, anche di esempio: con l'elenco vuoto l'app non parte.

</details>

---

## Stack tecnico

- **HTML + CSS + JavaScript puro**, tutto in un singolo file (`ron_trainer.html`)
- Grafici con [Chart.js](https://www.chartjs.org/) (via CDN, con controllo di integrità del file)
- Nessun build, nessuna dipendenza da installare
- Dati in un file JSON su repository privato, letti e salvati tramite **GitHub API**
- Hosting su **GitHub Pages**

---

## Struttura del repository

| File | Descrizione |
|------|-------------|
| `ron_trainer.html` | L'intera applicazione (HTML + CSS + JS) |
| `body_silhouette.png` | Silhouette usata nella sezione Body |
| `icon.png` | Icona dell'app (PWA) |
| `manifest.json` | Manifest per l'installazione come PWA |
| `.github/workflows/deploy-pages.yml` | Pubblica il sito a ogni modifica |

---

## Avvio in locale

Serve solo un server statico. Con Python:

```bash
python -m http.server 8000
```

Poi apri: `http://127.0.0.1:8000/ron_trainer.html`

In locale, senza token, l'app legge un eventuale `ron_trainer_storico.json` nella stessa cartella: comodo per provarla con il file di partenza qui sopra.

(Aprire il file con doppio clic non basta: alcune funzioni richiedono che la pagina sia servita da un server.)
