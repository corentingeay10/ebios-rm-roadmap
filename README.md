# ebios-rm-roadmap

Feuille de route de la méthode **EBIOS RM** (ANSSI) : les 5 ateliers déroulés dans l'ordre.

## Contenu

- [Feuille de route EBIOS RM (document)](feuille-de-route-ebios-rm.md) — guide complet avec tableaux modèles à remplir.
- [Application web locale](app/index.html) — application autonome pour conduire vos études EBIOS RM (voir ci-dessous).

## Lancer l'application en local (gratuit, aucune installation)

L'application est un simple fichier statique (`app/index.html`), aucune dépendance :

**Option 1 — ouvrir directement :**
double-cliquez sur `app/index.html` (les données sont stockées dans votre navigateur).

**Option 2 — héberger localement :**
```bash
cd app
python -m http.server 8000
```
puis ouvrez http://localhost:8000 dans votre navigateur.

## Fonctionnalités de l'application

- Plusieurs **études** EBIOS RM avec tableau de bord et barre de progression (5 ateliers).
- Formulaires structurés pour chaque atelier : cadrage et socle de sécurité, sources de risque, scénarios stratégiques, scénarios opérationnels (avec matrice gravité × vraisemblance automatique), traitement du risque (stratégies, plan d'action, risques résiduels, synthèse).
- **Export Markdown** par étude (feuille de route complète remplie) et **export/import JSON** de toutes les études.
- Données stockées localement dans le navigateur (localStorage) : rien n'est envoyé sur Internet.
