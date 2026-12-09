# Local Testing

For local development and testing, you can use Docker to run the Jekyll site without installing Ruby and Jekyll on your system.

## Prerequisites

- [Docker](https://www.docker.com/get-started) installed on your system
- [Docker Compose](https://docs.docker.com/compose/install/) (usually included with Docker Desktop)

## Quick Start

1. **Start the Jekyll server:**

   ```bash
   docker-compose up
   ```

2. **View the site:**
   Open your browser and navigate to `http://localhost:4000`

3. **Stop the server:**
   Press `Ctrl+C` in the terminal, or run:

   ```bash
   docker-compose down
   ```

## Development Workflow

The Docker setup includes:

- **Live reload**: Changes to files are automatically reflected in the browser
- **Volume mounting**: Your local files are synced with the container
- **Persistent bundle cache**: Gem dependencies are cached for faster rebuilds

## Rebuilding the Docker Image

If you modify the `Dockerfile` or need to update dependencies:

```bash
docker-compose up --build
```

## Running Jekyll Commands

To run Jekyll commands directly:

```bash
docker-compose run jekyll jekyll <command>
```

For example, to build the site without serving:

```bash
docker-compose run jekyll jekyll build
```

## Pull request previews (Cloudflare Pages)

The workflow [`preview.yml`](.github/workflows/preview.yml) builds the site with the same Docker setup (`Dockerfile`) for every pull request. For pull requests opened from a branch of this repository (not a fork), it deploys the result to [Cloudflare Pages](https://pages.cloudflare.com/) and posts the link as a comment on the pull request, e.g. `https://pr-<PR number>.<project>.pages.dev`. The built site is also attached to the workflow run as an artifact named `site`. The published website is unaffected.

Forked pull requests get no preview, since forks cannot read secrets.

### One-time setup

This uses the same Cloudflare account and API token as the [guidance](https://github.com/social-science-data-editors/guidance) and [readme-bot](https://github.com/social-science-data-editors/readme-bot) repositories (see their `README-DEPLOYMENT.md`). The token needs `Account → Cloudflare Pages: Edit`.

1. **Make the secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` available to this repository**, either as organization secrets that include this repository, or as repository secrets:

   ```bash
   op item get "cloudflare.com" --fields "API token: ssde-guidance" | gh secret set CLOUDFLARE_API_TOKEN
   op item get "cloudflare.com" --fields "Account ID" | gh secret set CLOUDFLARE_ACCOUNT_ID
   ```

2. **Create the Cloudflare Pages project** (Direct Upload), named like the GitHub repository in lowercase with `_` replaced by `-` (Cloudflare allows only lowercase letters, digits and dashes); the workflow derives the same name:

   ```bash
   npx wrangler pages project list
   npx wrangler pages project create "$(gh repo view --json name -q .name | tr 'A-Z_' 'a-z-')" --production-branch development --force
   ```

   If the name is taken on Cloudflare, create another one and change the step that sets `CF_PAGES_PROJECT` in the workflow.

### Notes

- `pages.dev` previews are public.
- `Project not found` means a project name or account mismatch; `Authentication error` means a wrong account ID or a token lacking *Cloudflare Pages: Edit*.
- Builds use `jekyll-relative-links` and `jekyll-github-metadata` (enabled by default on GitHub Pages, listed in `Gemfile` and `_config.yml`), so that links in previews and local builds match the published site.
