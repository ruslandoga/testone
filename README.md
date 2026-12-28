# testone

We want a small coding environment we can own and change. We’ll
[compare Conductor, Pi, Pi Roam, Rex and others](https://github.com/ruslandoga/testone/issues/5)
to find ideas worth borrowing.

## Switch between unfinished tasks

This is the first part of Conductor we want to replace. There’s no app yet.

1. Ask “What if the file is empty?” in task A’s chat. Leave your edit uncommitted.
2. Work on task B in the same repo without mixing the edits.
3. Return to A with its files and conversation intact. You know to test an empty file next.

## Try the review prompt today

Before editing, paste [the prompt](prompts/testone.md) into your Codex chat
to challenge an overcomplicated solution. The [roadmap](https://github.com/ruslandoga/testone/issues/1)
includes a [trial against ordinary chat on three changes](https://github.com/ruslandoga/testone/issues/2).

## Use Matt Pocock’s skills

Install the Codex plugin once if needed.

```sh
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

Start `codex` in the clone. Type `$` and choose `grill-with-docs` to question a
plan and record decisions. [Project settings](AGENTS.md) are included.

**`to-spec` publishes a public GitHub issue** labeled `ready-for-agent`.
Choose it in the same chat only when ready. Sign in with `gh auth login` if needed.
