# Hello World — OpenShift Community Tools (OCT)

> **Community project. Not officially supported by Red Hat.**

A minimal OpenShift Console plugin and the scaffold for new
[OpenShift Community Tools](https://github.com/openshift-community-tools) extensions.
Copy it to start your own; the guide, [Building an OCT extension](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md),
says what else an extension needs and how it is released.

## What it does

- Registers one route, `/community-tools/management/hello-world`, under **Community Tools → Management**
- Shows the community disclaimer, a few information cards and links
- Reads `ClusterVersion` with your own console permissions to show the cluster's OpenShift version

It is plugin-only: no backend, no RBAC, no API access of its own.

## Install

From the console: **Community Tools → Management → Hello World → Add** (the OCT storefront must be installed).
**Remove** only disables the plugin; to remove it completely, delete the `oct-hello-world` namespace and the
ConsolePlugin `oct-hello-world`.

## Starting a new extension

1. Copy this repository into a new one named `oct-<name>`, and rename `oct-hello-world` (and Hello World) everywhere:
   `package.json` (`name`, `consolePlugin.name`), `console-extensions.json` (route), the i18n namespace
   (`locales/en/plugin__oct-<name>.json` and the `t()` namespace in `src/`), `deploy/install.yaml`, `CONTRIBUTING.md`,
   and the CSS prefix `hw-`.
2. Replace `AGENTS.md` with the one in oct-storefront
   [`docs/extension-template/`](https://github.com/openshift-community-tools/oct-storefront/tree/main/docs/extension-template)
   and fill in its placeholders. Write your own `README.md` (the template's README says what it covers).
   Keep `.cursor/rules/` (the template's rules) unchanged, `SECURITY.md`, `LICENSE`, `.dockerignore` and `.github/`
   (CI and the pull request template; with a `backend/`, add the Go job from the guide's section 3.1).
3. Replace `HelloWorldPage` with your pages. Register them as routes under `/community-tools/<category>/<name>`.
4. A tool that needs a backend or companions takes `backend/` and the `deploy/` manifests from the template too,
   and publishes a digest-pinned `deploy/bundle.yaml` from a repository in the `openshift-community-tools`
   organization (open an issue in oct-storefront to have it hosted there). Plugin-only tools can live in any repository.
5. To list it in the catalog, open a pull request to oct-storefront adding `catalog/tools/oct-<name>.yaml`
   (example: the template's `catalog/tools/oct-example.yaml`). To use it on one cluster only, add it as an
   external extension instead (see [oct-hello-external](https://github.com/openshift-community-tools/oct-hello-external)).

The guide's checklist (section 6) lists everything in order.

## Build

```bash
yarn install
yarn verify    # type check, translation keys, repository rules, production build

podman build -t quay.io/<you>/oct-hello-world:dev -f Containerfile .
```

The image serves the plugin over HTTPS on port 9443 with the service CA's certificate, as a non-root user:
that is what the storefront's generated manifests for a plugin-only tool expect.

## Test on your own cluster

`deploy/install.yaml` installs the plugin by hand on a test cluster. Hello World's releases also render it into
`deploy/bundle.yaml`, which the storefront installs; a copy of this repository doesn't need that (AGENTS.md). See
[CONTRIBUTING.md](CONTRIBUTING.md). Do not `oc apply` on a cluster you don't own.

## Conventions

| Convention | Value |
| --- | --- |
| Plugin ID, namespace | `oct-hello-world` |
| i18n namespace | `plugin__oct-hello-world` |
| CSS prefix | `hw-` |
| PatternFly | 6 (from `@patternfly/react-core`; no PatternFly CSS imports) |
| Image tag | `<semver>-ocp<major.minor>` (e.g. `1.0.1-ocp4.22`), both `-ocp4.21` and `-ocp4.22` |
| Route | `/community-tools/management/hello-world` |

See `AGENTS.md` for the details and `.cursor/rules/` for the rules coding assistants follow.

## Security

Report vulnerabilities privately: [SECURITY.md](SECURITY.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md): setup, `yarn verify`, testing on your own cluster, the project rules and what maintainers do at release.
