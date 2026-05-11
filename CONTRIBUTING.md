# Contributing to FasterClaw

Thanks for helping improve FasterClaw. This project is a Go-based, self-hosted AI agent, so contributions should keep performance, privacy, and local-first automation in mind.

## Good Contribution Areas

- Fix setup, Docker, or platform documentation in `README.md` and localized README files.
- Improve Go packages under `pkg/` with focused changes and tests.
- Add or refine integrations in `pkg/channels`, `pkg/providers`, and `pkg/tools`.
- Improve examples and default workspace files without adding secrets or personal credentials.
- Tighten configuration examples while preserving local/self-hosted defaults.

## Development Setup

1. Fork and clone the repository.
2. Install the Go version declared in `go.mod`.
3. Create a branch with a descriptive name, for example `docs/update-docker-setup` or `fix/slack-channel-test`.
4. Make the smallest change that fully addresses the issue or improvement.

Useful commands:

```bash
make fmt
make vet
make test
make build
```

For documentation-only changes, run at least:

```bash
git diff --check
```

## Pull Request Checklist

- Keep pull requests focused on one topic.
- Explain the user-visible impact and any configuration changes.
- Include tests for Go behavior changes, especially agent loops, providers, tools, authentication, state, and channels.
- Do not commit API keys, model provider tokens, OAuth secrets, session cookies, local workspace data, or `.env` files.
- Update README or example config files when behavior, commands, or supported integrations change.
- Confirm generated or formatted files are committed when `make fmt` or `go generate ./...` changes them.

## Security and Privacy

FasterClaw can run local tools and connect to messaging providers. Avoid broad permission changes unless the pull request clearly explains why they are needed. Prefer local-first defaults, explicit opt-in behavior, and examples that use placeholders instead of real account details.

## Reporting Issues

When filing an issue, include:

- The operating system and architecture.
- The Go version and FasterClaw commit or release.
- The command or integration you were using.
- A minimal reproduction or sanitized logs.

Do not include secrets, private messages, provider tokens, or personal automation data in issues or pull requests.
