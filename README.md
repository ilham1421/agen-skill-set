# Agen Skill Set

Picture one product page. The reviews load too fast to inspect, the “Write a review” button opens nothing yet, and the main photo shows up last. This collection has one **skill** for each of those jobs: a folder of instructions you call by name in GitHub Copilot Chat for VS Code.

![A product page for a stoneware mug with three numbered pins. Pin 1 marks the loading reviews panel, pin 2 marks the “Write a review” button, and pin 3 marks the product photo.](assets/product-page-map.svg)

## One page, three jobs

Each pin marks a part of the page and the skill that works on it:

1. **Reviews panel**: [`/state-machine`](#1-see-every-state-of-a-component) puts the panel on a temporary page where you switch between loading, empty, and error on demand.
2. **“Write a review” button**: [`/shadcn`](#2-build-the-missing-dialog) builds the dialog behind it from components your project already has.
3. **Product photo**: [`/web-perf`](#3-find-out-why-the-photo-is-late) traces the page load to find what holds the photo back.

Once you've picked one, [install it](#install-and-run-a-skill) in three steps.

## 1. See every state of a component

> “The reviews load before I can look at the loading message.”

![A temporary page with a dark switcher that lists four states: loading, empty, error, and typical. The Reviews panel beside it changes as each state is selected.](assets/state-machine.svg)

[`/state-machine`](skills/state-machine/SKILL.md) puts your real component on a temporary page inside your app and feeds it mock data. A switcher beside it holds one state on screen for as long as you need, and each state has its own link. It works on one component per run.

```text
/state-machine Show me the states our product reviews panel already supports.
```

What you get:

- A preview URL and a list of the states the component's code can reach
- Arrow keys to step through the states, and `H` to hide the switcher for screenshots
- A note for each state the design expects but the code lacks, because the skill flags gaps and doesn't invent states
- A one-step cleanup when you ask Copilot to remove the preview

<details>
<summary>More about <code>/state-machine</code></summary>

- **Before you run it**: you need an app you can run locally. The preview is a temporary route inside that app, so you open it through your dev server.
- **Good to know**: Copilot never starts this skill on its own, so call it by name. It leaves your component untouched and asks first when a state can only be reached by editing it.
- **More prompts to try**:
  - `/state-machine Show the billing card as an owner and as a member.`
  - `/state-machine Show the audit log table with enough rows to paginate.`

</details>

## 2. Build the missing dialog

> “Visitors can read reviews, but there's no way to write one.”

![Five component files already in the project on the left. On the right, a “Write a review” dialog assembled from them, with each part labeled: DialogTitle, Field with Input, Field with Textarea, and Button.](assets/shadcn.svg)

[`/shadcn`](skills/shadcn/SKILL.md) changes the interface itself. Before it writes code, it reads your project's `components.json` and installed components, so the dialog is assembled from parts you already have.

```text
/shadcn Add a “Write a review” dialog using our existing form components.
```

What you get:

- A code change built from your project's own dialog, field, and button components
- shadcn/ui conventions applied along the way, such as a title on every dialog and `Field` components for form layout
- A question before any download, because this Copilot adaptation asks before it fetches packages

<details>
<summary>More about <code>/shadcn</code></summary>

- **Before you run it**: the skill is meant for a project that already uses shadcn/ui. It reads `components.json` to learn your setup.
- **Good to know**: it reaches for what you have first. That means existing components before custom markup, built-in variants before custom styles, and semantic colors such as `bg-primary` over raw values such as `bg-blue-500`.
- **More prompts to try**:
  - `/shadcn Our settings form uses plain divs for layout. Rebuild it with our Field components.`
  - `/shadcn Check our registries for a date picker before we build one.`

</details>

## 3. Find out why the photo is late

> “The title appears right away, and the photo arrives after everything else.”

![A page-load timeline with four requests. The photo, mug.jpg, is requested only after app.js finishes, so it becomes visible last.](assets/web-perf.svg)

[`/web-perf`](skills/web-perf/SKILL.md) investigates a running page. With browser tracing tools connected, such as [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp), it records a page load and reads the request timeline. A trace can show whether the photo was requested late, downloaded slowly, or held back after it arrived.

```text
/web-perf On the product page, find out why the main photo appears late.
```

What you get:

- Findings tied to specific requests or files, with suggested fixes
- The same audit for layout shifts, where content jumps as the page loads
- A list of the timings it couldn't measure when tracing tools are unavailable

<details>
<summary>More about <code>/web-perf</code></summary>

- **Before you run it**: give it a page it can open, such as a local dev server URL or a public address. Measured timings also need browser tracing tools.
- **Good to know**: it looks up current thresholds before it quotes a number, and it tells you when a page is already fast. For a site whose code you don't have, it reports what the browser shows and skips the code review.
- **More prompts to try**:
  - `/web-perf Find what makes the layout jump when the promo banner loads.`
  - `/web-perf Check whether any script on the home page blocks the first paint.`

</details>

## Install and run a skill

Each skill is one folder, and its supporting files must travel with `SKILL.md`. You need GitHub Copilot Chat in VS Code, and [Use Agent Skills in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills) explains how it loads skills. These steps install a skill for one project:

1. [Download the ZIP](https://github.com/ilham1421/agen-skill-set/archive/refs/heads/main.zip), extract it, and open [skills/](skills/). If you use Git, clone the repository instead:

   ```bash
   git clone https://github.com/ilham1421/agen-skill-set.git
   ```

2. Copy the folder for the skill you chose into `.github/skills/` in your project:

   ```text
   your-project/
   └── .github/
       └── skills/
           └── state-machine/
               ├── SKILL.md
               ├── switcher.md
               ├── agents/
               └── LICENSE
   ```

3. Open the project in VS Code, start a new Copilot Chat, and type `/`. Select the skill, then try the example prompt from its section above.

To use a skill across projects, copy its folder into your personal skills folder instead: `%USERPROFILE%\.copilot\skills\` on Windows, or `~/.copilot/skills/` on macOS and Linux. Compare any existing copy before replacing it. If the command doesn't appear, check the [supported skill locations](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference#_skill-locations), then run **Developer: Reload Window**.

To update a skill, replace its folder with a newer copy. To remove one, delete its folder. The [credits table](#credits-and-licenses) links the upstream revision each skill came from.

## Credits and licenses

This collection brings together work from three upstream projects. Each skill keeps its original license.

| Skill | Upstream source | License |
| --- | --- | --- |
| `state-machine` | [Jakub Krehel, `19ab1fa`](https://github.com/jakubkrehel/skills/tree/19ab1fa176a2f28d426567108ff1f3d816af58b1/skills/state-machine) | [MIT](skills/state-machine/LICENSE) |
| `shadcn` | [shadcn/ui, `05e7346`](https://github.com/shadcn-ui/ui/tree/05e734641b76aec67a1bed32b0ef9fee28a02047/skills/shadcn) | [MIT](skills/shadcn/LICENSE.md) |
| `web-perf` | [Cloudflare, `0e09df4`](https://github.com/cloudflare/skills/tree/0e09df4cdbd66350c9d4d3b07e888fc58b3d229b/skills/web-perf) | [Apache 2.0](skills/web-perf/LICENSE) |

The `shadcn` folder is adapted for Copilot: its instructions check the CLI your project already has and ask before downloading packages.

The illustrations are hand-written SVG files, described in [assets/README.md](assets/README.md). They animate unless your device asks for reduced motion, in which case they show a still frame.
