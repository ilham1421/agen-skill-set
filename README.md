# Agen Skill Set

A collection of three frontend skills for GitHub Copilot in VS Code. Install only the one you need: preview a component in a hard-to-reach state, build with shadcn/ui, or find out why a page is slow.

## Choose a skill

| Skill | What you get |
| --- | --- |
| [`/state-machine`](skills/state-machine/SKILL.md) | A temporary page with your real component and mock data. Switch between loading, empty, error, and populated states without touching production data. |
| [`/shadcn`](skills/shadcn/SKILL.md) | A component change that fits your shadcn/ui project. The skill checks which components and CLI version you already have before suggesting additions. |
| [`/web-perf`](skills/web-perf/SKILL.md) | An investigation of a slow page using browser traces and network requests. Without tracing tools, the skill distinguishes code observations from measured timings. |

## Install one skill in VS Code

1. [Download the collection as a ZIP](https://github.com/ilham1421/agen-skill-set/archive/refs/heads/main.zip) and extract it.
2. Open `skills/` and copy the **entire folder** for the skill you want into `.github/skills/` in your project. Create the destination directory if needed. For `state-machine`, the result should be `.github/skills/state-machine/SKILL.md`.
3. Open that project in VS Code. Start a new Copilot Chat, type `/`, and select the skill.

To use the same skill across projects on Windows, copy it into `%USERPROFILE%\.copilot\skills\` instead. If a copy already exists, compare the folders before replacing it. If the skill doesn't appear in chat, run **Developer: Reload Window** and check its [skill location](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference#_skill-locations).

## Try it in chat

Give the skill a specific component or page. For example, in a project with an order table:

```text
/state-machine Preview the order table in its loading, empty, and error states.
```

For a component change, try `/shadcn Add an email field using our existing form components.` For a performance investigation, open the page and try `/web-perf Find what delays the main product image on this page.`

## Credits and licenses

Each skill retains its original license. The links point to the upstream revisions used in this collection.

| Skill | Upstream source | License |
| --- | --- | --- |
| `state-machine` | [Jakub Krehel, `19ab1fa`](https://github.com/jakubkrehel/skills/tree/19ab1fa176a2f28d426567108ff1f3d816af58b1/skills/state-machine) | [MIT](skills/state-machine/LICENSE) |
| `shadcn` | [shadcn/ui, `05e7346`](https://github.com/shadcn-ui/ui/tree/05e734641b76aec67a1bed32b0ef9fee28a02047/skills/shadcn) | [MIT](skills/shadcn/LICENSE.md) |
| `web-perf` | [Cloudflare, `0e09df4`](https://github.com/cloudflare/skills/tree/0e09df4cdbd66350c9d4d3b07e888fc58b3d229b/skills/web-perf) | [Apache 2.0](skills/web-perf/LICENSE) |

The bundled `shadcn` instructions are adapted for Copilot: they check the project's installed CLI first and ask before downloading packages.
