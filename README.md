# orgen-skills

Orgen's organizational skills, published as a Claude plugin marketplace for Claude Desktop (3P) and Claude Code.

This repository is **public** so that Claude Desktop can fetch it without a GitHub account. Do not put secrets, customer data, or internal-only procedures here.

## Plugins

| Plugin | Skill | What it does |
| --- | --- | --- |
| `pirate-reader` | `pirate-reader` | Rewrites or summarizes text in a pirate voice |
| `exec-tldr` | `exec-tldr` | Turns long content into a short executive summary |

## Layout

```text
.claude-plugin/marketplace.json        # marketplace catalog
plugins/<plugin>/.claude-plugin/plugin.json
plugins/<plugin>/skills/<skill>/SKILL.md
```

## Add a new skill

1. Create `plugins/<name>/.claude-plugin/plugin.json`.
2. Add `plugins/<name>/skills/<name>/SKILL.md` with `name` and `description` frontmatter.
3. Add the plugin to `.claude-plugin/marketplace.json` with `"source": "./plugins/<name>"`.
4. Commit the files directly. Git submodules are not supported.

## Claude Desktop configuration

Add this entry to `allowedPluginMarketplaces` in the tenant's Claude Desktop template (Admin → Organization → Integrations → Claude Desktop):

```json
{
  "source": "github",
  "repo": "Orgen-io/orgen-skills",
  "installationPreference": "available"
}
```

To install the plugins automatically (`auto_install` or `required`), pin `ref` to a full 40-character commit SHA. This is required because the repository is public.

## Claude Code

```bash
/plugin marketplace add Orgen-io/orgen-skills
```
