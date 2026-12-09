# mentor

A code review tool for junior developers that deliberately withholds the answer.

> **Status: early.** Most of this README describes the intended design. See [Status](#status) for what is actually built.

## Why this exists

Existing AI review tools optimise for one thing: merging the PR faster. They hand you the fix inline so you can accept it and move on. That is the right goal for a senior engineer with a queue to clear, and the wrong goal for someone still building judgment.

`mentor` optimises for the developer understanding the problem. It names what it found, explains the principle underneath, and phrases the finding as a question. The answer is there if you want it — behind a collapsed block you choose to open.

It is also meant to remember. Findings will be logged across pull requests, so the tool can tell you that error handling has come up in seven of your last twelve PRs. That is the thing a real mentor notices and no review bot tracks.

### On using AI to learn to code

The premise behind this tool is that you cannot evaluate code you could not have written yourself. A junior accepting generated code accumulates artifacts without accumulating the ability to tell good from bad.

The line worth drawing is not "never use AI." It is: **AI should not produce your first draft.** As a reviewer, an explainer, or a rubber duck, it is fine. That distinction is what this tool is built around — it reviews code you wrote, and it tries hard not to write any for you.

## Design rules

These are constraints, not aspirations. They are what makes the output different from every other review bot.

- **No fixes.** Findings describe the symptom and the principle. Suggested code is withheld by default.
- **Five findings maximum.** Ranked by severity. Forty inline comments teaches nothing and feels awful.
- **Nothing the linter already caught.** The repo's own linter and type checker run first; anything they flag is excluded. That forces attention onto what only a human-level reviewer catches.
- **Questions over directives.** "What happens to this handler if `user` is None?" rather than "add a null check."
- **Low confidence gets dropped.** One confidently wrong review and the developer either learns something false or stops reading.

### Severity

Anchored on consequence, not on how bad the code looks.

| Level | Meaning |
| --- | --- |
| High | Produces wrong behaviour or a security hole in a realistic scenario |
| Medium | Correct today, structured so it breaks under a foreseeable change |
| Low | Works and keeps working, but slows a future reader down |

Formatting, import order and line length are not findings. That is the linter's job.

## Modes

The commands exist but are placeholders; none of these modes is implemented yet.

**Changelog** (`mentor changelog`) — each PR proposes a changelog fragment; the real `CHANGELOG.md` is assembled on merge. Fragments avoid every PR conflicting with every other.

**Mentor** (`mentor review`) — code quality review under the rules above. `mentor check` will run the same review locally, before a PR is opened.

**Contextual mentor** (command not yet decided) — reviews the implementation against the stated intent of the feature, and comments on alternative approaches. Refuses to run unless the intent is written down. That constraint is itself the lesson.

## Status

Early, and partly done.

- [x] CLI scaffold
- [x] Diff extraction (merge-base, hunks, line numbers)
- [ ] File filtering
- [ ] Whole-file vs hunk-level policy
- [ ] Token budgeting
- [ ] Linter output capture
- [ ] Prompt assembly
- [ ] The reviewer itself
- [ ] `mentor check` (local pre-PR mode)
- [ ] GitHub Action

Nothing calls a model yet. The current work is the context assembler, on the principle that review quality is capped by what you feed it, and no amount of prompt tuning rescues bad context.

## Architecture

Mostly a deterministic pipeline, not an agent:

```
refs -> extract -> filter -> assemble context -> model -> validate -> render
```

The steps are known in advance, so the model does not choose them. One genuinely agentic step is planned: letting the model request files outside the diff, since a change calling `validate_session()` cannot be judged without that function's body, and you cannot know in advance which files it will want.

Findings are a single structured schema with multiple renderers — markdown for the local file, GitHub API calls for inline PR comments. One prompt, two surfaces.

## Stack

Python 3.11+, [Typer](https://typer.tiangolo.com/), [GitPython](https://github.com/gitpython-developers/GitPython), [unidiff](https://github.com/matiasb/python-unidiff), managed with [uv](https://docs.astral.sh/uv/). The Anthropic SDK will be used directly rather than through a framework (not yet added).

## Development

```bash
uv sync
uv run mentor --help
uv run pytest
uv run mypy src
uv run ruff check
```

Tests build real throwaway git repositories as fixtures, with global git config disabled so the host machine cannot influence the result.

## Planned distribution

A GitHub Action that runs the CLI in the user's own CI with their own API key. Nothing hosted, nothing to trust with your source. Findings post as PR comments and never touch the branch; only the history log persists, on an orphan branch nobody checks out.

## License

Not yet chosen.
