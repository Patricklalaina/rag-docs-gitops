# rag-docs-gitops

Desired state of the [RAG-Docs API](https://github.com/Patricklalaina/rag-docs) on Render. **This repository is the source of truth**: what `render.yaml` says is what runs.

```
rag-docs (app)                         rag-docs-gitops (this repo)                Render
──────────────                         ───────────────────────────                ──────
push main → tests → image sha-abc1234 → commit "deploy: sha-abc1234" → reconcile → deploy hook + imgURL
                                                                               → wait for /health version = abc1234
```

- **Release:** the app CI commits the new image tag here. Nobody deploys by hand.
- **Rollback:** `git revert <deploy commit> && git push`. The reconcile workflow redeploys the previous image.
- **Config change** (env values, plan…): edit `render.yaml` and push; Render's Blueprint sync applies it.
- **History:** `git log` = every deployment, with a link to the source commit.

---

# Mise en place (une seule fois)

L'ordre compte : l'image doit exister avant que Render puisse la déployer.

### 1. Neon : activer pgvector
Dans le **SQL Editor** de ton projet Neon :
```sql
CREATE EXTENSION IF NOT EXISTS vector;
```
(L'API le fait aussi au démarrage, mais c'est plus sûr de le faire une fois à la main.) Copie l'URL de connexion **sans pooling** (pas de `-pooler` dans l'hôte), avec `?sslmode=require`.

### 2. Créer les deux dépôts GitHub
- `rag-docs` : le code de l'application.
- `rag-docs-gitops` : ce dépôt.

Pousse d'abord `rag-docs-gitops`, puis `rag-docs`.

### 3. Jeton pour que la CI écrive dans ce dépôt
GitHub → **Settings** (du compte) → **Developer settings** → **Fine-grained tokens** → **Generate new token** :
- Repository access : **Only select repositories** → `rag-docs-gitops`
- Permissions : **Contents → Read and write**

Puis dans le dépôt **rag-docs** → **Settings** → **Secrets and variables** → **Actions** :
- Secret `GITOPS_TOKEN` = ce jeton
- Variable `GITOPS_REPO` = `Patricklalaina/rag-docs-gitops`

### 4. Premier build
Pousse sur `main` dans `rag-docs` (ou relance le workflow **CI/CD**). À la fin :
- l'image `ghcr.io/patricklalaina/rag-docs:sha-xxxxxxx` existe ;
- un commit `deploy(rag-docs-api): sha-xxxxxxx` apparaît ici.

Le workflow **Reconcile** de ce dépôt affiche un avertissement « RENDER_DEPLOY_HOOK is not set yet » : c'est normal à ce stade.

### 5. Rendre l'image publique
GitHub → ton profil → **Packages** → `rag-docs` → **Package settings** → **Change visibility** → **Public**. Render peut alors la télécharger sans identifiants.

### 6. Créer le service sur Render
Render → **New** → **Blueprint** → choisis **rag-docs-gitops**. Render demande :
- `DATABASE_URL` : l'URL Neon de l'étape 1
- `OPENROUTER_API_KEY` : ta clé OpenRouter

`ADMIN_API_KEY` est généré automatiquement : tu le trouveras dans **rag-docs-api** → **Environment** (c'est la clé pour envoyer des documents).

### 7. Brancher la réconciliation
Dans Render → **rag-docs-api** → **Settings** → **Deploy Hook** : copie l'URL.
Dans ce dépôt → **Settings** → **Secrets and variables** → **Actions** :
- Secret `RENDER_DEPLOY_HOOK` = l'URL du deploy hook
- Variable `SERVICE_URL` = l'adresse du service (ex. `https://rag-docs-api.onrender.com`, sans `/` final)

### 8. Vérifier la boucle complète
Fais un petit changement dans `rag-docs` et pousse. Tu dois voir, dans l'ordre :
1. **rag-docs** → CI/CD : `test` → `image` → `promote` ✅
2. **rag-docs-gitops** → nouveau commit `deploy(...)` → **Reconcile Render** ✅ « Live: version … »
3. `https://<ton-service>.onrender.com/health` → `"version"` = le commit poussé

### Utiliser l'API
```bash
URL=https://<ton-service>.onrender.com
KEY=<ADMIN_API_KEY>
curl -X POST "$URL/documents" -H "X-API-Key: $KEY" -F "files=@mon-doc.pdf"
curl -X POST "$URL/ask" -H "Content-Type: application/json" -d '{"question": "De quoi parle ce document ?"}'
```
Ou ouvre `$URL/docs` : l'interface Swagger permet de tout tester depuis le navigateur (bouton **Authorize** pour la clé).

> Plan gratuit Render : le service s'endort après 15 min sans requête ; le premier appel suivant prend environ une minute. Les documents, eux, sont en sécurité dans Neon.
