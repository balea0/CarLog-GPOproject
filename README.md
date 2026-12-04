# CarLog

> **La tua auto. Sempre sotto controllo.**

**CarLog** è una web app dedicata alla gestione completa della propria automobile. L'obiettivo è raccogliere in un unico spazio tutte le informazioni utili sul veicolo, rendendo più semplice controllare manutenzioni, spese e scadenze.

Progetto realizzato per il corso di **Gestione di Progetto e dell'Organizzazione (GPO)**.

---

## Funzionalità

| Area | Descrizione |
|---|---|
| **Veicoli** | Registrazione e gestione di uno o più veicoli (modello, anno, targa, chilometraggio). |
| **Manutenzioni** | Registrazione degli interventi (tipo di lavoro, data, chilometraggio, costo, categoria) e consultazione dello storico. |
| **Rifornimenti** | Registrazione di quantità di carburante, costo e chilometraggio. |
| **Spese** | Monitoraggio dei costi sostenuti per il veicolo. |
| **Scadenze** | Gestione di revisione, assicurazione e bollo, con promemoria e notifiche. |
| **Statistiche** | Analisi dei costi, dei consumi e delle manutenzioni. |
| **Documenti** | Conservazione di documenti e ricevute, anche collegati a una manutenzione. |
| **Pneumatici** | Gestione del montaggio, del cambio e dello stato delle gomme. |
| **Filtri e ordinamenti** | Organizzazione dei dati per data, anno, chilometraggio, tipo di manutenzione, costo e scadenza. |
| **Account** | Registrazione e login per accedere alle funzionalità personali. |

## Attori

- **Utente non registrato**: può registrarsi alla piattaforma.
- **Utente registrato**: gestisce i propri veicoli, manutenzioni, rifornimenti, pneumatici, spese, scadenze e documenti.
- **Amministratore**: gestisce utenti, veicoli, categorie di manutenzione e scadenze, può modificare o eliminare i dati e controlla la piattaforma.

## Documentazione

Tutti i documenti di progetto sono nella cartella [`documents/`](documents/). I diagrammi sono scritti in **LaTeX (TikZ)** e per ognuno è presente anche il **PDF** già compilato.

| Documento | Sorgente LaTeX | PDF |
|---|---|---|
| Diagramma dei casi d'uso | [`carlog_casi_duso.tex`](documents/carlog_casi_duso.tex) | [`carlog_casi_duso.pdf`](documents/carlog_casi_duso.pdf) |
| Diagramma delle classi | [`carlog_diagramma_classi.tex`](documents/carlog_diagramma_classi.tex) | [`carlog_diagramma_classi.pdf`](documents/carlog_diagramma_classi.pdf) |
| Criteri e funzionalità (con pesi) | [`criteri_funzionalita.tex`](documents/criteri_funzionalita.tex) | [`criteri_funzionalita.pdf`](documents/criteri_funzionalita.pdf) |
| Analisi SWOT | [`Analisi SWOT CarLog.tex`](documents/Analisi%20SWOT%20CarLog.tex) | [`Analisi SWOT CarLog.pdf`](documents/Analisi%20SWOT%20CarLog.pdf) |

### Compilare i documenti

I sorgenti usano solo pacchetti standard (`tikz`, `tcolorbox`, `standalone`, `booktabs`). Dalla cartella `documents/`:

```bash
pdflatex criteri_funzionalita.tex
pdflatex carlog_casi_duso.tex
pdflatex carlog_diagramma_classi.tex
pdflatex "Analisi SWOT CarLog.tex"
```

## Struttura del repository

```
CarLog-GPOproject/
├── README.md
├── documents/    # documentazione finale (sorgenti .tex e PDF)
└── draft/        # bozze e materiale preparatorio
```

---

**CarLog: la gestione completa e ordinata dell'auto, senza dimenticare manutenzioni, scadenze o spese importanti.**
