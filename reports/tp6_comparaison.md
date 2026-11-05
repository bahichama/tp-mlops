| Critere              | Manuel (TP 3) | H2O AutoML       | FLAML         |
|----------------------|---------------|------------------|---------------|
| F1 sur le jeu test   | 0.8669        | 0.8464           | 0.8359        |
| Modele retenu        | foret 300     | Stacked Ensemble | LightGBM      |
| Latence mediane      | ...           | ... ms           | ... ms        |
| Taille du modele     | 7.8 Mo        | ...              | ...           |
| Dependances en prod  | Python        | Python + Java + serveur H2O | Python |
| Explicabilite        | ...           | ...              | ...           |
