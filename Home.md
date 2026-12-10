# PanierFûté

PanierFûté aide les étudiants au Canada à suivre leur budget d'épicerie : on photographie un ticket de caisse, l'application en lit les articles et les montants, les classe par catégorie et présente les dépenses en bilans et graphiques. Les aliments achetés alimentent un inventaire de la cuisine, d'où l'application tire des idées de repas.

Projet libre du cours 8WEB101 (UQAC, automne 2026), réalisé par Maëlan Jahier et Raphaël Seyrat.

- **Site en ligne** : https://captainraph.github.io/PanierFute/
- **Code et installation** : voir le [README](https://github.com/CaptainRaph/PanierFute#readme)

## Pages du wiki

| Page | Contenu |
| --- | --- |
| [[Décisions techniques]] | Les choix d'architecture et de code, et pourquoi |
| [[Journal de bord]] | Les grandes étapes du projet, datées |
| [[Tests d'utilisabilité]] | Plan du test du 10 décembre, puis résultats |

À venir : une page **Choix de React**, qui compare React à Vue, Angular et JavaScript sans framework (support de la vidéo).

## En une image

```
Navigateur                                              Supabase
page -> composant -> hook -> *.requetes.js  ------->  PostgreSQL + Auth
                       |                               (RLS sur chaque table)
                       +-> domaine/ (logique pure, testée)
```

Toute la logique s'exécute dans le navigateur : il n'y a pas de serveur applicatif. La photo d'un ticket ne quitte jamais l'appareil.