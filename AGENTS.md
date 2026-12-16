# AGENTS.md — `oct-hello-world` (OCT extension)

This is **OpenShift Community Tools (OCT)**, a community project, not officially supported by Red Hat. Never describe it as official Red Hat software.

This repository is the **Hello World** console plugin, an OCT extension and the **plugin scaffold** that new extensions start from. It is not the storefront: the catalog and installer live in [oct-storefront](https://github.com/openshift-community-tools/oct-storefront).

## How this module fits OCT

This repository is an OCT extension. Build and release it as the guide says: **[Building an OCT extension](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md)** (oct-storefront `docs/extension-standard.md`). Read it before changing manifests, images, versions or the catalog entry. When this file and the guide disagree, the guide wins; fix this file. The exception: released identifiers on the do-not-break list below (routes, proxy aliases, ports, Service and ServiceAccount names) stay as they are, even where they differ from the guide's conventions.

- **Shape:** plugin-only. The page does its work in the browser with the signed-in user's own permissions (console SDK). No backend, no companions, no RBAC.
- **Catalog entry:** oct-storefront `catalog/tools/oct-hello-world.yaml`. After editing it, run `python3 scripts/gen-catalog.py` there; `catalog/community.yaml` is generated from the tool files and never edited by hand.
- **Current release model: module-owned bundle, since 1.0.1.** Each release publishes a digest-pinned `deploy/bundle.yaml`, rendered from `deploy/install.yaml`, at its `v<x.y.z>` tag, and the catalog rows pin it by `deployURL` and `deploySHA256`. A release needs a catalog pull request but no storefront release ("Releasing" below). The storefront's `catalog/deploy/oct-hello-world.yaml` is frozen at 1.0.0, which the older rows still install from: never regenerate it or bump its image.
- **A new extension copied from this repository needs no bundle:** without `deploy/bundle.yaml` and catalog rows that point at one, the storefront generates its install manifests (Namespace, Deployment, Service, NetworkPolicy, ConsolePlugin; guide, [Choosing a shape](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#2-choosing-a-shape)). That works because this image serves HTTPS on port 9443 with the certificate at `/var/serving-cert/tls.crt` and `tls.key`, as a random non-root UID (`Containerfile`, `nginx.conf`). Keep that.

## Starting a new extension from this repository

Follow the guide's [step by step](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#3-step-by-step-from-zero-to-installed). In short:

1. Copy this repository into a new one named `oct-<name>` and rename `oct-hello-world` everywhere: `package.json` (`name`, `consolePlugin.name`), `console-extensions.json` (route), `locales/en/plugin__oct-<name>.json`, the `t()` namespace in `src/`, `deploy/install.yaml`, the CSS prefix `hw-`.
2. Replace only `AGENTS.md` with oct-storefront [`docs/extension-template/`](https://github.com/openshift-community-tools/oct-storefront/tree/main/docs/extension-template)'s and fill in its placeholders; write your own `README.md` (the template's README says what it covers). Keep `SECURITY.md`, `LICENSE` (Apache-2.0), `.dockerignore` and `.github/`, and adapt `CONTRIBUTING.md`. Delete `deploy/bundle.yaml` (Hello World's release bundle) and the `module-bundle` job in `.github/workflows/ci.yml` (and its tag trigger), unless your tool publishes its own bundle from the organization (then set its `tool:` to your id).
3. **Plugin-only tool:** nothing else to add; `deploy/install.yaml` only serves to install it by hand on a test cluster. (Hello World itself releases it as a module-owned bundle; a plugin-only tool may do the same once its repository is in the organization.)
4. **Plugin plus a backend or companions:** take `backend/` and the split `deploy/` manifests from the template (they replace `deploy/install.yaml`), and release a module-owned `deploy/bundle.yaml`. Such tools live in the `openshift-community-tools` organization: if your repository is elsewhere, open an issue in oct-storefront and maintainers can host it.
5. **Catalog entry:** a pull request to oct-storefront adding `catalog/tools/oct-<name>.yaml`; the template's `catalog/tools/oct-example.yaml` is the example. Or skip the catalog and add the tool on one cluster as an external extension (see `oct-hello-external`).

## Identifiers

| | Value |
| --- | --- |
| Plugin ID, ConsolePlugin, namespace, `package.json` `consolePlugin.name`, catalog id | `oct-hello-world` |
| Plugin image | `quay.io/openshift-community-tools/oct-hello-world:<semver>-ocp<minor>` (currently `1.0.1-ocp4.22` and `1.0.1-ocp4.21`) |
| Route (`spec.href`) | `/community-tools/management/hello-world` |
| i18n namespace | `plugin__oct-hello-world` |
| CSS prefix | `hw-` |
| Shape | plugin-only |
| Current version | `1.0.1` (`package.json`, both `version` and `consolePlugin.version`) |

## What this plugin does

- One page at `/community-tools/management/hello-world` with the community disclaimer (`CommunityDisclaimer`), a few information cards and links.
- Reads `ClusterVersion` (`config.openshift.io/v1`) with `useK8sWatchResource` to show the cluster's OpenShift version, as the signed-in user.

## Rules

- **Routes only.** Register the tool's pages as `console.page/route` in `console-extensions.json`. Never register the Community Tools navigation section or hub routes. `spec.href` in the catalog entry must be one of the routes.
- **PatternFly 6** from `@patternfly/react-core`, no PatternFly CSS imports; every string through `t()` with the `plugin__oct-hello-world` namespace; the community disclaimer on every page. In-page navigation: `useNavigate` from `react-router-dom-v5-compat`.
- **Images:** public, tagged `<semver>-ocp4.21` and `<semver>-ocp4.22` on one build, registry named, never `:latest`, never overwrite a published tag.
- **Keep the plugin hardening** in `deploy/install.yaml`: non-root, no privilege escalation, all capabilities dropped, `readOnlyRootFilesystem` with emptyDirs for `/tmp` and `/var/cache/nginx`, `automountServiceAccountToken: false`. The image gives group 0 write access instead of `chmod 777`; `nginx.conf` sends no CORS headers.
- **No environment-specific values** (StorageClass, networks, hostnames, node names, cluster URLs) in code, manifests or docs.
- **Keep it minimal:** this is the example new authors copy.
- **Don't apply anything to a cluster, push images or push tags unless asked.** Add succeeding doesn't mean the plugin runs: check the pod.

Security: oct-storefront `docs/security-model.md` and the guide's [Security](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#security) section. This plugin is level `plugin`. Report vulnerabilities privately (`SECURITY.md`).

## Build and verify

```bash
yarn install
yarn verify                                  # type check, translation keys, repository rules, build (as CI)
CHECK_REPO_SECURITY=error yarn check-repo    # security patterns as errors
```

`yarn check-i18n --fix` adds missing translation keys. Contributor workflow: [CONTRIBUTING.md](CONTRIBUTING.md).

## Releasing

From 1.0.1 on, Hello World is a **module-owned release**: this repository publishes its own install bundle, `deploy/bundle.yaml`, at its `v<version>` tag, and the storefront catalog rows point at that commit. **A release needs no storefront release:** no storefront version bump, image or tag, only a catalog pull request with the new rows. The steps follow the guide, [3.7](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#37-release-images-bundle-tag-catalog-pull-request); the storefront side is in its AGENTS.md ("Module-owned bundles").

- **The bundle:** `deploy/bundle.yaml` is generated by the storefront's `scripts/render-module-bundle.sh` from `deploy/install.yaml`. It pins every container image to `tag@sha256` (the lookup is anonymous, so it also proves the images are public). Never edit it by hand: change the manifests and render again at the next release. Between releases it stays at the last release, while `deploy/` on `main` may move ahead.
- **The rows** (one per OpenShift minor) keep the plain combined tag in `image` and add `gitRef: v<version>`, `deployURL` (the raw GitHub URL of `deploy/bundle.yaml` at the 40-hex commit the tag names), `deploySHA256` (the file's sha256) and `minStorefront: "1.7.0"`. Both rows share the bundle, so the `-ocp4.21` and `-ocp4.22` plugin tags must be the same build (the render script refuses otherwise).
- **The storefront's copy is frozen:** its `catalog/deploy/oct-hello-world.yaml` stays at 1.0.0, which the older rows still install from. Never regenerate it or bump its image.
- **A published release never changes:** never move a tag and never change a published row; fix a mistake with a new version.
- **Module CI** (the `module-bundle` job in `.github/workflows/ci.yml`, the storefront's reusable `module-bundle.yml`; the guide's [4.1](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#41-without-a-cluster)): on every pull request it checks `deploy/` against `spec.security` in the storefront's `catalog/tools/oct-hello-world.yaml` and the module rules, so a change beyond the declaration fails here, not in the catalog pull request. If the tool really needs more, widen `spec.security` in a storefront catalog pull request first, then rerun. On a `v*` tag it also checks the release bundle (committed, pinned, public, the tag's version, no drift from its sources) and puts its sha256 and the catalog rows in the job summary. Locally, from a storefront checkout: `yarn check-module --tool oct-hello-world --module <this repository>` (add `--tag v<x.y.z>` with the tag checked out).

**Steps (maintainers):**

1. **Bump** the version: `package.json` in both places, the plugin image in `deploy/install.yaml`, README and this file.
2. **Publish images:** `oct-hello-world:<version>-ocp4.22` and `-ocp4.21` on one digest, public. Never overwrite a published tag.
3. **Render** from a clean checkout (needs git, Python 3 with PyYAML and `skopeo`; no credentials):

   ```bash
   <storefront>/scripts/render-module-bundle.sh --tool oct-hello-world --version <x.y.z> \
     deploy/install.yaml
   ```

   It writes `deploy/bundle.yaml` and prints its sha256. It never builds, pushes, commits or tags.
4. **Commit** `deploy/bundle.yaml` alone, open a pull request and squash-merge it.
5. **Tag** `v<x.y.z>` (annotated) on the squash commit and push the tag. Never create a branch with that name. Module CI runs on the tag and must pass; its summary shows the sha256 and the rows.
6. **Render again** with the same command, with `main` checked out at that commit: it prints the two catalog rows.
7. **Catalog pull request** in the storefront, from the checkout you rendered with: add the rows at the top of `versions` in `catalog/tools/oct-hello-world.yaml` (keep the older rows), run `python3 scripts/gen-catalog.py`, `yarn security-check --strict --local-bundles`, `scripts/validate-catalog.sh` and `yarn verify` (guide, 3.7, step 7). Then a maintainer seeds the public API; clusters on storefront 1.7.0 or later see the release within their one-hour sync.

**Limits of the storefront's apply engine** for anything in the bundle: never change an existing binding's `roleRef` or a Deployment's selector, use only kinds the storefront can apply, and put nothing in a namespace a cluster may lack. On update the bundle wins, except for the guide's preserve list ([section 5](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#5-updating-an-existing-extension)); objects a release drops stay on clusters.

## Do-not-break list

Changing these breaks installed clusters:

- Plugin ID `oct-hello-world` and namespace `oct-hello-world`
- Route `/community-tools/management/hello-world`
