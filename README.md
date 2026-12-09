# ovh-email-list

Interface de gestion des redirections email OVH (listes de diffusion par domaine).

## Prérequis

Node (voir `.nvmrc`) et pnpm, qui bascule tout seul sur la version du champ `packageManager`.

```bash
nvm use
pnpm install
```

## Configuration

Variables d'environnement, dans `.env.local` en dev :

| Variable           | Rôle                                                    |
| ------------------ | ------------------------------------------------------- |
| `OVH_ENDPOINT`     | Endpoint API OVH (défaut `ovh-eu`)                      |
| `OVH_APP_KEY`      | Application key OVH                                     |
| `OVH_APP_SECRET`   | Application secret OVH                                  |
| `OVH_CONSUMER_KEY` | Consumer key OVH                                        |
| `BASIC_AUTH_USER`  | Identifiant de connexion (défaut `admin`)               |
| `BASIC_AUTH_HASH`  | Hash du mot de passe, généré par `pnpm make-hash <mdp>` |
| `COOKIE_SECRET`    | Secret de signature du cookie de session                |
| `APP_DOMAIN`       | Domaine du cookie (défaut `localhost`)                  |

## Scripts

```bash
pnpm dev        # serveur de dev
pnpm build      # build de prod (avec typecheck)
pnpm start      # serveur de prod
pnpm lint       # Biome
pnpm format     # Biome avec corrections
pnpm typecheck  # tsc
```
