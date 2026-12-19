<div align="center">

# oneline

**A status line without the extra line.**

<img src="assets/preview.gif" alt="oneline in Claude Code: mode, model, folder and a context meter on the footer line under the prompt" width="760">

</div>

---

## What it does

Claude Code's status line always takes a row of its own, above the footer. **oneline** puts the same information on the footer line that is already there:

```
before  [Opus 5.5] 📁 my-project | 18% context
        ⏵⏵ auto mode on (shift+tab to cycle)

after   ⏵⏵ auto mode on · Opus 5.5 │ my-project ██░░░░░░░░ 18%
```

- **Model**, written the short way: `claude-opus-5-5` becomes `Opus 5.5`.
- **Folder** you are working in.
- **Context meter**: how full the context window is, refreshed after every answer.
- **Mode** stays as Claude Code draws it, color and all.

No script to write, no `statusLine` setting, no extra row. The keyboard hints on that line give way to make room; the keys still work.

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
