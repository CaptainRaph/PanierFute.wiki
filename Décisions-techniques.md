# Décisions techniques

Chaque choix ci-dessous répond à une contrainte du projet : un site gratuit à héberger, utilisable au téléphone, dont les données restent privées, et dont chaque membre de l'équipe peut expliquer le code.

## Architecture

### Pas de serveur : le navigateur parle directement à Supabase
- **Choix** : l'application React appelle Supabase (PostgreSQL + comptes) depuis le navigateur. Le site construit n'est qu'un ensemble de fichiers statiques.
- **Pourquoi** : un serveur Node à écrire, sécuriser et héberger aurait doublé le travail. Un site statique s'héberge gratuitement sur GitHub Pages.
- **Conséquence** : tout le code est visible dans le navigateur, donc la sécurité ne peut pas reposer sur l'interface. Elle repose sur le RLS (section suivante).

### La sécurité repose sur le RLS
- **Choix** : le Row Level Security est activé sur les 5 tables. Chaque politique limite la lecture et l'écriture aux lignes de l'utilisateur connecté (`auth.uid()`).
- **Pourquoi** : la clé Supabase présente dans le site est publique par nature. Sans RLS, n'importe qui pourrait lire les tickets des autres avec cette clé.
- **Détail** : `utilisateur_id` se remplit seul en base avec le compte connecté ; l'application ne l'envoie jamais, donc ne peut pas mentir dessus.

### Une couche par responsabilité
- **Choix** : `page -> composant -> hook -> *.requetes.js -> Supabase`, et un dossier `domaine/` pour la logique pure.
- **Pourquoi** :
  - un composant ne fait qu'afficher ;
  - un hook porte l'état (chargement, erreur, données) ;
  - un fichier de requêtes ne fait que parler à Supabase.

  On sait où chercher chaque chose, et on peut changer une couche sans toucher aux autres.
- **Exemple** : le formulaire de correction d'un ticket sert à la fois à la création et à la modification. Seul le hook change.

### La logique métier en fonctions pures, testées
- **Choix** : l'analyse du texte d'un ticket, le classement des articles, les bilans et les idées de repas vivent dans `src/domaine/`, sans React, sans Supabase et sans date du jour implicite.
- **Pourquoi** : ces fonctions se testent avec `node --test`, sans navigateur. C'est là que les erreurs coûtent le plus cher, par exemple un total faux. Chaque bogue corrigé dans l'analyse d'un ticket ajoute le texte fautif comme cas de test.

## Données

### Montants en cents entiers
- **Choix** : tous les montants sont stockés et calculés en cents (`prix_cents`), et convertis en dollars seulement à l'affichage.
- **Pourquoi** : en JavaScript, `0.1 + 0.2` vaut `0.30000000000000004`. Avec des entiers, les additions restent exactes.

### Écritures sur plusieurs tables par une fonction SQL
- **Choix** : enregistrer un ticket écrit dans 3 tables (ticket, articles, inventaire). Cela passe par une fonction SQL, `enregistrer_ticket`, appelée en un seul appel.
- **Pourquoi** : une fonction SQL s'exécute en une transaction. Si une étape échoue, rien n'est enregistré, et on n'a jamais de ticket sans ses articles.
- **Sécurité** : les fonctions sont en `security invoker`, donc le RLS s'applique à l'intérieur comme ailleurs.

### Modifier un ticket : remplacer les articles, garder l'inventaire
- **Choix** : `modifier_ticket` remplace toute la liste d'articles et ne touche pas à l'inventaire.
- **Pourquoi** :
  - remplacer la liste est plus simple et plus sûr que de comparer l'ancienne et la nouvelle ligne par ligne ;
  - un aliment déjà rangé dans la cuisine ne doit pas disparaître parce qu'on corrige une faute de frappe sur le ticket.

## Lecture des tickets (OCR)

### Tesseract.js dans le navigateur
- **Choix** : la lecture de la photo se fait sur l'appareil, en français et en anglais (tickets canadiens bilingues).
- **Pourquoi** : la photo ne quitte jamais l'appareil, ce qui était un engagement de la proposition. En plus, aucun service payant n'est nécessaire.
- **Limites assumées** :
  - la photo est réduite et contrastée avant la lecture ;
  - le « worker » de Tesseract est toujours arrêté après usage, car il consomme beaucoup de mémoire sur téléphone ;
  - quitter la page annule la lecture en cours (`AbortController`).

### Toujours une étape de correction
- **Choix** : le résultat de l'OCR n'est jamais enregistré directement. Il passe par un formulaire où l'utilisateur corrige l'enseigne, la date, les articles et les catégories.
- **Pourquoi** : les tickets abrègent les noms à leur façon (« LT 2% 4L »). Aucune lecture n'est parfaite, et l'utilisateur garde le dernier mot. La saisie manuelle fonctionne aussi sans OCR.

### Un dictionnaire volontairement petit
- **Choix** : le classement par catégorie repose sur une courte liste de mots et d'abréviations fréquents. Un libellé inconnu reçoit la catégorie « Autre ».
- **Pourquoi** : couvrir toutes les abréviations de toutes les enseignes est impossible. Une piste d'amélioration serait de confier cette interprétation à un modèle de langage, mais cela demanderait un serveur pour protéger la clé d'API.

### L'ordre du dictionnaire fait la priorité
- **Choix** : quand un libellé contient des mots de deux catégories, la première catégorie du dictionnaire l'emporte. Les produits d'usage ou transformés (maison, hygiène, boissons, collations…) passent avant les ingrédients bruts (fruits et légumes, viandes…).
- **Pourquoi** : « JUS ORANGE » est une boisson et non un fruit, « SAVON VAISSELLE » va dans la maison et non dans l'hygiène. Réordonner la liste a suffi, sans ajouter de règle ni de mot. Des tests fixent ces cas.

### Des tickets imprimés pour la démonstration
- **Choix** : des tickets d'exemple avaient été intégrés à l'application (un bouton pour les lire sans photo). Ils ont été retirés : pour la démonstration et les tests d'utilisabilité, on imprime ces tickets et on les photographie.
- **Pourquoi** : avec un bouton d'exemple, les participants auraient évité l'étape la plus risquée, la photo. Un ticket imprimé teste le vrai parcours, et un vrai ticket de magasin montre honnêtement les limites de l'OCR.

## React

### Un hook partagé pour charger les données
- **Choix** : `useChargement` regroupe le code de chargement (états chargement / erreur / données, réponse ignorée si la page a changé) que 7 hooks copiaient à l'identique.
- **Pourquoi** : un bloc copié 7 fois se corrige 7 fois. Un hook personnalisé permet de réutiliser de la logique avec état, ce qui est l'un des points forts de React.

### Pages lourdes chargées à la demande
- **Choix** : le tableau de bord (Chart.js) et la page de nouveau ticket (Tesseract.js) sont chargés avec `lazy()` seulement quand on les ouvre.
- **Pourquoi** : la page de connexion n'a pas à télécharger les graphiques ni l'OCR. Le fichier JavaScript principal est passé de 759 kB à 559 kB.

### Un seul état global : la session
- **Choix** : seule la session de l'utilisateur est partagée par un contexte React. Pas de bibliothèque de gestion d'état.
- **Pourquoi** : les autres données n'intéressent qu'une page à la fois. Une bibliothèque comme Redux ajouterait du code sans résoudre de problème réel ici.

## Mise en ligne

### GitHub Pages avec déploiement automatique
- **Choix** : chaque push sur `main` lance le lint et les tests, construit le site et le publie. Si un test échoue, rien n'est publié.
- **Particularités** :
  - le site vit dans `/PanierFute/`, chemin défini une seule fois dans `vite.config.js` ;
  - le déploiement copie `index.html` en `404.html`, pour qu'une adresse comme `/PanierFute/tickets`, ouverte directement, charge quand même l'application ;
  - les variables Supabase sont des variables du dépôt, et non d'un environnement GitHub : le job qui construit le site doit pouvoir les lire.