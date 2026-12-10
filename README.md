# Dewordify v2

Converts MS Word documents (.docx) into HTML pages. Runs entirely in the browser as a web app, or locally as a command-line tool. Both use the same conversion pipeline in `src/core`.

## Web App

```
npm install
npm run dev
```

Open the printed URL, drop a `.docx` file, convert, and download a zip containing the HTML pages and `assets/` folder.

The web build is fully static — `npm run build` outputs to `dist-web/`, which can be hosted on any static file server.

### Running with Docker

Dev server — Vite with HMR on port 9000, source mounted into the container:

```
docker compose up --build
```

Production — static build served via nginx on port 8080, with a `/healthz` endpoint for container health checks:

```
docker compose -f docker-compose.prod.yml up --build
```

The production image uses a Node 24 Alpine builder and the unprivileged `nginx/nginx-unprivileged` Alpine Perl runtime. The Perl runtime is required by the chart's CDN rewrite initContainer.

To run the CLI container against a document in the current directory:

```
docker compose run --rm cli file.docx
```

### Updating dependencies

After changing dependencies in `package.json`, regenerate `package-lock.json` inside the Dockerfile's builder image rather than with your local npm. `packageManager` is pinned to the npm 11.17.0 bundled in that image, and Renovate resolves with the same version.

```bash
# Image tag must match the builder stage in Dockerfile.
docker run --rm -v "${PWD}:/app" -w /app node:24.19.0-alpine3.24 npm install --package-lock-only --ignore-scripts

# Windows (Git Bash / MSYS2 / UCRT64): suppress MSYS path conversion.
MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL='*' docker run --rm -v "$(pwd -W):/app" -w /app node:24.19.0-alpine3.24 npm install --package-lock-only --ignore-scripts
```

`--ignore-scripts` prevents the root `prepare` script from requiring host `node_modules` during lock-only generation.

The production preview (`docker compose -f docker-compose.prod.yml up --build`) runs `npm ci` in the builder stage, so it also checks that the lockfile supports a clean install. Still run `npm test` after dependency updates.

### Known limitations (web)

- Files referenced by `File:`/`Source:` markout properties or linked-file page titles must live in an `assets/` folder next to the document. The CLI reads that folder automatically; the web app does not (yet) support supplying extra asset files.
- Images embedded in the docx are extracted into the zip automatically.

## CLI

**Requirements:** [Node.js](https://nodejs.org) 24.19 or later with npm 11. The `packageManager` field pins npm 11.17.0, matching the Docker builder. The `allowScripts` policy permits only the esbuild postinstall used by the development toolchain.

```
npm install
npm run build:cli
npm install -g .
```

Then, from the folder containing your Word document:

```
dewordify              # convert the most recently modified .docx
dewordify file.docx    # convert a specific file
estimate file.docx     # report stats without writing files
munch                  # sanitize html/asset filenames in place
strip                  # remove <!--NOTE: comments from html files
dewordify serve        # start HTTP API server on port 3000
dewordify serve 8080   # start HTTP API server on a custom port
```

During development you can run the CLI without building:

```
npm run cli -- path/to/file.docx
```

### Running with Nix (no global install required)

If you have [Nix](https://nixos.org) installed, enter a dev shell with Node.js 24:

```
nix-shell
npm install
npm run build:cli
```

Then run the CLI as usual — no global install needed:

```
dewordify file.docx
```

### HTTP API Server

The `serve` command starts a lightweight HTTP server for pipeline integration. This allows other tools and services to convert DOCX files programmatically without a global install.

**Start the server:**

```
dewordify serve        # default port 3000
dewordify serve 8080   # custom port
```

**Endpoints:**

- `GET /health` — returns `{"status":"ok"}`
- `POST /convert` — upload a `.docx` file as raw binary body; returns JSON with converted files, stats, and messages

**Example:**

```bash
curl -X POST http://localhost:3000/convert \
  --data-binary @document.docx \
  -H "Content-Type: application/octet-stream"
```

**Response format:**

```json
{
  "files": [
    { "filename": "01_page.html", "data": "<html>..." },
    { "filename": "assets/1.jpeg", "data": "<base64>" }
  ],
  "stats": {
    "structures": [{ "name": "Pages", "count": 5 }],
    "learningBlocks": [{ "name": "#note", "count": 2 }]
  },
  "messages": [{ "level": "warning", "source": "mammoth", "text": "..." }]
}
```

String file data (HTML pages) is returned as plain text; binary file data (images) is returned as base64.

### Customization

The CLI searches the working directory and up to 3 parent folders for:

- `template.html` — page template
- `styleMap.txt` — additional mammoth style mappings (appended to defaults)
- `markoutMap.json` — markout marker definitions (replaces defaults)

Defaults for all three are bundled in `src/core/defaults.ts`.

## Deployment and CI

CI runs the web typecheck and test suite, lints the Helm chart, and builds the OCI image with the shared `bcit-tlu/.github` workflows. Same-repository PRs also publish `sha-<head>` and `pr-<n>` image tags for GitOps preview environments; closing a PR removes those tags.

On every push to `main`, CI publishes the image and RC Helm chart to GHCR and uploads `dist-web/` to the latest CDN channel. Production builds use relative asset URLs so the same files can be promoted without rebuilding. The chart's initContainer rewrites those URLs to the channel-specific CDN host at deployment time. Releases promote the existing image and CDN assets to stable, and `dist-web/` is never committed.

Release Please manages versions and dispatches the chart-publish and image-retag workflows. Dependency updates use the scheduled shared Renovate workflow configured by `renovate.json`; the old Dependabot configuration and upload-time CDN rewrite script are no longer used.

Before merging deployment-related changes, run:

```bash
helm lint charts/
helm template test charts/ | kubeconform -strict -summary -schema-location default -ignore-missing-schemas
bash tests/helm-cdn-rewrite.sh
```

## Project Layout

```
src/core/    environment-agnostic conversion pipeline (no Node/browser APIs)
src/cli/     Node adapter: filesystem IO, mammoth (Node), commands, HTTP API
src/web/     browser adapter: mammoth browser build, React UI, zip download
bin/         CLI entry points (import from dist/)
charts/      Helm chart for Kubernetes deployment
conf.d/      nginx server configuration
tests/       vitest suite with sample .docx fixtures and chart checks
shell.nix    Nix dev shell with Node.js 24 (nix-shell)
```
