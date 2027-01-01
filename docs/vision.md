# Vision du fork

Validée par Axel le 2027-01-01.

## Pour qui, quel problème

Ce fork est l'outil personnel d'Axel pour piloter ses agents de code. Paseo fait ce dont il a besoin, mais son interface expose beaucoup de fonctions qu'il n'utilise pas et son apparence ne lui convient pas. Le fork garde le moteur de Paseo et change ce qu'Axel voit : moins de choses à l'écran, et une interface épurée et translucide.

## Ce qu'on construit

Une surcouche posée sur Paseo, pas une réécriture.

- **Cible** : l'app desktop sous Windows 11, connectée par Tailscale au daemon qui tourne sur la machine Linux d'Axel.
- **Fonctions gardées** : agents (Claude, Codex, OpenCode), workspaces et worktrees, terminaux, git et pull requests GitHub, fichiers, planifications, usage et quotas, navigateur intégré, plugins (le thème en dépend).
- **Fonctions masquées** : voix et dictée, relais distant, hub, serveur MCP externe, hôtes connectés, providers non utilisés, galerie de plugins, changelog et onboarding de l'amont.
- **Apparence** : fond translucide natif de Windows 11 derrière la barre latérale, surfaces de lecture presque opaques, filets fins à la place des traits, accent réservé au focus. Première inspiration : le thème « J3 Glass » de `jeremy-prt/j3-code`. La direction précise reste à définir avec Axel avant le jalon d'habillage.

## La contrainte qui commande tout

Le fork continue de recevoir les mises à jour de l'amont, qui fait environ 1 700 commits par mois. Chaque fichier de l'amont supprimé ou réécrit devient un conflit à chaque fusion. Donc :

- On ne supprime aucun fichier de l'amont. On masque, par la configuration du daemon et par un fichier du fork consulté à quelques points d'entrée.
- Les changements vivent d'abord hors des fichiers de l'amont (plugin de thème, fichiers ajoutés), sinon dans des fichiers que l'amont modifie rarement.
- On fusionne les versions stables de l'amont, pas chaque commit. Un registre liste chaque personnalisation avec un repère, et un script échoue si un repère disparaît après une fusion.
- `main` reste le miroir de l'amont. Le fork vit sur la branche `axel`.

## À quoi on verra que c'est réussi

- Axel utilise le fork au quotidien à la place de l'app officielle.
- Aucune fonction masquée n'apparaît dans la barre latérale, les réglages, le composer ou la palette de commandes.
- Une version stable de l'amont se fusionne en moins d'une heure, sans perdre une personnalisation.
- Le texte reste lisible sur le fond translucide : contraste d'au moins 4,5 pour 1 sur les surfaces de lecture.

## Ce qui est exclu

- iOS, Android, macOS et Linux desktop. Le code reste en place, on ne le construit pas et on ne le redessine pas.
- Alléger le dépôt en supprimant du code de l'amont.
- Réorganiser le composer, les en-têtes ou les onglets. La question sera reposée après le jalon d'habillage, au vu du résultat.
- Reverser des changements à l'amont, publier le fork, ou le distribuer à d'autres.

## Ce qu'Axel assume

- Le dépôt reste aussi gros que celui de l'amont.
- Les fonctions masquées restent dans le binaire.
- Le rendu translucide ne se voit que sur Windows 11 : cette machine Linux ne peut pas le montrer, et c'est Axel qui le juge sur son poste.

## Point ouvert

- La direction visuelle détaillée : palette, clair et sombre ou sombre seul, typographie.
