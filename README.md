# Nuclear Design Technology Report

(Commit di riferimento: 81ca166105fd9ac92daaf82efecf640857770600)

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

### Valori riportati a mano tra i notebook

I numeri di cella si contano dall'alto, a partire da 1, includendo le celle Markdown e il badge GitHub. 

| Valore nel codice | Notebook e caso di riferimento | Cella di origine | Dove viene usato |
| --- | --- | --- | --- |
| `Q_COND = 3895.4` W/m² | NonShielded: vessel con liner, senza schermo e senza sorgente gamma (`my_vessel_no_source`). Flusso alla faccia interna del metallo, all'interfaccia liner–vessel. | Cella 26 (run Z3ST), poi cella 29 (`q_in_ves`, stampato come 3,90 kW/m²). L'output salvato conferma il valore arrotondato, non l'ultima cifra copiata. | Preliminary, cella 5 (`c02`); entra in `Tc_xm` nella cella 11 (`c08`). |
| `X_MAX = 0.106` m | NonShielded: vessel con liner, senza schermo e con sorgente gamma (`my_vessel`). Il picco del metallo è a 106,0 mm dalla sua faccia interna, non dalla superficie bagnata. | Cella 24 (output Z3ST); la cella 27 salva la stessa posizione in `x_max_noshield` in mm. | Preliminary, cella 5 (`c02`); entra in `Tc_xm` nella cella 11 (`c08`). |
| `h1 = 9162.86` W/(m²·K) | Preliminary: riferimento compatibile con `h_out` del canale esterno (tra schermo e liner), con schermo da 15 mm al centro dell'anello. | Cella 16 (`c13`), `h_out = co['h']`: l'output mostra 9163 W/(m²·K); la provenienza dei decimali di `h1` non è confermata. | Thermal-Shield, cella 11 (`h1`), ripreso come `MY_hout` nella cella 15. È il coefficiente sulla faccia esterna dello schermo (cella 18) e sulla superficie bagnata del vessel schermato (cella 24). |


## File di consegna

Per la consegna, lo ZIP contiene gli input di Z3ST dei casi del report. I notebook, le figure e le macro `.tex` non sostituiscono quegli input.
