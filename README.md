# Agen Skill Set

Preview a loading screen, build a review form, or find out why a product photo appears late. Each of these three tasks has its own **skill**: a set of instructions you can call by name in GitHub Copilot Chat for VS Code.

![Three frontend tools illustrated: a component state switcher for /state-machine, a review form for /shadcn, and a request timeline for /web-perf.](assets/skill-guide.svg)

[Preview a state](#preview-an-existing-component) · [Build a component](#build-with-shadcnui) · [Diagnose a delay](#diagnose-a-slow-page) · [Install a skill](#install-and-run-a-skill)

## Which skill fits your task?

Take one product page: its reviews panel has a loading message, a button to write a review, and a large photo above it. The right skill depends on which part you want to work on.

### Preview an existing component

**The reviews load too fast to inspect the loading message.** Use [`/state-machine`](skills/state-machine/SKILL.md) to open the real panel on a temporary page with mock data. A switcher lets you hold one state on screen or jump to another without waiting for a request to fail.

```text
/state-machine Show me the states our product reviews panel already supports.
```

**What you get:** a preview URL and a list of states the component actually supports. Missing states are flagged, not invented. Ask Copilot to remove the preview when you're done.

### Build with shadcn/ui

**Visitors can read reviews but can't write one yet.** Use [`/shadcn`](skills/shadcn/SKILL.md) to build the dialog in the product page itself. It checks your project's `components.json` and installed components before choosing buttons, fields, and styles.

```text
/shadcn Add a “Write a review” dialog using our existing form components.
```

**What you get:** a code change that uses your project's UI components. The Copilot adaptation asks before downloading packages.

### Diagnose a slow page

**The product title appears, but the main photo takes longer.** Give [`/web-perf`](skills/web-perf/SKILL.md) the running page. A browser trace can distinguish a late image request from a slow download or a delay after the image arrives.

```text
/web-perf On the product page, find out why the main photo appears late.
```

**What you get:** findings tied to browser requests or code, with suggested fixes. If tracing tools are unavailable, the skill identifies which timings it couldn't measure.

## Install and run a skill

1. **Choose a folder.** [Download the ZIP](https://github.com/ilham1421/agen-skill-set/archive/refs/heads/main.zip), extract it, and open [skills/](skills/).
2. **Copy the whole skill.** Place its folder in `.github/skills/` in your project. For example, the preview skill should have its instructions at `.github/skills/state-machine/SKILL.md`.
3. **Try a prompt.** Open your project in VS Code, start a new Copilot Chat, and type `/`. Select the skill and try one of the examples above.

To use a skill across projects on Windows, copy its folder into `%USERPROFILE%\.copilot\skills\` instead. Compare any existing copy before replacing it. If the command doesn't appear, check the [supported skill locations](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference#_skill-locations), then run **Developer: Reload Window**.

## Credits and licenses

This collection brings together work from three upstream projects. Each skill keeps its original license.

| Skill | Upstream source | License |
| --- | --- | --- |
| `state-machine` | [Jakub Krehel, `19ab1fa`](https://github.com/jakubkrehel/skills/tree/19ab1fa176a2f28d426567108ff1f3d816af58b1/skills/state-machine) | [MIT](skills/state-machine/LICENSE) |
| `shadcn` | [shadcn/ui, `05e7346`](https://github.com/shadcn-ui/ui/tree/05e734641b76aec67a1bed32b0ef9fee28a02047/skills/shadcn) | [MIT](skills/shadcn/LICENSE.md) |
| `web-perf` | [Cloudflare, `0e09df4`](https://github.com/cloudflare/skills/tree/0e09df4cdbd66350c9d4d3b07e888fc58b3d229b/skills/web-perf) | [Apache 2.0](skills/web-perf/LICENSE) |
