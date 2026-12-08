# Yuzushi Plugins

Plugins for Claude Code and Codex.

## session-handoff

<p>
  <img src="https://raw.githubusercontent.com/yuzushi-dev/session-handoff/main/assets/session-handoff-mark.png" alt="session-handoff logo" width="72">
</p>

Create handoffs and continue work in a fresh session. It also supports migrating active sessions between Claude Code and Codex.

Repository: https://github.com/yuzushi-dev/session-handoff

Choose one install path, npx or plugin, not both: an npx install made before the plugin leaves its own MCP server and skill registration, and `session-handoff doctor` then reports `duplicate_mcp` and `duplicate_skill`.

### Install with npx

```bash
npx session-handoff@latest setup
```

### Or install as a plugin

Claude Code:

```text
/plugin marketplace add yuzushi-dev/yuzushi-plugins
/plugin install session-handoff@yuzushi
```

Codex:

```bash
codex plugin marketplace add yuzushi-dev/yuzushi-plugins
codex plugin add session-handoff@yuzushi
```

## Sando

<p>
  <img src="https://raw.githubusercontent.com/yuzushi-dev/Sando/main/assets/sando-mark.png" alt="Sando logo" width="72">
</p>

Sando bounds repeated and oversized tool output locally in Claude Code and Codex. It provides host-specific hooks and MCP surfaces, provider accounting, paired control/treatment measurements, and sandboxed execution on Codex. By default it makes no LLM calls; the optional TypeSafe shadow judge (`SANDO_TYPESAFE_SHADOW=1`, with the provider proxy) is opt-in and does call a model for its measurement.

The Claude Code and Codex manifests expose different host wiring. See the [Sando README](https://github.com/yuzushi-dev/Sando#readme) for the public surfaces and limitations.

Repository: https://github.com/yuzushi-dev/Sando

### Install as a plugin

Claude Code:

```text
/plugin marketplace add yuzushi-dev/yuzushi-plugins
/plugin install sando@yuzushi
```

Codex:

```bash
codex plugin marketplace add yuzushi-dev/yuzushi-plugins
```

Then open `/plugins`, select `sando`, and install/enable it.

Stable Sando release tags are synced to this marketplace daily. Codex CLI users can refresh the catalog with `codex plugin marketplace upgrade yuzushi` to pick up the latest Sando release.
