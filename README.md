# Computer Use Agent Task Planner for Grok

A computer-use agent task planner skill for Grok that breaks a desktop or browser job into safe, verifiable steps.

This computer use agent task planner is for creators and builders who use Grok and need a repeatable workflow instead of a one-off prompt. It solves this problem: You want an agent to operate a browser or desktop but fear it clicking the wrong thing or looping.

**Platform:** for Grok  
**Tier:** Advanced (Tinggi)

> Independent project for Grok. Not official and not endorsed by Grok.

## What it produces

A task plan: goal state, step list with verification after each step, stop conditions, and human-approval points.

## Install

To install this computer use agent task planner: paste `SYSTEM-PROMPT.md` as a system / custom instruction for Grok, then give your request in the chat. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (goal and starting state; apps/sites involved; actions that need approval (pay, send, delete)), then ask it to run the computer use agent task planner workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Upload 5 files to a dashboard.

Output (shortened):

> Step plan with per-file verification.

See `examples.md` for three worked examples.

## Guardrails

- Never bypass captchas, rate limits, or access controls.
- No credential handling beyond approved secure flows.

## FAQ

**Is this computer use agent task planner official?** No. It is an independent, MIT-licensed skill for Grok, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Multi Agent Fleet Coordinator Skill for Grok](https://github.com/Alkhasyyatulloh/grok-skill-multi-agent-fleet-coordinator)
- [MCP Server Design Planner Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-mcp-server-design-planner)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
