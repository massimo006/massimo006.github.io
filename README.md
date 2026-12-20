# Sito di Massimo Grassi

Sito personale fatto con Quarto. I testi sono nei file `.qmd`:

- `index.qmd`: home (bio, CV, pubblicazioni selezionate, talk, contatti)
- `publications.qmd`: tutte le pubblicazioni
- `_quarto.yml`: titolo del sito e menu
- `styles.css`: stile in bianco e nero (di solito non serve toccarlo)
- `foto.jpg`: la foto
- `docs/`: il sito già pronto, generato da Quarto. È questa la cartella che GitHub pubblica.

## Da fare prima di pubblicare

1. Aggiungi `cv-grassi.pdf` (una versione del CV senza dati personali) nella cartella principale.
2. Aggiungi i link a dati e script mancanti, per esempio:
   `[Data and code](https://osf.io/xxxxx/){.link}`

## Aggiornare il sito

1. Modifica `index.qmd` o `publications.qmd`.
2. In RStudio premi **Render Website** (Build), oppure da terminale: `quarto render`.
3. Carica le modifiche su GitHub (con GitHub Desktop: Commit, poi Push).
