# TestClaudeOnWeb

> Testing Claude AI integration on GitHub via the [claude-code-action](https://github.com/anthropics/claude-code-action).

## Overview

This repository demonstrates how to integrate Claude Code into a GitHub workflow, enabling AI-assisted code reviews, issue responses, and pull request automation directly within the GitHub interface.

## Features

- **@claude mentions** — Tag `@claude` in any issue or PR comment to trigger Claude Code
- **Automated code review** — Claude can review pull requests and provide inline feedback
- **Issue assistance** — Claude responds to issues and can implement requested changes
- **PR automation** — Claude can create branches, commit changes, and open pull requests

## Getting Started

### Prerequisites

- A GitHub repository
- An [Anthropic API key](https://console.anthropic.com/) or Claude Code OAuth token
- GitHub Actions enabled on the repository

### Setup

1. **Add your secret** — Go to _Settings → Secrets and variables → Actions_ and add `CLAUDE_CODE_OAUTH_TOKEN`
2. **Add the workflow** — Copy `.github/workflows/claude.yml` from this repo into your own
3. **Trigger Claude** — Open an issue or PR and mention `@claude` in a comment

## Usage

Mention `@claude` in any issue or pull request comment to get started:

```
@claude Can you review the changes in this PR?
@claude Fix the bug described in this issue.
@claude Add unit tests for the new feature.
```

Claude will respond in-thread and, when code changes are needed, create a branch and open a pull request automatically.

## Configuration

The workflow is defined in [`.github/workflows/claude.yml`](.github/workflows/claude.yml). Key options:

| Option | Description |
|--------|-------------|
| `claude_code_oauth_token` | Authentication token for Claude Code |
| `additional_permissions` | Extra GitHub permissions (e.g., `actions: read`) |
| `prompt` | Optional custom system prompt to guide Claude's behavior |
| `claude_args` | CLI flags passed to Claude Code (e.g., `--allowed-tools`) |

See the [claude-code-action docs](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md) for the full list of options.

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a pull request

## License

This project is open source. See [LICENSE](LICENSE) for details.
