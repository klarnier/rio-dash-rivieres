# Rivières de Rio Dash

Rio Dash est un jeu de course de bateaux sur des rivières réelles. Huit rivières sont livrées avec le jeu. Les autres sont ici : le jeu les télécharge depuis l'écran « Choisissez la carte », puis elles restent sur le PC.

- `rivieres/<rivière>/` : relief, images, bâtiments, arbres et tracés des courses. Le jeu connaît la taille et l'empreinte SHA-256 de chaque fichier et refuse ce qui ne correspond pas.
- `SOURCES.txt` : origine des données et mentions à garder en cas de réutilisation.

**Ces données ne servent pas à la navigation.** Les niveaux, les débits, les courants et le fond des rivières sont inventés pour le jeu.

## Licences

Relief Copernicus GLO-30, images Copernicus Sentinel-2 modifiées, bâtiments Overture Maps et OpenStreetMap, sol ESA WorldCover. Les fichiers `buildings.json` sont sous licence [ODbL](https://opendatacommons.org/licenses/odbl/). Le détail et les mentions exactes sont dans `SOURCES.txt`.

## Ajouter ou modifier une rivière

Ce dossier est rempli par `outils/rivieres.py`, dans le dépôt du jeu. Le jeu vise un commit précis : ne pas réécrire l'historique de ce dépôt, sinon les versions déjà installées ne trouveraient plus leurs rivières.
