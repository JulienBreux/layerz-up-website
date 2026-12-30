# Spécification de Layerz Up

Ce document décrit ce que fait le site, les décisions prises et les règles à respecter pour continuer à le faire évoluer. Il correspond à la version 1. **Quand une règle ou un badge change, mets à jour ce fichier dans la même pull request.**

## 1. Le but

Layerz Up est un petit jeu rétro pour les makers. Chaque « première fois » en impression 3D rapporte un badge. Pour chaque badge, le site montre d'abord les étapes pour y arriver, puis sa description.

- **Pour qui :** tout le monde, du premier Benchy au modèle dessiné soi-même, quelle que soit la marque d'imprimante.
- **Coût visé :** 0 €, hors nom de domaine.
- **Ton :** tutoiement, phrases courtes, humour léger, conseils techniques justes.

## 2. Les décisions prises

| Sujet | Décision | Raison |
|---|---|---|
| Nom | Layerz Up | Jeu de mots entre *level up* et *layer*. Domaine visé : `layerzup.com` |
| Comptes | Aucun en version 1 | Pas de serveur à payer, pas de données personnelles à gérer |
| Sauvegarde | Dans le navigateur, avec export et import d'un fichier | Conséquence de l'absence de comptes |
| Hébergement | GitHub Pages, branche `main`, dossier racine | Gratuit, code et site au même endroit |
| Technique | HTML, CSS et JavaScript simples, sans étape de build | Facile à lire, à modifier et à publier |
| Polices | Servies par le site | Les visiteurs ne passent pas par un service tiers |
| Langues | Anglais, français, portugais brésilien | Toucher plus de makers |

## 3. Le jeu

### Gagner un badge

- **Badges à étapes :** le badge est gagné quand toutes les étapes sont cochées. Un bouton « Déjà fait, tout cocher » le donne d'un coup.
- **Trophées :** ils se gagnent seuls quand le compteur d'impressions réussies atteint 1, 10 ou 100. Si le compteur redescend sous le seuil, le trophée est retiré.
- **Badges secrets :** seul un indice est visible. Le nom, le dessin et la description apparaissent une fois le badge gagné.
- La date d'obtention est enregistrée. Un badge gagné peut être annulé, sauf un trophée.

### Points, niveaux et rangs

| Difficulté | Points | Contour | Nombre de badges |
|---|---|---|---|
| Facile | 100 XP | Bronze | 10 |
| Moyen | 200 XP | Argent | 16 |
| Costaud | 400 XP | Or | 7 |

- Le total possible est de 7 000 XP.
- Un niveau tous les 500 XP, en partant du niveau 1.
- Il y a 8 rangs, répartis également sur le total possible : Apprenti, Bricoleur, Opérateur, Maker, Artisan, Expert, Maître des couches, Légende. Ajouter des badges augmente ce total et décale donc les rangs.

### L'écran

1. **En-tête :** choix de la langue, niveau et XP, bouton vers le prochain badge, imprimante en pixels. Elle imprime le badge en cours, couche par couche, selon les étapes cochées.
2. **Barre d'outils :** filtres (tous, à gagner, gagnés) et compteur d'impressions.
3. **Mondes :** une bande de couleur par monde, avec sa grille de badges.
4. **Fiche d'un badge :** dessin, difficulté, matériel nécessaire, étapes, description.
5. **Pied de page :** export, import, son, remise à zéro, copyright avec lien GitHub.

**Easter egg :** trois clics sur la bobine orange de l'en-tête, ou le mot « spaghetti » tapé au clavier, font dérailler l'impression pendant cinq secondes. Il ne rapporte aucun badge. À ne pas confondre avec le badge secret `toc`, qui demande dix clics sur le reste de la scène.

Gagner un badge déclenche des confettis et un son 8-bit, que l'on peut couper.

## 4. Les 33 badges

**Monde 1 : les débuts** (`debuts`)

| Id | Badge | Difficulté | Condition |
|---|---|---|---|
| `benchy` | Première impression | Facile | 5 étapes |
| `filament` | Premier changement de filament | Facile | 4 étapes |
| `couche` | Première couche parfaite | Facile | 4 étapes |
| `spaghetti` | Premier raté | Facile | 4 étapes |
| `supports` | Premiers supports | Facile | 4 étapes |
| `lissage` | Premier lissage | Moyen | 4 étapes |
| `buse` | Première buse 0.2 ou 0.8 | Moyen | 5 étapes |
| `bouchon` | Première buse débouchée | Moyen | 5 étapes |

**Monde 2 : les matières** (`matieres`)

| Id | Badge | Difficulté | Condition |
|---|---|---|---|
| `multi` | Première impression multicolore | Moyen | 4 étapes |
| `petg` | Premier PETG | Moyen | 4 étapes |
| `tpu` | Premier TPU | Moyen | 5 étapes |
| `technique` | Premier filament technique | Costaud | 5 étapes |
| `sec` | Premier filament séché | Facile | 4 étapes |
| `lumiere` | Première impression lumineuse | Moyen | 4 étapes |
| `kilo` | Premier kilo consommé | Moyen | 4 étapes |

**Monde 3 : la technique** (`technique-w`)

| Id | Badge | Difficulté | Condition |
|---|---|---|---|
| `inserts` | Premiers inserts | Costaud | 5 étapes |
| `marathon` | Première impression de plus de 24 h | Moyen | 5 étapes |
| `articule` | Première pièce articulée | Facile | 4 étapes |
| `filetage` | Premier filetage imprimé | Moyen | 4 étapes |
| `aimant` | Premier aimant caché | Costaud | 5 étapes |
| `bibuse` | Première impression bi-buse | Moyen | 4 étapes (double buse) |
| `interface` | Premiers supports dans une autre matière | Costaud | 4 étapes (plusieurs matières) |
| `debit` | Première calibration du débit | Moyen | 4 étapes |

**Monde 4 : la création** (`creation`)

| Id | Badge | Difficulté | Condition |
|---|---|---|---|
| `modele` | Premier modèle dessiné | Costaud | 4 étapes |
| `partage` | Premier modèle partagé | Moyen | 4 étapes |
| `reparation` | Première réparation | Moyen | 4 étapes |
| `cadeau` | Premier cadeau imprimé | Facile | 4 étapes |

**Le compteur** (`compteur`)

| Id | Badge | Difficulté | Condition |
|---|---|---|---|
| `bronze` | Trophée de bronze | Facile | 1 au compteur |
| `argent` | Trophée d'argent | Moyen | 10 au compteur |
| `or` | Trophée d'or | Costaud | 100 au compteur |

**Les secrets** (`secrets`)

| Id | Badge | Difficulté | Condition |
|---|---|---|---|
| `zero` | Au gramme près | Costaud | Bouton « Je l'ai fait » |
| `miroir` | La boucle est bouclée | Moyen | Bouton « Je l'ai fait » |
| `toc` | Toc toc toc | Facile | 10 clics sur l'imprimante |

## 5. Le style

- **Ambiance :** jeu vidéo 8-bit, couleurs franches, contours épais couleur encre (`#24163c`), aucun dégradé.
- **Une seule palette :** pas de thème sombre.
- **Polices :** Press Start 2P pour les titres, Atkinson Hyperlegible pour le texte.
- **Dessins :** des sprites de 16 × 16 pixels, écrits en code, sans fichier image.
- **Accessibilité :** tout se fait au clavier, le focus est visible, et les animations s'arrêtent si le système demande de les réduire.
- **Mobile :** aucun défilement horizontal à partir de 360 px de large.

## 6. La technique

Tout est dans `index.html`. Le script contient :

| Nom | Contenu |
|---|---|
| `PAL` | Les couleurs des sprites, une lettre par couleur |
| `W` | Les mondes et leurs badges, avec les textes français |
| `TR` | Les badges et les mondes en anglais (`en`) et en portugais brésilien (`pt`) |
| `U` | Les textes de l'interface dans les trois langues |

### Un badge dans `W`

| Champ | Rôle |
|---|---|
| `id` | Identifiant, unique et définitif |
| `l` | Difficulté : 1, 2 ou 3 |
| `t`, `d` | Titre et description |
| `s` | Liste des étapes |
| `p` | Le sprite |
| `k` | Facultatif : matériel nécessaire (`dual` ou `mats`) |
| `c` | Trophées : seuil du compteur |
| `x` | Badges secrets : l'indice |
| `auto` | Badge secret déclenché par le site, sans bouton |

Un sprite est une suite de blocs `couleur x y largeur hauteur` sur une grille de 16 × 16, en base 36 (`a` vaut 10, `g` vaut 16). Exemple : `r1ae2` dessine un rectangle rouge en x = 1, y = 10, large de 14 et haut de 2.

### La sauvegarde

Deux clés dans le `localStorage` :

- `layerup.lang` : la langue choisie (`en`, `fr` ou `pt`).
- `layerup.v1` : la partie, au même format que le fichier exporté.

```json
{
  "v": 1,
  "steps": { "benchy": [0, 1] },
  "done": { "couche": "2026-12-30" },
  "prints": 3,
  "last": "benchy",
  "snd": true
}
```

`steps` contient la position des étapes cochées, `done` la date d'obtention, `prints` le compteur, `last` le dernier badge touché et `snd` l'état du son. Un fichier importé est vérifié avant d'être utilisé : les badges ou les étapes inconnus sont ignorés.

Les clés commencent par `layerup`, l'ancien nom du projet. C'est voulu.

### La langue

Le site prend le choix déjà enregistré, sinon la première langue du navigateur qu'il connaît, sinon l'anglais.

## 7. Les règles à ne pas casser

1. **Ne jamais renommer un `id` ni une clé de sauvegarde.** Les joueurs perdraient leurs badges.
2. **Ne pas réordonner ni insérer d'étapes** dans un badge existant : la sauvegarde retient leur position. Ajouter une étape à la fin est possible.
3. **Traduire chaque texte dans les trois langues**, avec le même nombre d'étapes.
4. **N'appeler aucun service tiers** : ni police, ni script, ni mesure d'audience, sans en avoir décidé avant.
5. **Ne rien mettre de privé dans le dépôt** : il est public, et GitHub Pages sert aussi ses fichiers.

### Ajouter un badge

1. Ajoute-le dans le bon monde de `W`, avec un nouvel `id` et son sprite.
2. Ajoute ses textes dans `TR.en.b` et `TR.pt.b`.
3. Mets à jour les tableaux des parties 3 et 4 de ce document.
4. Vérifie la liste ci-dessous.

### Vérifier avant de publier

- [ ] La page s'ouvre sans erreur dans la console.
- [ ] Les trois langues s'affichent, sans texte manquant.
- [ ] Cocher toutes les étapes donne le badge, et il est toujours là après un rechargement.
- [ ] Exporter, remettre à zéro puis importer redonne la même partie.
- [ ] Rien ne déborde à 360 px de large.

Une fusion dans `main` met le site public à jour.

## 8. La suite

**À faire**

- Vérifier le site en ligne.
- Réserver et brancher `layerzup.com`, de préférence avant de partager le lien : la progression est liée à l'adresse du site.
- Faire relire les textes portugais par un maker brésilien.
- Choisir une licence pour le code. Sans licence, personne n'a le droit de le réutiliser.

**Idées, non décidées**

- Des photos de vraies impressions et un logo.
- D'autres badges.
- Une version 2 avec comptes, synchronisation entre appareils et profils à partager, seulement si le site trouve son public. Elle demanderait un serveur et la gestion des données personnelles (RGPD).
