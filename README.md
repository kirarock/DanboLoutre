# 🦦 DanboLoutre 1.59

Composez vos prompts en français et obtenez leur équivalent en anglais à partir de **10 835 tags**.

**[📥 Télécharger DanboLoutre et sa base CSV](https://github.com/kirarock/DanboLoutre/releases/latest)** · [Signaler un problème](https://github.com/kirarock/DanboLoutre/issues)

> [!IMPORTANT]
> **🔒 Fonctionnement 100 % local**
>
> DanboLoutre fonctionne sur votre ordinateur, sans connexion Internet. Vos prompts, vos profils et votre base CSV restent sur votre appareil.
>
> **Seule l’importation volontaire de nouveaux tags depuis Danbooru nécessite une connexion Internet.** Cette fonction contacte `danbooru.donmai.us`.

> [!NOTE]
> **DanboLoutre est conçu pour les prompts à base de tags Danbooru.** Utilisez un modèle compatible avec ces tags. L’application traduit des mots-clés séparés par des virgules et ne traduit pas les phrases en langage naturel.

## Premier lancement

1. Téléchargez `DanboLoutre-1.59.zip` dans la rubrique **Assets** de la version 1.59 et décompressez l’archive.
2. Ouvrez `danboloutre_v1.59.html` dans votre navigateur.
3. Cliquez sur **Parcourir les fichiers** et sélectionnez `danboloutre_tags_v1.59.csv` dans le dossier décompressé.

## 📖 Tutoriel — Prise en main de DanboLoutre

### 1. Découvrir l’interface

La **roue dentée en haut à droite** ouvre le menu **Options**. Vous pouvez y choisir les sections visibles, masquer la mascotte et régler les filtres.

![Vue générale de DanboLoutre. La roue dentée ouvre les options et le bouton Prompt aléatoire se trouve au-dessus du champ français.](01-vue.png)

Sous les zones de traduction, vous trouverez quatre sections.

- **Tags de qualité** — Précisez le style artistique, l’éclairage ou le rendu.
- **Tags descriptifs** — Décrivez les personnages, les vêtements, les expressions ou le décor.
- **Profils de personnage** — Enregistrez un ensemble de tags pour le réutiliser.
- **Ajouter un tag personnalisé** — Enrichissez votre base de données.

Vous pouvez également générer un prompt automatiquement grâce au bouton **🎲 Prompt aléatoire**.

> [!WARNING]
> **Les tags sont tirés au hasard.** Malgré certaines règles de sélection, le résultat peut contenir des associations incohérentes ou contradictoires.
>
> Relisez et corrigez le prompt avant de lancer la génération pour éviter de rater votre image.

### 2. Créer son premier prompt

Saisissez vos tags dans **Français** en les séparant par des virgules. Des suggestions apparaissent pendant la saisie. Vous pouvez aussi ouvrir une catégorie et cliquer sur un tag pour l’ajouter.

Essayez cet exemple dans la zone de gauche.

```text
château, forêt, montagne, coucher soleil
```

![Écrivez les tags à gauche, vérifiez la traduction à droite puis utilisez Copy pour copier le résultat anglais.](02-prompt.png)

Dans **English**, vous devez obtenir `castle, forest, mountain, sunset`. Les couleurs vous aident à repérer les tags à vérifier.

- 🟢 **Vert** — Tag reconnu disposant d’une traduction.
- 🟠 **Orange** — Tag inconnu, mal écrit ou sans traduction.
- 🩷 **Rose** — Tag identifié comme sensible.

Certaines traductions françaises correspondent à plusieurs tags anglais. Vérifiez le résultat, cliquez sur **Copy** à droite, puis collez le prompt dans votre générateur d’images avec **Ctrl + V**.

### 3. Gestion des tags sensibles et de la censure

Tous les tags de la base sont conservés. Par défaut, les tags sensibles sont masqués dans les catégories et exclus des prompts aléatoires. La saisie manuelle reste possible.

Ouvrez **⚙️ Options**, puis descendez jusqu’à **Censure des tags sensibles**.

![Les deux cases contrôlent la visibilité dans les catégories et l’utilisation en mode aléatoire. Le champ de liste noire permet d’exclure des tags du tirage.](03-filtres.png)

- **Afficher les tags sensibles** — Affiche ou masque ces tags dans les listes **Parcourir tous les tags de qualité** et **Parcourir tous les tags descriptifs** de la page principale.
- **Autoriser les tags sensibles dans les prompts aléatoires** — Fait apparaître l’option **Au moins 1 tag sensible** près du bouton de génération. Cochez-la pour demander leur inclusion dans le tirage.
- **Liste noire du prompt aléatoire** — Saisissez les tags à exclure en français ou en anglais, séparés par des virgules. Cette liste s’applique uniquement aux prompts aléatoires.

Vous pouvez afficher les tags sensibles dans les catégories tout en les excluant des tirages. Aucun de ces réglages ne supprime de tag du CSV.

---

<details>
<summary><strong>Sauvegarder ses données</strong></summary>

Dans **Options**, les sauvegardes sont séparées.

| Données à conserver | Bouton |
| --- | --- |
| Tags et modifications de la base | **Télécharger le CSV mis à jour** |
| Réglages, liste noire et profils de personnages | **Exporter mon profil** |

Gardez une copie du CSV avant de le modifier. Sous Firefox, téléchargez le CSV mis à jour après un import depuis Danbooru.

</details>

## Licence et crédits

Le code de DanboLoutre est distribué sous [licence MIT](LICENSE). Conservez la mention de copyright et la notice de licence dans les copies ou portions substantielles du logiciel.

Si vous publiez une version dérivée, une mention dans vos crédits ou dans « À propos » serait appréciée. Elle reste facultative.

> Basé sur [DanboLoutre](https://github.com/kirarock/DanboLoutre), créé par Kirarock.
