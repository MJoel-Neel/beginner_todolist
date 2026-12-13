# Architecture technique

## Structure actuelle

- `index.html` : point d'entrée unique contenant la structure sémantique (HTML), la mise en forme responsive (CSS) et la logique applicative (JavaScript).
- `docs/` : documentation du projet (`GUIDE_UTILISATION.md`, `DESCRIPTION_PROJET.md`, `ARCHITECTURE.md`).
- `.gitignore` : règles d'exclusion des fichiers non souhaités dans Git.

## Organisation de la logique

Le script JavaScript s'articule autour d'un état centralisé (`state`), de fonctions dédiées à la persistance (`loadTasks`, `saveTasks`), à la mutation des données (`addTask`, `toggleTask`, `deleteTask`, `commitEdit`, `clearCompletedTasks`) et au rendu (`render`).