# OpenCode GitHub Actions

Run [OpenCode](https://opencode.ai) AI agents directly from GitHub Issues.

## Overview

This repository provides a GitHub Actions workflow that enables AI coding sessions within GitHub Issues. It mirrors the terminal workflow experience—issue a command, receive a response—except without real-time interactivity. Create an issue, add the `opencode` label, and chat with an AI agent that can read, write, and modify code in your repository.

## How It Works

1. **Create an Issue** describing what you want to build or fix
2. **Add the `opencode` label** to start a session
3. **Chat in the comments** - the AI responds to your messages
4. **The AI works directly** on your codebase, committing changes to a work branch
5. **Session state persists** across comments - no context loss
6. **Close the issue** to automatically clean up session branches

## Features

- **Stateful Sessions**: AI remembers context across multiple comments
- **Branch Management**: Work is saved to isolated branches (`opencode/work-{issue-number}`)
- **Auto-Cleanup**: Closing an issue deletes temporary branches
- **Secure**: Uses OIDC tokens for authentication, filters sensitive output
- **Model Support**: Configurable via `opencode.json` (uses OpenCode default if not specified)

## Setup

1. **Add the workflow** to your repository:
   ```yaml
   # .github/workflows/opencode.yml
   # Copy the workflow from this repository
   ```

2. **Configure secrets**:
   - Add your LLM provider API key (e.g., `KIMI_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`) to your repository secrets
   - Ensure GitHub Actions has write permissions (contents, issues, PRs)

3. **Create the `opencode` label** in your repository

4. **Configure the model** (optional) in `opencode.json`:
   ```json
   {
     "$schema": "https://opencode.ai/config.json",
     "model": "openai/gpt-5.3-codex"
   }
   ```
   If not specified, uses OpenCode's default model. See [OpenCode Models](https://opencode.ai/docs/models/) for available options.

## Usage

```markdown
### Creating a Session

1. Create a new issue with a descriptive title
2. Add the `opencode` label
3. Describe what you want in the issue body

### Continuing a Session

Simply comment on the issue. Only the original issue author can continue the session.

### Ending a Session

Close the issue - all temporary branches will be automatically cleaned up.
```

## Workflow Triggers

The workflow runs on the following conditions:

### Start a Session
- **Issue labeled**: When an issue is labeled with `opencode`
- **Comment created**: When a comment is added to an issue that has the `opencode` label (only the original issue author can trigger this)

### End a Session
- **Issue closed**: When an issue is closed (automatically cleans up temporary branches)

## Workflow Jobs

The workflow consists of two jobs:

### 1. `opencode-terminal` (The Agent)
- Triggers on issues labeled `opencode` or new comments
- Installs OpenCode CLI
- Restores previous session state
- Runs the AI agent with your prompt
- Saves work to a branch (`opencode/work-{issue-number}`)
- Saves session state (`opencode/state-{issue-number}`)

### 2. `cleanup-session` (Cleanup)
- Triggers when issue is closed
- Deletes work and state branches

## Branch Structure

```
opencode/work-{issue-number}     # Code changes
opencode/state-{issue-number}    # Session state/memory
```

## Requirements

- GitHub repository with Actions enabled
- LLM provider API key configured (e.g., `KIMI_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`)
- GitHub token with write permissions

## License

MIT