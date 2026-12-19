<img src="https://sorcerers.app/icon.png" alt="Sorcerer logo" width="48" align="right">

# oneline

<div align="left">

**A status line without the extra line.**

Mode, model, folder and a context meter on the footer line you already have.

<img src="assets/oneline-auto.png" alt="oneline footer in auto mode" width="800"><br>
<img src="assets/oneline-accept-edits.png" alt="oneline footer in accept edits mode" width="800"><br>
<img src="assets/oneline-plan.png" alt="oneline footer in plan mode" width="800"><br>
<img src="assets/oneline-bypass.png" alt="oneline footer in bypass permissions mode" width="800">

</div>

---

## Install

Inside Claude Code:

```
/plugin marketplace add Hugofsp93/oneline
/plugin install oneline@oneline
```

Then start a new session.

## Before and after

```
before  [Opus 5.5] 📁 my-project | 18% context
        ⏵⏵ auto mode on (shift+tab to cycle)

after   ⏵⏵ auto mode on · Opus 5.5 │ my-project ██░░░░░░░░ 18%
```

## Good to know

- No script to write and no `statusLine` setting needed.
- The keyboard hints on that line give way to make room. The keys still work.

## Uninstall

```
/plugin uninstall oneline@oneline
```

## More mods

Part of [sorcerer-mods](https://github.com/Hugofsp93/sorcerer-mods): small mods that make Claude Code cooler to work in.
