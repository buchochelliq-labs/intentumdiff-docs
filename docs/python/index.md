# Python library and CLI

```bash
pip install --pre intentumdiff-python
```

The current version is a pre-release, so `--pre` is needed.

Requires **Python ≥ 3.12**. The wheel is self-contained — see [Getting started](../getting-started.md).

!!! note "Two names, one package"

    The **distribution** is `intentumdiff-python` (what you `pip install`). The **import
    package** is `intentumdiff` (what you `import`). This mismatch is normal on PyPI, and it is
    why the install command and the import line do not look alike.

## The library

```python
from intentumdiff import SemanticDiffer

old = "def greet(name):\n    return 'hi ' + name\n"
new = "def greet(name):\n    if not name:\n        return None\n    return 'hi ' + name\n"

diff = SemanticDiffer().diff_strings(old, new, "example.py")

for change in diff.changes:
    print(change.change_type, change.description)
```

```text
ChangeType.ADDITION Insert -> conditional('if not name: return None')
```

The third argument is a **filename**, not a path that must exist. It is how the engine picks a
parser, so the extension matters even for source held in memory.

## The CLI

The package installs an `intentumdiff` command. It is also runnable as a module, which is
useful when several interpreters are on your `PATH`:

```bash
python -m intentumdiff --help
```

Both forms are equivalent.

### Commands

| Command | What it does |
|---|---|
| `file` | Diff two local files |
| `git` | Diff files or commits in a git repository |
| `impact` | Show what else uses the functions a git change broke (Python) |
| `github-pr` | Parse a GitHub pull request URL into a review target |
| `gist-diff` | Parse a GitHub Gist URL into a diff target |
| `assets` | Perceptual diffs for non-text assets such as images |
| `guardrails` | Check protected-config guardrail policy |
| `index` | Pre-index a git repository to warm caches |
| `cache` | Inspect or manage the local cache database |
| `diagnostics` | Query local diagnostics |
| `live-server` | Start the editor-facing LiveServer JSON protocol |

Every command takes `--help`. Run it — the help text is generated from the code and is
therefore always correct, which is more than can be promised for any table in a document.

```bash
intentumdiff file --help
```

### Two files

```bash
intentumdiff file old.py new.py
```

### Inside a git repository

```bash
intentumdiff git                         # every changed file
intentumdiff git shop/pricing.py         # one file
intentumdiff git --old HEAD~1 --new HEAD # a commit
```

`git` is the command most reviewers spend their time in: it compares against a ref rather than
requiring you to materialise two files yourself.

<figure markdown="0">
  <video controls muted loop playsinline preload="metadata"
         poster="../assets/cli/review.png"
         style="width:100%;border-radius:6px;display:block">
    <source src="../assets/cli/review.mp4" type="video/mp4">
    Your browser cannot play embedded video.
    <a href="../assets/cli/review.mp4">Download the clip</a> instead.
  </video>
  <figcaption>A rename, a changed signature and three behaviour edits, told apart — recorded with 0.0.3b6</figcaption>
</figure>

### Protected settings

A change to something `intentumdiff.yaml` marks as protected is reported before anything else.

<figure markdown="0">
  <video controls muted loop playsinline preload="metadata"
         poster="../assets/cli/guardrail.png"
         style="width:100%;border-radius:6px;display:block">
    <source src="../assets/cli/guardrail.mp4" type="video/mp4">
    Your browser cannot play embedded video.
    <a href="../assets/cli/guardrail.mp4">Download the clip</a> instead.
  </video>
  <figcaption>The database host is marked immutable in intentumdiff.yaml</figcaption>
</figure>

### What a change affects

```bash
intentumdiff impact
```

`impact` lists the code that uses what a change deleted, renamed or gave a different signature,
including files the change did not touch. `--depth 2` adds the users of those.

<figure markdown="0">
  <video controls muted loop playsinline preload="metadata"
         poster="../assets/cli/impact.png"
         style="width:100%;border-radius:6px;display:block">
    <source src="../assets/cli/impact.mp4" type="video/mp4">
    Your browser cannot play embedded video.
    <a href="../assets/cli/impact.mp4">Download the clip</a> instead.
  </video>
  <figcaption>Nobody updated the callers, so they are listed</figcaption>
</figure>

It covers Python. Calls it cannot resolve are not listed, so an empty answer does not prove that
nothing breaks.

### The live server

`live-server` speaks the JSON protocol the VS Code extension uses. You are unlikely to run it
by hand, but it is a documented, stable surface if you want to build your own front end.

## Suppressing the banner

The CLI prints a banner when attached to a terminal. In scripts and CI:

```bash
intentumdiff --no-banner file old.py new.py
```
