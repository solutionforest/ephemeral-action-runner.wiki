<!-- Generated from docs/README.md. Edit the main repository docs, not the wiki copy. -->

# EPAR documentation

Use these guides after the short [README quick start](Home). Docker Sandboxes is the primary provider for Linux, macOS, and Windows hosts when its capability checks pass; use Tart macOS preview for native Apple Silicon mobile builds and compatibility guides for other provider requirements.

## Start and configure

- [Usage](Usage): start, initialize, verify, inspect, clean up, labels, and dry runs.
- [GitHub App setup](GitHub-App-Setup): create the App EPAR uses for short-lived registration tokens.
- [Runner group security](Runner-Groups): restrict which repositories can route work to your runners.
- [Configuration](Configuration): edit local configuration and provider defaults.

## Choose a provider

- [Docker Sandboxes](Docker-Sandboxes-Provider): the primary provider with dedicated microVM runners and guided template provisioning on Linux, macOS, and Windows hosts.

Four provider identities remain accepted at runtime, and all four have onboarding contributions. The first-run wizard shows only Docker Sandboxes initially; choose `C. Show compatibility providers` to reveal [Docker Container](Docker-Container-Provider) and [WSL2](WSL-Provider) for existing compatibility deployments. [Tart macOS preview](Tart-Provider) is option `4`, requires Apple Silicon, and does not support Docker containers; Ubuntu configurations retain runtime compatibility.

## Operate and maintain

- [Operations](Operations): supervision, capacity, cleanup, recovery, and maintenance.
- [Troubleshooting](Troubleshooting): symptom-first diagnostics.
- [Logging](Logging), [Storage](Storage), and [Generated files and recovery](Generated-Files-and-Recovery): retention, capacity, directory ownership, safe deletion, exact reset, and cleanup boundaries.
- [Image customization](Image-Build): build layers and custom install scripts.
- [Docker Sandboxes templates](Docker-Sandboxes-Template): build, verify, import, size, and retain exact templates.
- [Cross-architecture containers](Cross-Architecture-Containers): image platforms, emulation, labels, and verification.
- [Docker registry mirrors](Docker-Registry-Mirrors): an optional pull-time optimization.
- [Windows startup](Windows-Startup), [macOS startup](macOS-Startup), and [no-Go startup](No-Go-Install): host-specific launch help.

## Safety and support

- [Security](Security): Docker Sandboxes isolation, compatibility-provider caveats, secrets, and private vulnerability reporting.
- [Support](Support): information to collect before opening an issue.

## Contribute

Read [Contributing](Contributing), then use the [developer documentation](Development) for architecture, extension contracts, provider work, and the live core-runner canary.
