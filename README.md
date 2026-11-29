# Bot Trading Rocket League

Projet personnel réalisé en 2021 : un outil qui suit le prix de cinq objets de Rocket League et indique s'il vaut mieux les acheter ou les vendre.

> Projet archivé : le site source a changé depuis et le scraping ne fonctionne plus en l'état.

## Fonctionnement

1. **Collecte** (`main.py`) : Selenium ouvre les pages des objets sur rl.insider.gg (Fennec, Octane Pourpre, Zomba Blanc titane, Ordinateur central, Interstellar), lit le nom et la fourchette de prix, puis ajoute une ligne datée dans `item.csv`.
2. **Analyse** (`main.py`, classe `Read`) : pandas relit l'historique et calcule pour chaque objet l'écart en pourcentage entre son prix actuel et un prix de référence.
3. **Interface** (`App.py`) : une fenêtre Tkinter affiche un bouton par objet ; un clic ouvre une fiche avec le pourcentage et un conseil (« acheter » ou « vendre »).

## Technologies

Python · Selenium · pandas · Tkinter · CSV

## Lancement

    pip install selenium pandas
    python main.py   # collecte des prix (nécessite Chrome et chromedriver)
    python App.py    # interface

## Ce que je ferais autrement aujourd'hui

- Utiliser l'API Selenium actuelle (`find_element(By.ID, ...)`) au lieu de `find_element_by_id`.
- Remplacer les cinq blocs copiés-collés par une boucle sur une liste d'objets.
- Ne pas versionner `venv/` ni `chromedriver.exe` (ajouter un `.gitignore` et un `requirements.txt`).
