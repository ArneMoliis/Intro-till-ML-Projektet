# Blir spelet en hit? – kursprojekt

Arne Moliis (jobbar ensam)

## Data

Ladda ner `train-00000-of-00001.parquet` från
[Hugging Face](https://huggingface.co/datasets/FronkonGames/steam-games-dataset)
och lägg den i mappen `data/`. Datafilen committas inte.

## Notebooks

Varje notebook kan köras för sig. Alla använder samma data (spelen från 2006–2024), samma definition av hit
(topp 25 % positiva recensioner inom utgivningsåret) och samma uppdelning (60/20/20, `random_state=42`).

1. `01_features_arne_moliis.ipynb` – första modellen
2. `02_know_the_data.ipynb` – känn datat
3. `03_regression.ipynb` – hur många recensioner?
4. `04_classification.ipynb` – lovande eller inte?
5. `05_pipeline.ipynb` – från rådata till svar
6. `06_model_battle.ipynb` – modellkamp, sparar klassificeraren i `models/`
7. `07_regression_battle.ipynb` – hur många recensioner? del 2, sparar regressorn i `models/`
8. `08_final.ipynb` – den slutliga notebooken: skriv in ett nytt spel överst och kör allt
Kör 06 och 07 innan 08, eftersom 08 laddar modellerna de sparar.
 
## Övriga filer
 
- `MODEL_CARD.md` – modellkortet
- `DOKUMENTATION.md` – hur jag löst och resonerat i varje milstolpe, och förväntade poäng
- `models/` – de sparade modellerna och en beskrivning av hur de tränades
