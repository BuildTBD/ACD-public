# Agent Centered Design: public resources

Methods, skills and tools from [Agent Centered Design](https://agentcentereddesign.org), shared
openly so you and your team can bring them into your own work with AI, adapt them, and pass
them along.

## About Agent Centered Design

Agent Centered Design (ACD) is a discipline for engineering the conditions for better agent
work. It treats AI agents as the customer of the systems, knowledge and handoffs they work
within.

Its mission: engineering the conditions for agents to deliver results you can trust and that
are distinctly yours. Continuous
improvement in ACD is measured on more than speed and cost: efficiency, efficacy,
productivity, and continuous transformation.

Learn more at [agentcentereddesign.org](https://agentcentereddesign.org).

## Resources

| Resource | Kind | What it is |
|---|---|---|
| [Wander](skills/wander/) | Skill | A collaborative research skill that puts an AI agent into invention mode. It explores several directions, shares discoveries as short lead cards, and asks you steering questions as a quick quiz, so each round aligns closer to your mission. Written for any LLM and tested in Claude; use the [copy/paste prompt](skills/wander/PROMPT.md) elsewhere. |

More will be added a little at a time. Each one is small, stands alone, and can be used
without the others.

## Install

**Claude Code.** This repository is a plugin marketplace. One line installs every skill in it:

```
/plugin install acd --marketplace BuildTBD/ACD-public
```

That line needs Claude Code 2.1.275 or later. On older versions, use two steps:

```
/plugin marketplace add BuildTBD/ACD-public
/plugin install acd@acd-public
```

Skills installed this way are named with the plugin prefix, for example `/acd:wander`.

**Any other assistant** (Claude apps, ChatGPT, Gemini, Copilot, or an LLM through its API).
Each resource's own README has copy/paste instructions. Nothing here requires Claude.

**By hand.** Every resource is a plain folder. Copy the one you want.

## How this repository is organized

| Folder | Holds | License |
|---|---|---|
| [`skills/`](skills/) | Agent skills: instructions an AI assistant loads and follows | MIT |
| [`tools/`](tools/) | Small runnable scripts, command-line helpers and MCP servers | MIT |
| [`methods/`](methods/) | Written practices, in plain Markdown | CC BY 4.0 |

## Follow along

New resources are published as [releases](https://github.com/BuildTBD/ACD-public/releases).
To hear about them, choose **Watch**, then **Custom**, then **Releases** at the top of this
page. A star helps other people find the repository, but it does not send you updates.

## Contributing

Reports of how you used or adapted something are the most useful contribution. Problems,
fixes and proposals are welcome too. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

- Skills and tools: [MIT](LICENSE).
- Methods: [Creative Commons Attribution 4.0](methods/LICENSE) (CC BY 4.0).

The licenses cover the content, not the names. You are welcome to say your work is based on
or adapted from Agent Centered Design or Wander. Please do not present your version as the
official one, or use the Agent Centered Design or Build TBD names in a way that suggests
endorsement.

## About

Created by Cory Nation, founder of Build TBD, LLC, which stewards Agent Centered Design.
