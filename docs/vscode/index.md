# VS Code extension

The extension puts intent into the editor you already use. It does **not** replace the diff
editor — VS Code's native diff stays exactly as it is, and IntentumDiff annotates it.

!!! important "It needs the engine"

    The extension is a thin front end over the `intentumdiff` command. Install the engine
    first — see [Getting started](../getting-started.md). Without it the extension has nothing
    to talk to.

## What you see

<figure markdown="0">
  <video controls muted loop playsinline preload="metadata"
         poster="../assets/vscode/tour-poster.jpg"
         style="width:100%;border-radius:6px;display:block">
    <source src="../assets/vscode/tour.mp4" type="video/mp4">
    Your browser cannot play embedded video.
    <a href="../assets/vscode/tour.mp4">Download the clip</a> instead.
  </video>
  <figcaption>One review from start to finish — about 35 seconds, no audio.</figcaption>
</figure>

!!! note "These pictures show 0.0.7, which is not released yet"

    The **Impact** view and **Check for leftover uses** arrive with extension 0.0.7. Everything
    else here is in 0.0.6 too. The engine in the pictures is the released 0.0.3b6.

### Changes, grouped by what they do

Open the **IntentumDiff** view in the Activity Bar. **Semantic Changes** lists guardrails and
behaviour first, then refactors, moves and content; formatting and noise stay folded. Click a
change to open it in VS Code's own diff editor.

<figure markdown>
![Semantic Changes on the left, with groups for guardrails, behaviour, refactors, content and images; the native diff of pricing.py on the right](../assets/vscode/review.png)
<figcaption>Changes on the left, the native diff on the right</figcaption>
</figure>

### The reason above the code

- **A line above each change** — `CATEGORY · why`, so the classification and its reason sit
  next to the code rather than in a panel you have to go and find
- **Colours by category**, bound to your theme
- **A peek view** for the detail behind a classification
- **Check for leftover uses** after a rename: the places in the repository that still say the
  old name

<figure markdown>
![Python code with a line above each change, including Renamed total to order_total and Check for leftover uses](../assets/vscode/codelens.png)
<figcaption>Each change says what it is, where it is</figcaption>
</figure>

### What your change broke elsewhere

The **Impact** view follows what you deleted, renamed or gave new parameters to the code that
uses it, including files you did not touch. Imports that will fail come first. Expand a place to
see what uses it in turn.

<figure markdown>
![The Impact view listing build_invoice, a failing import in invoice.py, and Basket.summary](../assets/vscode/impact.png)
<figcaption>Impact — nobody updated the callers, so they are listed</figcaption>
</figure>

It covers Python for now, and names the changed files it did not follow. Calls it cannot resolve
are not listed, so an empty view does not prove that nothing breaks. The same answer is
available [on the command line](../python/index.md#what-a-change-affects).

### Intent Review

One page for the whole change: a summary in a sentence, anything protected, then every change by
what it does.

<figure markdown>
![Intent Review: one guardrail to resolve, two behaviour changes to review first, two refactors, one content edit and one image change](../assets/vscode/intent-review.png)
<figcaption>Intent Review — where to start reading</figcaption>
</figure>

### Intent, evidence and release notes for one file

**Open Custom Review** shows one file with its own tabs. **Intent** answers "what did this change
actually do?".

<figure markdown>
![The Intent tab listing a rename, a changed signature and two behaviour changes, each with its reason](../assets/vscode/intent.png)
<figcaption>Intent — what changed, and why it was classified that way</figcaption>
</figure>

<figure markdown>
![The Evidence tab listing the change behind each classification with its line](../assets/vscode/evidence.png)
<figcaption>Evidence — the raw changes behind every classification, so a label can be checked</figcaption>
</figure>

<figure markdown>
![Release notes split into behaviour changes and internal changes](../assets/vscode/release-notes.png)
<figcaption>Release notes, generated from the diff rather than the commit messages</figcaption>
</figure>

### Guardrails

Changes to settings you marked as protected are pinned to the top, underlined in the diff,
listed in the Problems panel and shown in the status bar, because they are the ones that should
block a merge.

<figure markdown>
![A protected database host changed in deploy.yaml](../assets/vscode/guardrails.png)
<figcaption>Guardrails — a protected setting changed</figcaption>
</figure>

### It follows your theme

<figure markdown>
![The same review in a light theme](../assets/vscode/light-theme.png)
<figcaption>Light theme — chrome binds to your editor's colours, not a bespoke palette</figcaption>
</figure>

Risk is derived from the category rather than configured separately: behavioural changes
surface as behaviour, refactorings and moves as internal (for a rename or a changed signature,
check the callers), style as excluded, and guardrail
violations as critical.

## Editing while you review

The right-hand side of the diff is the **real working-tree file**, so it stays editable. Fix
something mid-review and the engine re-runs, refreshing the intent annotations as you type.

## Settings

| Setting | Purpose |
|---|---|
| `intentumdiff.executable` | Path or command name for the engine. Machine-scoped |
| `intentumdiff.ref` | The git ref to compare against |
| `intentumdiff.liveServer.engine` | `auto`, `native` or `python` |

`intentumdiff.executable` is machine-scoped on purpose: a workspace cannot override it, so
cloning a repository can never cause your editor to run a binary that repository chose.

## Theme

Chrome follows your editor theme rather than a bespoke palette, and change categories use
contributed colour IDs (`intentumdiff.semanticChanges.*`) which you can override:

```json
{
  "workbench.colorCustomizations": {
    "intentumdiff.semanticChanges.meaningful": "#e06c75"
  }
}
```

It is designed to read correctly in Dark+, Light+ and High Contrast.

## If it does not work

See [Troubleshooting](../troubleshooting.md) — the usual cause is that VS Code's `PATH` does not
include the environment the engine was installed into.
