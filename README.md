# Nuclear Design Technology Report

Report LaTeX e notebook Python del progetto di Nuclear Design Technology.

- [`main.tex`](main.tex): file principale del report. In Overleaf, usalo come documento principale.
- [`Codice/`](Codice/): notebook da eseguire in Google Colab.
- [`data/`](data/) e [`Figures/`](Figures/): macro LaTeX e figure già salvate nella repo. Per compilare il report con questi file non serve rieseguire i notebook.

## Come rieseguire i notebook su Colab

Apri i notebook da `main` e usa un runtime separato per ciascuno. Per NonShielded e Thermal-Shield serve il materiale del corso `ndt-labs`: se lo tieni in Google Drive, controlla che `launcher/ndt_setup.py` sia nella cartella del corso (ad esempio `/content/drive/MyDrive/ndt-labs/launcher/ndt_setup.py`). Verifica il percorso nelle celle iniziali e concorda con il gruppo una revisione fissa del setup. Al momento il fallback dei notebook scarica lo script dal ramo `main` del materiale del corso, non da una revisione fissa.

Esegui i notebook dall'alto verso il basso, in quest'ordine:

| Ordine | Notebook | Cartella di output in Colab |
| --- | --- | --- |
| 1 | [NonShielded](Codice/NonShielded-ThermoMechanical-Analysis.ipynb) | `/content/nonshielded_output` |
| 2 | [Preliminary](Codice/Preliminary-Calculation-Thermal-Shield.ipynb) | `/content/preliminary_output` |
| 3 | [Thermal-Shield](Codice/Thermal-Shield-Analysis.ipynb) | `/content/shielded_output` |

I notebook non si passano automaticamente i risultati: controlla i valori riportati a mano in Preliminary e Thermal-Shield prima di rieseguirli. Usa Python 3; Preliminary usa NumPy, SciPy e Matplotlib, mentre NonShielded e Thermal-Shield usano anche Z3ST e il setup del corso. Per rendere ripetibile un run, annota le versioni effettive di Python, dei pacchetti e di Z3ST, oltre alla revisione del setup. Le versioni del run di riferimento non sono ancora documentate qui.

## Come aggiornare il report

Scarica le figure e i file `data/variables_*.tex` generati dalle cartelle di output prima di chiudere Colab. I notebook su `main` non fanno push su GitHub. Prima di sostituire un file nella repo, confronta i risultati con quelli già salvati e verifica che i nomi delle macro non siano cambiati. Aggiorna a mano i file verificati, mantenendo gli stessi percorsi, poi ricompila `main.tex`.

## File di consegna

Per la consegna, lo ZIP contiene gli input di Z3ST dei casi del report. I notebook, le figure e le macro `.tex` non sostituiscono quegli input.
