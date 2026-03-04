# cursed-dropkit-fresno

Dropkit package for the Fresno orchestration setup: high-judgment planning/review plus fast delegated execution.

## Included agents

- `fresno_main` (`mode: all`): pro-level reasoning, review, planning, and orchestration.
- `fresno_fast` (`mode: subagent`): flash execution worker for edits, diffs, and mechanical cleanup.
- `fresno_second` (`mode: subagent`): GPT-5.2 second-opinion polish pass for wording and formatting.

## Included skills

- `fresno-main-orchestration`: delegation and fan-out/fan-in orchestration pattern.
- `fresno-fast-execution`: bounded execution contract for fast worker tasks.

## Use in OpenCode plugin file

```ts
import { createFresnoDropkitPlugin } from "@cursed-factory/dropkit-fresno";

export const FresnoDropkit = createFresnoDropkitPlugin({
  service: "dropkit-fresno",
  namespace: "dropkit-fresno",
});
```

## Agent prompt: install this dropkit in OpenCode
<details>
<summary>Copy/paste install prompt</summary>

```md
Install `@cursed-factory/dropkit-fresno` into my OpenCode setup.

First ask me where to install it:
1) System level (`~/.config/opencode`)
2) Project level (`.opencode` in current repo)
3) Custom config dir path

After I choose, do all setup steps end-to-end:
- Add dependency in `<CONFIG_DIR>/package.json`:
  - `"@cursed-factory/dropkit-fresno": "<VERSION_OR_SOURCE>"`
- Add plugin wrapper file at `<CONFIG_DIR>/plugins/fresno_dropkit.ts`:
  - import `createFresnoDropkitPlugin` from `@cursed-factory/dropkit-fresno`
  - export plugin with:
    - `service: "dropkit-fresno"`
    - `namespace: "dropkit-fresno"`
- Run `bun install --cwd <CONFIG_DIR>`
- Verify by importing wrapper:
  - `bun --cwd <CONFIG_DIR> -e "import('./plugins/fresno_dropkit.ts').then(() => console.log('ok'))"`
- Confirm that Fresno agents/skills are available.

If I choose custom path, use that path exactly.
If package source is not published npm, ask whether to use `file:`, `git+https`, or `github:` source string.
```
</details>

Relevant OpenCode docs:

- https://opencode.ai/docs/
- https://opencode.ai/docs/config/
- https://opencode.ai/docs/plugins/
- https://opencode.ai/docs/agents/

Reference snippets (embedded so agents do not need web fetch):

```jsonc
// OpenCode config locations:
// - Global: ~/.config/opencode/opencode.json
// - Project: <repo>/opencode.json
// - Custom file: OPENCODE_CONFIG=/path/to/config.json
// - Custom dir: OPENCODE_CONFIG_DIR=/path/to/config-dir
```

```text
Plugin files auto-load from:
- ~/.config/opencode/plugins/
- .opencode/plugins/
```

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": ["@cursed-factory/dropkit-fresno"]
}
```

```markdown
---
description: Primary reasoning and review agent
mode: all
model: openrouter/google/gemini-3.1-pro-preview
---
```

```text
Agents are defined in markdown files under:
- ~/.config/opencode/agents/
- .opencode/agents/
```
