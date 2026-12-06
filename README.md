# Agen Skill Set

Three skills for frontend developers who use GitHub Copilot in VS Code. A *skill* is a folder of instructions and supporting files that teaches Copilot how to handle a particular task. You can copy one into your project and call it by name in chat.

## Which skill fits your task?

| If you want to… | Choose |
| --- | --- |
| See what a component looks like when data is missing or a request fails | [`/state-machine`](#preview-an-existing-component) |
| Build or fix part of an interface that uses shadcn/ui | [`/shadcn`](#build-with-shadcnui) |
| Find out what makes a running page slow or causes its layout to jump | [`/web-perf`](#diagnose-a-slow-page) |

### Preview an existing component

Use [`/state-machine`](skills/state-machine/SKILL.md) when a component already exists but a particular state is hard to see on demand. For example, a reviews panel might load too fast for you to inspect its loading message.

```text
/state-machine Show me the states our product reviews panel already supports.
```

You get a temporary page inside your app with the real component, mock data, and a switcher. You can hold the loading state on screen or switch straight to an error. If the component has no error state, the skill flags the gap rather than inventing one. When you're done, ask it to remove the preview.

### Build with shadcn/ui

Use [`/shadcn`](skills/shadcn/SKILL.md) when you want to change the interface itself. It reads your project's `components.json`, installed components, and package configuration so the change uses the conventions already in your code.

```text
/shadcn Add a “Write a review” dialog using our existing form components.
```

For that request, the result is a change to your product page: a dialog built from the project's buttons, fields, and dialog components. This Copilot adaptation checks what's installed first and asks before downloading packages.

### Diagnose a slow page

Use [`/web-perf`](skills/web-perf/SKILL.md) when the interface works but visitors wait for content or see it move as the page loads. Give it a running page and a symptom you can reproduce.

```text
/web-perf On the product page, find out why the main photo appears late.
```

With browser tracing tools, Copilot can compare when the browser requested the image, when it finished downloading, and when it appeared. You get findings and suggested fixes based on that evidence. Without a trace, it can still inspect available code or network requests, but it should tell you which timings it couldn't measure.

## Install and run a skill

1. [Download the ZIP](https://github.com/ilham1421/agen-skill-set/archive/refs/heads/main.zip), extract it, and open the [skills folder](skills/).
2. Copy the **entire folder for the skill you chose** into `.github/skills/` in your project. Create the destination if needed. For example, the preview skill's entry point should be `.github/skills/state-machine/SKILL.md`.
3. Open your project in VS Code and start a new Copilot Chat. Type `/`, select the skill, and describe the component or page you want it to work on.

To use a skill across projects on Windows, copy its folder into `%USERPROFILE%\.copilot\skills\` instead. Compare any existing copy before replacing it. If the command doesn't appear, check the [supported skill locations](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference#_skill-locations), then run **Developer: Reload Window**.

## Credits and licenses

This collection brings together work from three upstream projects. Each skill keeps its original license.

| Skill | Upstream source | License |
| --- | --- | --- |
| `state-machine` | [Jakub Krehel, `19ab1fa`](https://github.com/jakubkrehel/skills/tree/19ab1fa176a2f28d426567108ff1f3d816af58b1/skills/state-machine) | [MIT](skills/state-machine/LICENSE) |
| `shadcn` | [shadcn/ui, `05e7346`](https://github.com/shadcn-ui/ui/tree/05e734641b76aec67a1bed32b0ef9fee28a02047/skills/shadcn) | [MIT](skills/shadcn/LICENSE.md) |
| `web-perf` | [Cloudflare, `0e09df4`](https://github.com/cloudflare/skills/tree/0e09df4cdbd66350c9d4d3b07e888fc58b3d229b/skills/web-perf) | [Apache 2.0](skills/web-perf/LICENSE) |
