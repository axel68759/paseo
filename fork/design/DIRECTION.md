# Paseo sous Windows 11 · Direction visuelle

Axel a validé le 1er janvier 2027 la fidélité à **J3 Glass** comme cible du fork. Le bureau flouté doit rester perceptible de gauche à droite, y compris derrière les réponses. La conversation et le volet droit se détachent par un voile clair. La barre latérale laisse voir directement le verre sombre.

Ouvrir [le comparatif autonome](maquettes/02-j3.html). La touche **2** affiche la référence à 38 s de la [vidéo de Jeremy](https://x.com/worlz_/status/2138319201064419771), **1** la transposition à Paseo et **3** l’ancienne piste Fumé. En cas d’écart visuel, suivre la vidéo et le [thème J3 Glass de référence](https://github.com/jeremy-prt/j3-code/blob/11ab8cac29a5983aea6185e6922d11e2e7a9212c/j3/themes/j3-verre.json), sous réserve des contraintes de lisibilité et des fonctions de Paseo.

Le périmètre se limite à Electron sous Windows 11, en sombre. Conserver les contrôles natifs Windows. Le fond de la maquette est simulé, les données sont illustratives et le micro doit disparaître conformément à la [vision du fork](../../docs/vision.md). Axel a validé la cible visuelle. L’acceptation du rendu natif sur son poste reste à faire.

## Ordre de livraison

| Étape | Résultat attendu | Limite |
| --- | --- | --- |
| Jalon 3 des [jalons actuels](../../docs/jalons.md) | Plugin sombre, Acrylic visible derrière la barre latérale, surfaces de lecture sûres, menus opaques | Conserver l’organisation actuelle et les réglages utilisateur |
| Extension proposée du jalon 3 | Même matériau derrière le chat et le volet droit, deux panneaux espacés de 6 px | Isoler les retouches qui retirent les fonds opaques. Si le contraste ou les points d’accroche échouent, garder la palette opaque sur les zones concernées |
| Jalon 4 à planifier | Reprendre la composition de la vidéo, zone par zone | Avant d’engager les changements de structure, relever la durée d’une fusion de l’amont et les conflits sur les fichiers déjà retouchés |

La cible étend le verre au-delà du premier jalon. Une barre latérale translucide seule constitue une étape intermédiaire. Le découpage proposé laisse les critères de livraison existants en vigueur.

## Palette du plugin

Utiliser [j3-glass.json](j3-glass.json) comme contribution de thème locale, identifiant `paseo-j3-glass`, apparence `dark`. Les valeurs opaques servent aussi au démarrage et lorsque la transparence est indisponible. Le fichier décrit les couleurs du thème, le worker doit encore les intégrer au plugin.

| Clé | Hex | Usage |
| --- | --- | --- |
| background | `#33312E` | Lecture et fond de repli |
| foreground | `#F1EFEC` | Texte principal, envoi actif |
| raised | `#211F1D` | Menus et fenêtres de dialogue |
| control | `#3E3B37` | Champs et contrôles |
| border | `#FFFFFF13` | Filet blanc à environ 7,5 % |
| accent | `#68A9EE` | Accent sémantique du plugin |
| mutedForeground | `#D0CCC6` | Métadonnées et texte indicatif |
| ring | `#68A9EE` | Focus clavier |
| sidebar | `#181716` | Barre latérale opaque |
| sidebarHover | `#262422` | Survol opaque |
| sidebarSelected | `#35322F` | Sélection opaque |
| surface3 | `#413E3B` | Bulle opaque |
| surface4 | `#47443F` | Contrôle surélevé |
| foregroundExtraMuted | `#BDB9B4` | Texte tertiaire adapté à Paseo |

Réserver le bleu au focus. Garder les couleurs fonctionnelles des états, du code et des diffs. Vérifier les usages dérivés dans [la conversion du plugin](../../packages/app/src/plugins/themes/palette.ts). Paseo réemploie `foregroundExtraMuted` au survol et à la sélection. Sur le verre, passer ces libellés en `foreground` si nécessaire. Éviter le bleu en texte courant, son contraste sur `surface4` atteint seulement 3,92:1.

## Composition du verre

1. Appliquer **Acrylic** à la fenêtre Electron via `setBackgroundMaterial("acrylic")`. Isoler ce comportement dans le desktop Windows du fork, uniquement avec ce thème. Prévoir le retour au fond opaque lorsque le thème change ou que le matériau est indisponible.
2. Sur le fond natif flouté, poser une seule teinte `rgba(24,22,20,0.54)` pour reproduire J3 sur fond sombre. La barre latérale et les espaces entre panneaux partagent cette teinte. Les 54 % décrivent l’opacité de la couleur, pas la force du flou.
3. Sur chacun des deux panneaux, appliquer `rgba(255,247,236,0.085)`. Ajouter les trois dégradés radiaux du thème source, du premier plan vers le fond. Éclaircir en haut à droite avec `#FFF7EB` à 6 % au point 85 % × 25 %, assombrir en haut à gauche avec du noir à 16 % au point 15 % × 5 %, puis en bas avec `#1C1408` à 22 % au point 50 % × 105 %. Chaque dégradé devient transparent à 70 % de son rayon.
4. Laisser les en-têtes et la liste des messages transparents à l’intérieur du panneau. Éviter les couches de teinte répétées. Dessiner un filet intérieur de 1 px avec `border`. Garder les panneaux sans ombre.
5. Garder opaques les menus, infobulles, sélecteurs, suggestions, modales, blocs de code, diffs, terminaux et surfaces de lecture en repli. Sur les menus, rayon 12 px, filet blanc à 10 % et ombre `0 14px 40px -10px rgba(0,0,0,0.60)`. Assombrir l’application derrière les modales.

Le plugin fournit la palette. Pour le verre, cibler les conteneurs Electron avec des `testID` stables et enregistrer chaque point d’accroche dans le registre du fork. Vérifier chaque fond entre la fenêtre et la liste de messages. Ne jamais rendre toutes les occurrences de `background` transparentes. Une barre latérale superposée doit encore masquer le contenu derrière elle. Éviter les sélecteurs fondés sur l’ordre des enfants et les classes générées de l’amont.

## Dimensions et typographie

Valeurs à l’échelle 100 %. Réutiliser les constantes de [theme.ts](../../packages/app/src/styles/theme.ts) localement. Les tailles spécifiques à J3 restent limitées à leurs composants. Respecter les réglages d’apparence, notamment la taille du texte.

| Élément | Cible | Correspondance Paseo |
| --- | --- | --- |
| Fenêtre | 16 px dans la référence, coins natifs sous Windows | `BORDER_RADIUS["2xl"]` pour la simulation |
| Panneaux et projet actif | Rayon 12 px | `BORDER_RADIUS.xl` |
| Lignes | Rayon 8 px | `BORDER_RADIUS.lg` |
| Gouttière et marge extérieure des panneaux | 6 px | `SPACING[1.5]` |
| Retrait des lignes, intérieur de la capsule | 8 px | `SPACING[2]` |
| Cadre du projet, espace entre lignes | 4 px et 2 px | `SPACING[1]` et `SPACING[0.5]` |
| Filets et icônes | 1 px, icônes 16 px au trait de 1,5 px | `BORDER_WIDTH[1]`, `ICON_SIZE.md`, `ICON_STROKE_WIDTH` |
| Interface | Police système Windows, Segoe UI en repli | `DEFAULT_UI_FONT_STACK`. Geist sert à la maquette |
| Conversation | 14 px, interligne 21 px, graisse 500, emphase 700 | `FONT_SIZE.base`, interligne local × 1,5, `FONT_WEIGHT.medium` et `bold`. Garder `FONT_SIZE.content` à 15 ailleurs |
| Liste des fils | 13 px, ligne de 30 px | Valeurs locales |
| Métadonnées et code | 12 px, code en graisse normale | `FONT_SIZE.sm`, `FONT_SIZE.code`, `DEFAULT_MONO_FONT_STACK`, `FONT_WEIGHT.normal` |
| Bulle, capsule, boutons | Rayons 18 et 23 px, boutons ronds de 30 px | Rayons locaux, `BORDER_RADIUS.full` sur les boutons |

## Structure visée au jalon 4

- **Projets, 2 à 11 s.** Une ligne par fil avec titre, temps et fournisseur. Regrouper par projet, indenter les sous-fils et encadrer le groupe actif d’un filet blanc à 8,5 % sur blanc à 3 %. Distinguer la ligne courante par un fond blanc à 10 %. Conserver l’accès aux états des agents, aux épingles et aux actions groupées.
- **En-tête, 38 s.** Réunir projet et conversation dans un fil d’Ariane sur une seule ligne. Préserver la navigation entre agents et l’accès aux terminaux avant de retirer une rangée d’onglets.
- **Conversation, 26 à 30 s.** Bulle utilisateur à droite sur blanc à 6,5 %, réponses sans carte. Résumer le travail dans une ligne dépliable avec durée et miniatures disponibles. Laisser les demandes d’autorisation visibles et les détails consultables.
- **Saisie, 22 à 26 s.** Capsule de 46 px au repos, extensible en hauteur. Placer le bouton plus à gauche et l’envoi blanc à droite. Sous la capsule, aligner environnement et branche à gauche, modèle et permissions à droite. Fond noir à 14 %, filet blanc à 6,5 %, porté à 14 % au focus avec repère clavier bleu. Faire disparaître les messages de 32 px avant le bord supérieur à 8 px sous ce bord, selon la hauteur réelle de la saisie. Réserver assez d’espace pour lire entièrement le dernier message. En mode multiligne ou sans masque fiable, utiliser un fond opaque `#272522`.
- **Volet droit, 15 à 20 s.** Présenter environnement, changements Git, usage et contexte. Garder accessibles fichiers, diffs, navigateur et terminal. Onglets de 28 px, rayon 14 px, sélection blanche à 10 %. Les statistiques machine, l’archivage groupé et la visionneuse de la vidéo nécessitent une vérification fonctionnelle distincte. Masquer les données indisponibles.

## Contrastes et recette

Rapports calculés en sRGB selon la luminance relative WCAG, arrondis à deux décimales. Chaque valeur compare le texte indiqué au fond de la ligne. Les mesures portent sur la palette et des compositions simulées.

| Fond | Principal | Secondaire | Tertiaire |
| --- | ---: | ---: | ---: |
| background | 11,30 | 8,11 | 6,65 |
| raised | 14,31 | 10,27 | 8,42 |
| control | 9,70 | 6,97 | 5,71 |
| sidebar | 15,60 | 11,20 | 9,18 |
| sidebarHover | 13,48 | 9,67 | 7,93 |
| sidebarSelected | 11,10 | 7,97 | 6,53 |
| surface3 | 9,26 | 6,64 | 5,44 |
| surface4 | 8,45 | 6,06 | 4,97 |
| Panneau sur blanc, teinte 54 % | 2,71 | 1,95 | 1,60 |
| Panneau sur blanc, teinte 92 % | 8,24 | 5,92 | 4,85 |
| Bulle sur ce panneau à 92 % | 6,82 | 4,89 | 4,01 |

Pour reproduire les trois dernières lignes, composer sur blanc la teinte sombre, le voile à 8,5 %, puis le maximum du dégradé clair à 6 %, sans les deux dégradés sombres. Ajouter le blanc à 6,5 % pour la bulle. Le fond natif réel peut différer.

**Seuil de livraison de 4,5:1 pour chaque texte de lecture.** Réserver les 54 % aux cas où le contraste du fond composé est vérifié. Pour un fond inconnu, tester une teinte de sécurité à 92 % avec texte principal ou secondaire dans les bulles. Cette valeur est une proposition technique. Si le seuil reste incertain, utiliser le repli opaque de la zone. Ne pas supposer que l’application connaît la luminosité du bureau.

Avant livraison, vérifier les points suivants.

- Tester la palette et les états dérivés, y compris survol, sélection, texte indicatif et focus. Tester les options de fenêtre et les points d’accroche après fusion de l’amont.
- Sur Windows 11, comparer avec l’image à 38 s sur bureau sombre, blanc et contrasté, fenêtre normale puis maximisée. Vérifier les trois colonnes, le redimensionnement et le repli sans transparence.
- Faire défiler une réponse longue, passer à une saisie multiligne, ouvrir suggestions et modale, puis naviguer au clavier. Aucun texte sous-jacent ne doit gêner la lecture.
- Vérifier les tests ciblés des zones touchées et la suite Playwright en CI. Obtenir l’accord écrit d’Axel sur l’installeur Windows pour clore le jalon.
