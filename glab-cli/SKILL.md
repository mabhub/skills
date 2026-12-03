---
name: glab-cli
description: >
  Primary tool for GitLab from the command line (glab): merge requests,
  issues/tickets, CI/CD pipelines, jobs, labels, releases, snippets. Use FIRST
  for any GitLab operation or when the git remote contains "gitlab"; fall back
  to gitlab-api only when glab cannot do it (GraphQL, session cookie auth).
---

# glab CLI - Interface principale GitLab

`glab` est l'outil principal pour GitLab. Ses sous-commandes et leurs options se lisent dans `glab <commande> --help`, et `glab api <chemin>` couvre tout endpoint REST sans sous-commande dédiée (`:id` vaut le projet du dépôt courant). Ce skill ne garde que ce que l'aide ne dit pas : les pièges et les garde-fous.

## Pièges

| Piège | Problème | Solution |
|---|---|---|
| `glab ci view` | Ouvre un TUI qui bloque | `glab ci status`, `glab ci list`, ou `glab api projects/:id/pipelines/<id>/jobs` |
| `glab mr create` sans titre ni description | Prompts interactifs, éditeur | `NO_PROMPT=1 glab mr create --fill --yes`, ou `--title … --description-file … --yes` |
| `glab mr merge` sans `--yes` | Demande confirmation | Ajouter `--yes` |
| `glab ci trace` sur un job en cours | Streame jusqu'à la fin du job | Attendre la fin du job, ou poser un timeout |
| `glab ci list -b <branche>` | `-b` vaut `--updated-before` : erreur « Parsing time » | `-r <ref>` |
| `--per-page` sur `glab api` | Le flag n'existe que sur les sous-commandes de liste (`-P`) | `?per_page=100` dans l'URL, ou `--paginate` |
| URL d'API avec `?` ou `&` | Le shell coupe ou développe la commande | Toujours quoter l'URL |
| Sortie de `mr view` / `issue view` | Texte mis en forme, peu fiable à filtrer | `--output json` dès que la sortie est traitée |
| `-R groupe/projet` hors d'un dépôt | Vise gitlab.com : 401 ou 404 trompeur pour un projet d'une autre instance | Dans un dépôt, ne rien préciser (le remote suffit) ; sinon `-R <URL complète du projet>` ou `GITLAB_HOST=<hôte>`, et `--hostname <hôte>` pour `glab api` |
| 401 « Token is expired » | Mauvais hôte, ou jeton OAuth réellement expiré | Lire l'hôte dans l'URL de l'erreur ; s'il est le bon, demander à l'utilisateur de lancer `glab auth login --hostname <hôte>` (interactif) |
| Push suivi d'une création de MR | Pipeline de branche puis pipeline de MR sur le même SHA | `git push -o ci.skip` ; vérifier d'abord que la MR lance un pipeline (`workflow:rules`), sinon la branche n'est pas testée : le dire et proposer `glab ci run -b <branche>` |

## Récupérer une image / pièce jointe d'une issue ou MR

Dans le Markdown, une pièce jointe apparaît sous la forme `![…](/uploads/<secret>/<nom>)`. La télécharger par l'API, puis contrôler son type avant toute lecture :

```bash
glab api "projects/:id/uploads/<secret>/<nom>" > "$d/<nom>" && file "$d/<nom>"
```

Hors du dépôt : `projects/<groupe>%2F<projet>/…` avec `--hostname <hôte>`.

- Ne jamais télécharger l'URL web `/uploads/…` avec `curl` : elle n'accepte pas le jeton d'API et renvoie la page de login HTML en HTTP 200.
- Ne lire le fichier avec Read que si `file` annonce le type attendu (image, PDF). Du HTML lu comme une image fait planter toute la session.
- 404 sur un nom accentué (GitLab peut le stocker en Unicode NFD) ou URL d'upload complète à traiter telle quelle : `node "$SKILL_DIR/scripts/fetch-gitlab-upload.mjs" --url '<URL>'` essaie les deux formes et valide les octets. Exit `0` : fichier lisible ; `3` : réponse non-image rangée en `*.invalid.txt`, à ne jamais lire comme image ; `1`/`2` : erreur d'usage ou de transport.

## Garde-fous de sécurité

- **Lecture** (`list`, `view`, `diff`, `status`, `trace`, `lint`, `api` en GET) : sans confirmation.
- **Écriture visible par des tiers** (`mr create`/`update`/`note`/`approve`/`merge`/`close`, `issue create`/`update`/`note`/`close`, `ci run`/`retry`, `release create`, `variable set`, `api` en POST/PUT/PATCH) : montrer le contenu exact et attendre un accord explicite.
- **Suppression** (`api -X DELETE`, `variable delete`) : irréversible. Lister ce qui sera supprimé, attendre un accord explicite, puis relire la ressource pour vérifier. Jamais de suppression de projet ou de groupe ni de passage d'un projet en public : orienter vers l'interface web.
- **Secrets** : ne jamais afficher un jeton (`glab config get token`, `glab auth status --show-token`) ni la valeur d'une variable CI/CD (`glab variable get`, `list`, `export`). Les capturer dans une variable ou un pipe et ne montrer que les métadonnées.

## Quand basculer vers gitlab-api

Une requête GraphQL simple passe par `glab api graphql -f query='…'`. Le skill `gitlab-api` sert pour le GraphQL lourd (discussions imbriquées, introspection du schéma), l'authentification par cookie de session, ou quand glab est absent ou non authentifié.
