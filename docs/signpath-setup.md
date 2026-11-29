# SignPath — configuration des variables et secrets

Pour activer la signature SignPath dans le workflow `release.yml`, configurer dans
GitHub → Settings → Secrets and variables → Actions :

Variables (repo variable) :
- `SIGNPATH_ORGANIZATION_ID` — identifiant de l'organisation SignPath.

Secrets (repo secret) :
- `SIGNPATH_API_TOKEN` — jeton API SignPath.

Optionnel (fallback PFX) :
- `CODE_SIGNING_PFX`, `CODE_SIGNING_PASSWORD`.

Le workflow valide le version input (semver x.y.z) et publie un tag `vX.Y.Z`.
