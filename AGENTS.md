# AGENTS.md — `oct-hello-world` (OCT extension)

This is **OpenShift Community Tools (OCT)**, a community project, not officially supported by Red Hat. Never describe it as official Red Hat software.

This repository is the **Hello World** console plugin, an OCT extension and the **plugin scaffold** that new extensions start from. It is not the storefront: the catalog and installer live in [oct-storefront](https://github.com/openshift-community-tools/oct-storefront).

## How this module fits OCT

This repository is an OCT extension. Build and release it as the guide says: **[Building an OCT extension](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md)** (oct-storefront `docs/extension-standard.md`). Read it before changing manifests, images, versions or the catalog entry. When this file and the guide disagree, the guide wins; fix this file. The exception: released identifiers on the do-not-break list below (routes, proxy aliases, ports, Service and ServiceAccount names) stay as they are, even where they differ from the guide's conventions.

- **Shape:** plugin-only. The page does its work in the browser with the signed-in user's own permissions (console SDK). No backend, no companions, no RBAC.
- **Catalog entry:** oct-storefront `catalog/tools/oct-hello-world.yaml`. After editing it, run `python3 scripts/gen-catalog.py` there; `catalog/community.yaml` is generated from the tool files and never edited by hand.
- **Current release model:** plugin-only rows (no manifest of their own). Hello World itself installs from a plugin manifest bundled in the storefront, `catalog/deploy/oct-hello-world.yaml` (the same objects as `deploy/install.yaml` here), with the row's image set on the plugin Deployment. A release is the two image tags, the `v<x.y.z>` tag and a catalog pull request with two rows; in that pull request also bump the plugin image in `catalog/deploy/oct-hello-world.yaml`, which `scripts/validate-catalog.sh` checks against the newest row. No storefront release is needed.
- **A new extension copied from this repository has no bundled file:** the storefront generates its install manifests (Namespace, Deployment, Service, NetworkPolicy, ConsolePlugin; guide, [Choosing a shape](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#2-choosing-a-shape)). That works because this image serves HTTPS on port 9443 with the certificate at `/var/serving-cert/tls.crt` and `tls.key`, as a random non-root UID (`Containerfile`, `nginx.conf`). Keep that.

## Starting a new extension from this repository

Follow the guide's [step by step](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#3-step-by-step-from-zero-to-installed). In short:

1. Copy this repository into a new one named `oct-<name>` and rename `oct-hello-world` everywhere: `package.json` (`name`, `consolePlugin.name`), `console-extensions.json` (route), `locales/en/plugin__oct-<name>.json`, the `t()` namespace in `src/`, `deploy/install.yaml`, the CSS prefix `hw-`.
2. Replace only `AGENTS.md` with oct-storefront [`docs/extension-template/`](https://github.com/openshift-community-tools/oct-storefront/tree/main/docs/extension-template)'s and fill in its placeholders; write your own `README.md` (the template's README says what it covers). `.cursor/rules/` here is the template's set: keep it unchanged. Keep `SECURITY.md`, `LICENSE` (Apache-2.0), `.dockerignore` and `.github/`, and adapt `CONTRIBUTING.md`.
3. **Plugin-only tool:** nothing else to add; `deploy/install.yaml` only serves to install it by hand on a test cluster.
4. **Plugin plus a backend or companions:** take `backend/` and the split `deploy/` manifests from the template (they replace `deploy/install.yaml`), and release a module-owned `deploy/bundle.yaml`. Such tools live in the `openshift-community-tools` organization: if your repository is elsewhere, open an issue in oct-storefront and maintainers can host it.
5. **Catalog entry:** a pull request to oct-storefront adding `catalog/tools/oct-<name>.yaml`; the template's `catalog/tools/oct-example.yaml` is the example. Or skip the catalog and add the tool on one cluster as an external extension (see `oct-hello-external`).

## Identifiers

| | Value |
| --- | --- |
| Plugin ID, ConsolePlugin, namespace, `package.json` `consolePlugin.name`, catalog id | `oct-hello-world` |
| Plugin image | `quay.io/openshift-community-tools/oct-hello-world:<semver>-ocp<minor>` (currently `1.0.0-ocp4.22` and `1.0.0-ocp4.21`) |
| Route (`spec.href`) | `/community-tools/management/hello-world` |
| i18n namespace | `plugin__oct-hello-world` |
| CSS prefix | `hw-` |
| Shape | plugin-only |
| Current version | `1.0.0` (`package.json`, both `version` and `consolePlugin.version`) |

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

Security: oct-storefront `docs/security-model.md` and `.cursor/rules/oct-security.mdc`. This plugin is level `plugin`. Report vulnerabilities privately (`SECURITY.md`).

## Build and verify

```bash
yarn install
yarn verify                                  # type check, translation keys, repository rules, build (as CI)
CHECK_REPO_SECURITY=error yarn check-repo    # security patterns as errors
```

`yarn check-i18n --fix` adds missing translation keys. Contributor workflow: [CONTRIBUTING.md](CONTRIBUTING.md).

## Releasing (plugin-only)

Version `<x.y.z>`; details in the guide, [3.7](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#37-release-images-bundle-tag-catalog-pull-request).

1. Bump `package.json` (both fields), the image in `deploy/install.yaml`, README and this file. Merge.
2. Build and push the image as `<x.y.z>-ocp4.22`, then copy it to `<x.y.z>-ocp4.21` (same digest), public.
3. Tag `v<x.y.z>` (annotated) on the release commit and push the tag. Never move it.
4. In oct-storefront, on a branch: add two rows (`version`, `channel`, `openshift`, `image`, `gitRef`) at the top of `spec.versions` in `catalog/tools/oct-hello-world.yaml`, bump the plugin image in `catalog/deploy/oct-hello-world.yaml`, then `python3 scripts/gen-catalog.py`, `scripts/validate-catalog.sh` and `yarn verify`. Open the pull request with those files and the regenerated `catalog/community.yaml`.
5. After the merge, a maintainer seeds the public API. Clusters see the release within an hour.

A published release never changes: fix a mistake with a new version.

## Do-not-break list

Changing these breaks installed clusters:

- Plugin ID `oct-hello-world` and namespace `oct-hello-world`
- Route `/community-tools/management/hello-world`
