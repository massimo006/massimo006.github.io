# Sito di Massimo Grassi

Sito personale fatto con Quarto. I testi sono nei file `.qmd`:

- `index.qmd`: home (bio, CV, pubblicazioni selezionate, talk, contatti)
- `publications.qmd`: tutte le pubblicazioni
- `talks.qmd`: tutti i talk
- `_quarto.yml`: titolo del sito e menu
- `styles.css`: stile in bianco e nero (di solito non serve toccarlo)
- `foto.jpg`: la foto
- `docs/`: il sito già pronto, generato da Quarto. È questa la cartella che GitHub pubblica.

## Da fare prima di pubblicare

1. Il CV completo è un documento Google Drive (link in `index.qmd`, sezione CV); `cv-grassi.pdf` è una copia in PDF da sostituire ogni tanto.
2. Aggiungi i link a dati e script mancanti, per esempio:
   `[Data and code](https://osf.io/xxxxx/){.link}`

## Aggiornare il sito

1. Modifica `index.qmd` o `publications.qmd`.
2. In RStudio premi **Render Website** (Build), oppure da terminale: `quarto render`.
3. Carica le modifiche su GitHub (con GitHub Desktop: Commit, poi Push).

## Aggiungere le slide a un talk

In `talks.qmd`, alla fine della riga del talk, aggiungi per esempio:
`[Slides](https://doi.org/10.5281/zenodo.XXXXXXX){.badge}`
