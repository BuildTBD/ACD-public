# Contributing

Thank you for being here. This repository shares methods, skills and tools from
[Agent Centered Design](https://agentcentereddesign.org). Contributions of every size are
welcome, and the smallest ones are often the most useful.

## Ways to contribute

- **Tell us how you used something.** Open a Discussion, or an issue with the "Field report"
  template, and say what you tried, what happened, and what you changed. This is the most
  valuable contribution there is.
- **Report a problem.** If a skill misbehaves, an install step fails, or a sentence is
  unclear, open an issue. Say which assistant and version you used.
- **Improve what is here.** Fix a typo, tighten an instruction, add an install note for an
  assistant that is not covered. Open a pull request directly for small changes.
- **Propose something new.** Open an issue with the "Proposal" template before you build it,
  so we can agree on scope first.

## How the repository is organized

| Folder | Holds | License |
|---|---|---|
| `skills/` | Agent skills: instructions an AI assistant loads and follows | MIT |
| `tools/` | Small runnable scripts, command-line helpers and MCP servers | MIT |
| `methods/` | Written practices, in plain Markdown | CC BY 4.0 |

Each resource lives in its own folder and stands alone. Someone should be able to copy that
one folder and have everything they need.

Every resource folder has:

- A `README.md` that says what it is for, how to install it, and how to use it.
- No dependency on files outside its own folder.
- For skills: a copy/paste version for assistants that do not support skills, as
  [Wander](skills/wander/PROMPT.md) does.

## Pull requests

- Keep each pull request to one change.
- Write in plain language. Prefer short sentences and concrete examples.
- If you change a skill's behavior, say in the pull request how you tested it and in which
  assistant.
- If you add a resource, add its row to the table in the root `README.md`.

## Before anything is published

Publishing is permanent: a public repository is copied and cached the moment it is pushed.
Every pull request is checked against this list.

- [ ] No names of clients, employers, colleagues or private individuals.
- [ ] No private data: transcripts, logs, exports, screenshots, or records from real work.
- [ ] No credentials, keys, tokens, internal URLs or file paths from a private machine.
- [ ] Nothing copied from a private or proprietary codebase. Write it fresh for this repository.
- [ ] Examples use invented data.
- [ ] The resource works without any private system behind it.

## Licensing of contributions

By contributing, you agree that your contribution is licensed under the license of the folder
it goes into: MIT for `skills/` and `tools/`, CC BY 4.0 for `methods/`. You keep the
copyright to your work.

## Conduct

Be kind, be specific, and assume good intent. Disagree with ideas, not with people.
Maintainers may remove comments or contributions that are hostile or off topic.
