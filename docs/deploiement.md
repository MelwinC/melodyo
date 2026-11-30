# Déploiement de Melodyo

Production : **https://melodyo.nay.sh**, hébergé sur le NAS (Docker, derrière Traefik + CrowdSec).
`melodyo.melwinchenu.fr` redirige (308) vers ce domaine.

## Publier une version

```bash
npm version patch        # ou minor / major : met à jour package.json, commit + tag vX.Y.Z
git push --follow-tags   # pousse le commit ET le tag : c'est le tag qui déclenche la mise en production
```

Un simple push sur `main` (ou une pull request) ne lance que les vérifications, jamais de déploiement.

## Garde-fous

| Où | Quand | Quoi |
|---|---|---|
| Poste (husky) | pre-commit | ESLint + secretlint sur les fichiers modifiés, tests (couverture 100 %) |
| Poste (husky) | pre-push | lint complet, build, `npm audit` (prod, niveau high) |
| GitHub `ci.yml` | push `main`, PR, et avant chaque release | lint, tests, build, `npm audit`, gitleaks (historique complet) |
| GitHub `codeql.yml` | push `main`, PR | analyse de sécurité CodeQL (security-extended) |
| GitHub `release.yml` | tag `vX.Y.Z` | ci.yml + tag = version de package.json + image Docker + scan Trivy (bloque sur CRITICAL corrigeable) + déploiement + vérification publique + release GitHub |

## Chaîne de déploiement (release.yml)

1. Construit l'image `melodyo:X.Y.Z` et la scanne (Trivy).
2. Rejoint le réseau Tailscale avec un nœud éphémère `tag:ci` (secrets `TS_OAUTH_CLIENT_ID` / `TS_OAUTH_SECRET`).
3. Envoie l'image (`docker save | gzip`) au récepteur du NAS (`DEPLOY_URL`, joignable uniquement via Tailscale),
   signée en HMAC-SHA256 avec `DEPLOY_HMAC_SECRET` sur « version, horodatage, sha256 du fichier » (fenêtre ±5 min, anti-rejeu).
4. Le NAS charge l'image, passe `MELODYO_TAG` à la nouvelle version, redémarre l'appli et vérifie `/healthz` ;
   en cas d'échec, il revient automatiquement à la version précédente. Il garde les 3 dernières versions.
5. Vérifie `https://melodyo.nay.sh/healthz` depuis Internet, puis publie la release GitHub (notes générées).

## Revenir à une version précédente

Republier un tag n'est pas possible (les tags sont immuables) : corriger puis publier une nouvelle version,
ou sur le NAS : `MELODYO_TAG=<version précédente>` dans `/volume1/docker/melodyo/.env` puis `docker compose up -d app`.

## Dépendances à scripts d'installation

npm 11.19+ bloque les scripts d'installation des paquets non approuvés. `package.json > allowScripts` autorise
uniquement `@embedded-postgres/*` (PostgreSQL embarqué des tests), version par version. Après une mise à jour
d'`embedded-postgres` : `npm install-scripts approve @embedded-postgres/<plateforme>` pour la nouvelle version.
