<div align="center">

# oneline

**Clean the useless info out of your Claude.**

*"I will permit it to pass over me and through me."* And when it has gone past, only one line will remain.

<img src="assets/preview.gif" alt="oneline in Claude Code: model, folder and a context meter at the end of the hint line under the prompt" width="760">

</div>

---

## What it does

Claude Code fills the line under the prompt with hints you stop reading after day one. **oneline** replaces them with what you actually check, and nothing more:

```
before  ⏵⏵ auto mode on (shift+tab to cycle) · ← for agents
after   ⏵⏵ auto mode on · Opus 5.5 │ my-project ███░░░░░░░ 31%
```

- **Mode** stays as Claude Code draws it, color and all.

- **Model**, written the short way: `claude-opus-5-5` becomes `Opus 5.5`.
- **Folder** you are working in.
- **Context meter**: how full the context window is, refreshed after every answer.

The keys still work: only the hint text (`(shift+tab to cycle)`, `? for shortcuts`, `esc to interrupt`) is gone. No status line script, no extra row, no settings.

## Install

Inside Claude Code:

```
/plugin marketplace add Hugofsp93/oneline
/plugin install oneline@oneline
```

Then start a new session.

## Uninstall

```
/plugin uninstall oneline@oneline
```

## Pairs well with

- [prompt-light](https://github.com/Hugofsp93/prompt-light): your prompts on a band in your theme's accent color.
- [fold-answers](https://github.com/Hugofsp93/fold-answers): fold long answers away and keep only your prompts.

<div align="center">

<sub>Made on Arrakis. The spice must flow.</sub>

</div>
