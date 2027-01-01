# Règles du fork

Validé par Axel le 2027-01-01. Un agent ne modifie pas ce fichier sans son accord.

Ce dépôt est le fork personnel d'Axel de [getpaseo/paseo](https://github.com/getpaseo/paseo). Le but et les jalons sont dans [docs/vision.md](../docs/vision.md) et [docs/jalons.md](../docs/jalons.md) : lis-les avant toute tâche. En cas de contradiction avec le `CLAUDE.md` racine, qui vient de l'amont, ce fichier l'emporte.

## Ce qu'un agent ne peut pas deviner

- **Le fork fusionne les versions stables de l'amont**, qui fait environ 1 700 commits par mois. Tout changement dans un fichier de l'amont est un conflit futur. C'est la contrainte qui prime sur toutes les autres.
- **Cible unique : l'app desktop Electron sous Windows 11**, connectée par Tailscale au daemon de cette machine Linux. iOS, Android, macOS et Linux desktop ne sont ni construits ni redessinés.
- **Cette machine ne peut pas afficher le rendu Windows.** Le fond translucide se juge sur le poste d'Axel. Ne déclare jamais un rendu « vérifié » depuis ici.
- **Usage personnel** : pas de publication, pas de contribution à l'amont.

## Branches

- `main` est le miroir de l'amont. Personne n'y commite.
- `axel` est la branche du fork. Seul Axel y merge.
- Un chantier vit sur `release/<but>`, partie de `axel`. Les tâches partent de `origin/release/<but>` sur des branches `<type>/<slug>`.

## Où mettre un changement

Dans cet ordre de préférence. Descends d'un cran seulement si le précédent ne suffit pas, et dis pourquoi dans la PR.

1. La configuration du daemon ou un plugin local : aucun fichier de l'amont touché.
2. Un fichier ajouté, dans `fork/` ou à côté du code qu'il complète.
3. Une retouche de quelques lignes dans un fichier que l'amont modifie rarement. Vérifie avec `git log --since="90 days ago" --oneline -- <fichier> | wc -l`.
4. Une retouche dans un fichier que l'amont modifie souvent : seulement avec l'accord d'Axel.

Règles qui en découlent :

- **Ne supprime, ne renomme et ne déplace aucun fichier de l'amont.** On masque une fonction, on ne la retire pas.
- **Ne reformate pas et ne réordonne pas** le code de l'amont autour d'une retouche.
- **Toute retouche dans un fichier de l'amont est inscrite au registre du fork**, avec son fichier et un repère. Le registre et son vérificateur sont livrés au jalon 1 ; d'ici là, liste les retouches dans la description de la PR.
- **Garde les `testID` et les noms accessibles** : les tests e2e de l'amont en dépendent.

## Zones sensibles

- **Le daemon sur le port 6767 héberge les agents en cours, dont le tien.** Ne le redémarre jamais. Le développement passe par le daemon de dev (port 6768, `.dev/paseo-home`).
- **Les mises à jour automatiques** du daemon et du desktop pointent vers l'amont tant que le jalon 1 n'est pas livré : ne les déclenche pas.
- **`packages/protocol`** : aucun changement du fork. Le protocole doit rester celui de l'amont.
- **Fichiers que l'amont modifie plusieurs fois par semaine**, à ne pas toucher sans accord : `packages/app/src/app/_layout.tsx`, `composer/index.tsx`, `composer/input/`, `components/left-sidebar.tsx`, `panels/agent-panel.tsx`, `agent-stream/view.tsx`, `packages/desktop/src/main.ts`, et les trois gros fichiers du serveur (`session.ts`, `websocket-server.ts`, `agent/agent-manager.ts`).
- **Le disque** : chaque worktree demande environ 2,6 Go de dépendances. Pas plus de trois worktrees installés à la fois.

## Commandes de vérification

Toutes ont été vues passer sur cette machine le 2027-01-01, depuis la racine du dépôt. Elles rendent un code de sortie.

Le build du serveur dépasse la mémoire par défaut de Node sur cette machine. Exporte d'abord :

```bash
export NODE_OPTIONS=--max-old-space-size=8192
```

| Commande                                                    | Ce qu'elle vérifie                                     | Durée             |
| ----------------------------------------------------------- | ------------------------------------------------------ | ----------------- |
| `npm ci`                                                    | installe les dépendances d'un worktree neuf            | quelques minutes  |
| `npm run format:check`                                      | format, sur tout le dépôt                              | 7 s               |
| `npm run lint`                                              | lint, sur tout le dépôt                                | 19 s              |
| `npm run build:server && npm run build:app-deps`            | construit les `dist` dont le typecheck a besoin        | 2 min             |
| `npm run typecheck`                                         | types de tous les paquets ; exige les builds ci-dessus | 67 s              |
| `cd packages/<paquet> && npx vitest run <fichier> --bail=1` | un fichier de tests                                    | quelques secondes |

- `npm run format -- <fichiers>` corrige le format.
- Ne lance jamais la suite de tests complète en local : un fichier à la fois, ceux que ta tâche touche.
- `node --test scripts/ci-workflow.test.mjs` a besoin de `ruby`, absent de cette machine : 6 de ses 54 tests y échouent pour cette raison. Il se juge en CI.

## Langue

Les documents du fork (`docs/vision.md`, `docs/jalons.md`, `docs/contrats/`, `fork/`) sont en français. Le code, ses commentaires et les messages de commit suivent l'usage de l'amont : en anglais.
