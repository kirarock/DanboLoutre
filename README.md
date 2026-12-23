# 🦦 DanboLoutre 1.59

**Compose tes prompts en français et en anglais à partir de tags Danbooru.**  
Une application HTML de [Kirarock](https://github.com/kirarock) à ouvrir dans ton navigateur.

> **Inclus dans cette version** — La base `danboloutre_tags_v1.59.csv` contient 10 835 tags, dont 725 marqués sensibles. Extrais le ZIP avant de lancer le fichier HTML. Dans **Parcourir les fichiers**, choisis le CSV fourni. Garde une copie de la base avant de la modifier.

Certaines traductions françaises sont communes à plusieurs tags anglais. Vérifie le tag anglais avant de copier ton prompt.

## Premier démarrage

1. Enregistre `danboloutre_v1.59.html` sur ton ordinateur et ouvre-le dans ton navigateur.
2. À l’écran **Base de données requise**, clique sur **Parcourir les fichiers** et sélectionne ta base CSV.
3. Ouvre une catégorie et clique sur un tag pour l’ajouter au prompt.
4. Vérifie le résultat dans les zones **Français** et **English**, puis clique sur **Copier** dans la langue souhaitée.

## Composer et personnaliser

- Enregistre les tags récurrents d’un personnage dans un profil.
- Utilise **Prompt aléatoire** et exclus les tags indésirables dans **Options**.
- Active le mode personnalisation pour réorganiser les tuiles et les sections.
- Repère les tags par couleur. Le vert indique une traduction disponible, l’orange un tag inconnu ou sans traduction et le rose un tag sensible.

Les tags marqués `X` dans la colonne **sensible** du CSV sont masqués et exclus des prompts aléatoires par défaut. Les deux réglages sont indépendants.

## Sauvegarder ses données

Dans **Options**, les sauvegardes sont séparées.

| Pour conserver | Bouton |
| --- | --- |
| Les tags et les modifications de la base | **Télécharger le CSV mis à jour** |
| Les réglages, la liste noire et les profils de personnages | **Exporter mon profil** |

L’option **Importer depuis Danbooru** contacte `danbooru.donmai.us` pour enrichir la base active. Les nouveaux tags sans traduction française apparaissent en orange. Sous Firefox, télécharge le CSV mis à jour après l’import.

## Licence et crédits

Le code de DanboLoutre est distribué sous [licence MIT](LICENSE). Conserve la mention de copyright et la notice de licence dans les copies ou portions substantielles du logiciel.

Si tu publies une version dérivée, j’apprécierais aussi une mention dans tes crédits ou dans « À propos ». Cette demande est facultative.

> Basé sur [DanboLoutre](https://github.com/kirarock/DanboLoutre), créé par Kirarock.
