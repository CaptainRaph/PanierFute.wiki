# Journal de bord

Les grandes étapes du projet, avec les dates tirées de l'historique Git. Le détail de chaque changement se trouve dans les [pull requests](https://github.com/CaptainRaph/PanierFute/pulls?q=is%3Apr).

## 10 au 16 novembre - Le socle
- Installation de React, Vite, ESLint et Prettier.
- Déploiement automatique sur GitHub Pages : le site est en ligne dès le 12 novembre.
- Variables CSS et styles communs, client Supabase, routes, barre de navigation.
- Schéma de la base : 5 tables, RLS sur chacune, fonction `enregistrer_ticket`.

## 21 novembre - Première version complète
- Toutes les fonctionnalités arrivent en une série de commits : comptes, profil et budget, saisie et lecture OCR des tickets, classement, tableau de bord, inventaire, idées de repas, tests de `domaine/`.
- Le même jour, premières corrections : noms de fonctions plus clairs (`texteVersCents`, `dateVersTexte`), montants avec espace des milliers, mots-clés reconnus seulement comme mots entiers.

## 22 au 24 novembre - Validation et session
- Validation alignée sur les limites de la base (dates, quantités, longueur des noms).
- Fournisseur de session renommé et protégé contre un usage hors contexte.

## 25 novembre au 5 décembre - Relecture croisée
- Cinq issues de relecture (#14 à #18), une par partie de l'application : chacun relit le code de l'autre et note ce qui est à corriger ou à expliquer.
- Corrections qui en découlent :
  - les pages passent par des hooks au lieu d'appeler les requêtes elles-mêmes ;
  - le formulaire de ticket est séparé en règles pures (testées), hook et affichage ;
  - l'OCR lit le français et l'anglais, et s'arrête quand on quitte la page ;
  - les pages lourdes (graphiques, OCR) sont chargées à la demande ;
  - l'analyse reconnaît mieux les tickets québécois : prix avec `$`, dates MM/JJ/AA, codes de taxe, lignes de poids ;
  - l'inventaire gère les quantités décimales et les erreurs d'action ;
  - tous les messages passent au vouvoiement.
- Ajouts : modification d'un ticket enregistré (fonction `modifier_ticket`), graphiques accessibles, hook partagé `useChargement`.

## 7 au 10 décembre - Préparation de la démonstration
- Trois tickets d'exemple (Maxi, IGA, Walmart) servent à vérifier le classement ; l'ordre du dictionnaire est revu pour que le produit l'emporte sur l'ingrédient.
- Les tickets d'exemple sont retirés de l'application au profit de tickets imprimés (voir [[Décisions techniques]]).
- Correction du champ date qui dépassait du cadre sur téléphone.
- 10 décembre : démonstration et [[Tests d'utilisabilité]].

## Bilan sur le planning
Le jalon « bêta en ligne le 10 décembre » est tenu : le site est en ligne depuis le 12 novembre et complet depuis le 21. Le travail s'est fait par vagues plutôt que de façon régulière : une grosse première version, puis une période de relecture et de corrections. Avec le recul, des commits plus petits dès le départ auraient rendu la relecture plus facile.
