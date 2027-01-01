# Jalons du fork

Validés par Axel le 2027-01-01. Voir [vision](vision.md).

Les commandes marquées « à écrire » n'existent pas encore : les créer fait partie du jalon. Aucune commande de cette page n'a encore été lancée sur ce clone.

## Jalon 0 : la chaîne marche

Livre : un fork sur lequel une PR passe par un worker, la CI, un reviewer et le merge.

| Objectif                                              | Vérification                                                                 | Attendu                             |
| ----------------------------------------------------- | ---------------------------------------------------------------------------- | ----------------------------------- |
| Le remote amont est configuré                         | `git remote get-url upstream`                                                | `https://github.com/getpaseo/paseo` |
| La branche `axel` est la branche par défaut du fork   | `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`             | `axel`                              |
| La CI du fork tourne sans les secrets de l'amont      | `gh run list --branch axel --limit 1 --json conclusion -q '.[0].conclusion'` | `success`                           |
| La CI d'une PR dure moins de 20 minutes               | durée du run de la première PR                                               | < 20 min                            |
| `axel` est protégée : PR obligatoire, CI verte exigée | `gh api repos/axel68759/paseo/branches/axel/protection`                      | code de sortie 0                    |
| Une première PR minimale est mergée                   | `gh pr list --state merged --base axel --limit 1`                            | 1 PR                                |

## Jalon 1 : le fork est sûr et se met à jour

Livre : une app desktop Windows installable qui ne peut pas être remplacée par l'app officielle, et une procédure de fusion de l'amont.

| Objectif                                                          | Vérification                                                      | Attendu                                             |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------- |
| Le desktop ne publie plus vers l'amont                            | `grep -c "owner: getpaseo" packages/desktop/electron-builder.yml` | `0`                                                 |
| Le daemon ne s'installe plus depuis le paquet npm de l'amont      | test unitaire de la mise à jour du daemon (à écrire)              | passe                                               |
| L'app a sa propre identité (nom, identifiant, dossier de données) | test sur la config de build (à écrire)                            | passe                                               |
| La CI produit un installeur Windows                               | artefact du workflow desktop sur `axel`                           | 1 fichier `.exe`                                    |
| Chaque personnalisation est enregistrée et vérifiée               | `node fork/verifier.mjs` (à écrire)                               | code de sortie 0                                    |
| Une version stable de l'amont se fusionne à blanc                 | `fork/fusion-amont.sh --a-blanc <tag>` (à écrire)                 | code de sortie 0, vérificateur et typecheck passent |

## Jalon 2 : l'interface ne montre que ce qui sert

Livre : la même app, sans les fonctions qu'Axel n'utilise pas.

| Objectif                                                                                                                                                    | Vérification                                                  | Attendu          |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- | ---------------- |
| Voix et dictée absentes du composer et des réglages                                                                                                         | test Playwright du fork (à écrire)                            | passe            |
| Relais distant, hub, serveur MCP externe, hôtes connectés, galerie de plugins, changelog de l'amont absents de la navigation, des réglages et de la palette | même test                                                     | passe            |
| Seuls Claude, Codex et OpenCode sont proposés à la création d'un agent                                                                                      | même test                                                     | passe            |
| Planifications, usage et navigateur intégré toujours accessibles                                                                                            | même test                                                     | passe            |
| Le masquage tient dans un fichier du fork et des retouches enregistrées                                                                                     | `node fork/verifier.mjs`                                      | code de sortie 0 |
| Les tests existants des zones touchées passent                                                                                                              | `npx vitest run <fichier> --bail=1` sur chaque fichier touché | passe            |

## Jalon 3 : l'habillage

Livre : l'apparence épurée et translucide sur Windows 11. Avant ce jalon, la direction visuelle est fixée avec Axel.

| Objectif                                                                                         | Vérification                                                                                   | Attendu           |
| ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- | ----------------- |
| Un thème du fork est installé par plugin local                                                   | `paseo plugin list` sur le daemon de dev                                                       | le thème apparaît |
| Le texte est lisible sur les surfaces de lecture                                                 | test de contraste sur la palette du fork (à écrire, sur le modèle de `theme-contrast.test.ts`) | ≥ 4,5 pour 1      |
| La fenêtre Windows utilise le matériau translucide natif                                         | test unitaire des options de fenêtre (à écrire)                                                | passe             |
| Le fond translucide est visible derrière la barre latérale, les menus et modales restent opaques | test de fumée sur les points d'accroche du CSS (à écrire)                                      | passe             |
| Les tests e2e existants passent encore                                                           | suite Playwright de la CI                                                                      | verte             |
| Axel juge le rendu sur son poste                                                                 | validation d'Axel sur l'installeur du jalon                                                    | accord écrit      |

Le dernier objectif n'est pas vérifiable par une machine : le flou natif ne se capture pas de façon fiable en CI.

## Jalon 4 : la structure (à décider)

Réorganiser le composer, les en-têtes ou la barre latérale. On le décide après le jalon 3, avec deux chiffres en main : le temps réel d'une fusion de l'amont, et le nombre de conflits qu'elle a causés dans les fichiers déjà retouchés.
