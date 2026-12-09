# NS8 Module Generator

## Overview

A Go CLI that turns a Docker Compose file into a first NethServer 8 module. It
copies the [`ns8-generator-module-template`](https://github.com/geniusdynamics/ns8-generator-module-template),
parses the Compose services, writes one systemd unit per service, wires env
files, volumes and database backup/restore, and optionally initializes a Git
repository and pushes it to GitHub.

It is the fast path for "I have a compose stack, give me a module": the
advanced layers (SSO, directory login, OpenBao, clustering, multi-site, mail
provider, metrics, publishing) are then added with the
[`ns8-agent-skills`](https://github.com/geniusdynamics/ns8-agent-skills) suite.

## Prerequisites

- Go 1.23 or newer (`go version`)
- A Docker Compose file (local path or URL)
- Optional: `git`, a GitHub token or SSH key for pushing

## Install the AI skills alongside it

The generator scaffolds; the skills make the module production-grade:

```bash
npx skills add geniusdynamics/ns8-agent-skills -g -y
npx skills add NethServer/agents -g -y
```

Then ask your agent for a module, for example:

> Generate an NS8 module for this docker-compose.yml with the module
> generator, then apply the ns8-identity-sso and ns8-secrets-openbao skills:
> directory login from my NS8 domain, no SSO, secrets in files.

The `ns8-generate-module` skill in the suite documents that workflow, the
input modes (pasted Compose, GitHub/GitLab repository, local path) and the
post-generation checklist.

## Usage

### Interactive

```bash
go run main.go
```

It asks for:

- the Docker Compose source (local file or remote URL),
- the application name,
- the output directory,
- whether to initialize Git and push to GitHub (org, username, SSH or token).

### From a configuration file

Copy `config.yaml.sample` to `config.yaml`, edit it, then:

```bash
go run main.go --config config.yaml
```

```yaml
dockerComposePath: "./tests/compose.yaml"
isRemoteDockerCompose: false
appName: "my-ns8-module"
outputDir: "./output"
appGitInit: false
githubOrganizationName: ""
githubUsername: "your-github-username"
githubToken: ""
gitAuthMethod: "token"   # or "ssh"
```

### Input modes

| Source | `isRemoteDockerCompose` | Example |
| :--- | :--- | :--- |
| Local Compose file | `false` | `./docker-compose.yml` |
| Remote Compose file | `true` | `https://raw.githubusercontent.com/org/repo/main/docker-compose.yml` |
| GitHub blob URL | `true` | `https://github.com/org/repo/blob/main/compose.yaml` (converted to raw) |

For a repository that has no direct Compose URL, open the compose file on
GitHub and use its blob link: the generator converts it to the raw URL. The
`ns8-generate-module` skill also describes how to search a cloned repository
for its Compose file first.

## What it generates

From the template: the pod unit, one unit per Compose service, env handling in
`configure-module/10configure_environment_vars`, `state-include.conf` entries,
database dump/restore hooks, the Traefik route, the Vue UI and the Robot test
suite. Every `kickstart` reference is renamed to your application name and the
placeholder images in `build-images.sh` are replaced with the parsed ones.

The template contract is documented in
[`ns8-generator-module-template/docs/generator.md`](https://github.com/geniusdynamics/ns8-generator-module-template/blob/main/docs/generator.md).

## After generation

1. Review `build-images.sh`: every image must be pinned to a real version tag.
2. Read the generated units: `podman pod create`, published ports, volumes.
3. Run the module on a test node, then the QEMU Robot suite.
4. Apply the skills your module needs (`ns8-advanced-module` routes them):
   SSO/LDAP, OpenBao, clustering, multi-site/DNS, mail, observability.
5. Validate before publishing:

   ```bash
   node scripts/ns8-gate.mjs --root ./output/my-ns8-module --strict
   ```

## Building from source

```bash
go build -o ns8-module-generator
./ns8-module-generator
```

## Contributing

Issues and pull requests are welcome. The template is versioned separately:
when it changes, tag it and update `TemplateZipURL` in `config/config.go` to
the new tag (currently `v0.0.5`).

## License

MIT. See [LICENSE](LICENSE).
