# Contrat : chaine

Chantier du jalon 0 de [docs/jalons.md](../jalons.md). Branche : `release/chaine`, partie de `axel`.

## But

Une PR du fork passe par un worker, une CI propre au fork, un reviewer et le merge, sans dépendre des secrets ni des services de l'amont.

## Pourquoi

Tous les jalons suivants reposent sur cette chaîne. La CI de l'amont ne convient pas au fork : elle consomme environ 200 minutes de runner par PR, se déclenche sur toute branche `release/**`, et plusieurs de ses workflows exigent des secrets que le fork n'a pas.

## Contraintes

- Les règles de [fork/CLAUDE.md](../../fork/CLAUDE.md) s'appliquent.
- Aucun fichier de `.github/workflows/` venu de l'amont n'est modifié, supprimé ou renommé. La CI du fork est un fichier ajouté : `.github/workflows/fork-ci.yml`.
- Les workflows de l'amont sont désactivés dans les réglages GitHub du fork, pas dans le dépôt.
- La CI du fork lance les commandes de vérification de `fork/CLAUDE.md`, avec la même option de mémoire, sur un runner `ubuntu-latest`.
- Aucun secret dans le workflow, les PR ou les logs.

## Exclu

- Le build de l'installeur Windows (jalon 1).
- Les tests Playwright (jalon 2) et toute suite de tests complète.
- Le registre des personnalisations et son vérificateur (jalon 1).
- Toute modification du code du produit.

## Fini quand

| #   | Critère                                                                                        | Commande                                                                                       | Attendu                                  |
| --- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------- |
| 1   | La CI du fork se déclenche sur les PR vers `axel` et `release/**`, et sur les push vers `axel` | `gh run list -R axel68759/paseo --workflow fork-ci.yml --limit 1 --json event -q '.[0].event'` | `pull_request`                           |
| 2   | Elle lance format, lint, builds, typecheck et `node --test scripts/ci-workflow.test.mjs`       | `gh run view <id> -R axel68759/paseo --json jobs`                                              | une étape par commande, toutes `success` |
| 3   | Elle passe sur la PR de tâche                                                                  | `gh pr checks <n> -R axel68759/paseo`                                                          | code de sortie 0                         |
| 4   | Elle dure moins de 20 minutes                                                                  | durée du run de la PR de tâche                                                                 | < 20 min                                 |
| 5   | Aucun workflow de l'amont ne tourne sur cette PR                                               | `gh pr checks <n> -R axel68759/paseo`                                                          | seuls des checks de `fork-ci.yml`        |
| 6   | Aucun fichier de l'amont n'est modifié par le chantier                                         | `git diff --name-status origin/axel...origin/release/chaine`                                   | uniquement des lignes `A`                |
| 7   | Un reviewer a rendu CONFORME sur la PR de tâche                                                | commentaire « Revue n° <tour> » sur la PR                                                      | CONFORME                                 |
| 8   | La PR de tâche est mergée dans `release/chaine`                                                | `gh pr list -R axel68759/paseo --state merged --base release/chaine`                           | 1 PR                                     |

Les objectifs du jalon 0 qui dépendent des réglages GitHub (branche par défaut, protection de `axel`, remote `upstream` du clone) ne sont pas des critères de ce chantier : seul Axel a les droits d'administration du dépôt.

## Plafond de temps

Une journée. Au-delà, retour vers Axel avec ce qui bloque.

## Revenir vers Axel si

- Les Actions GitHub ne peuvent pas tourner sur le fork.
- Le critère 4 ne peut être tenu qu'en retirant une des commandes du critère 2.
- `scripts/ci-workflow.test.mjs` échoue en CI à cause du fichier ajouté, ce qui obligerait à modifier un fichier de l'amont.
