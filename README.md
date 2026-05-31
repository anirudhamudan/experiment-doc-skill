# experiment-doc — Claude Skill

A Claude Code skill that guides anyone running a metric-driven experiment — product managers, founders, growth and ops people — through writing a rigorous experiment doc, section by section.

Instead of staring at a blank template, you describe your problem or idea in plain language and Claude walks you through every section — asking the right questions, pushing back on weak hypotheses, and enforcing discipline (max 2 attacked sub-metrics, quickest possible MVP). At the end it produces a formatted document ready to share with your team.

**Best fit:** experiments where success can be expressed as movement in a metric tree (a head metric that breaks into sub-metrics). That covers most product and growth work. If your experiment doesn't decompose that way — a standalone metric, a pricing test, a qualitative question — the skill adapts rather than forcing the framing.

## What it covers

- Head metric + sub-metrics + the mathematical equation between them
- Current vs. target values for each metric
- Which sub-metrics you're attacking (capped at 2)
- Hypothesis per attacked sub-metric — with pushback if it's fuzzy
- Quickest MVP to test the hypothesis
- Experiment stages and timelines
- Resources needed
- Pre-mortem (ranked by failure probability + the single most critical assumption)
- BAU risks
- Self-evaluated checklist

## How it behaves

This skill is deliberately **not** a yes-machine. It treats your ideas as drafts to examine, not conclusions to endorse. If your hypothesis is weak, it will say so. If your MVP is too big, it will push back. If your sub-metrics aren't causally connected to your head metric, it will flag it.

## Installation

### Option 1 — Import the `.skill` file (recommended)

1. Download [`experiment-doc.skill`](experiment-doc.skill)
2. In Claude Code, run:
   ```
   /import experiment-doc.skill
   ```
   Or drag and drop the file into Claude Code if your version supports it.

### Option 2 — Manual install

1. Clone this repo or download [`skill/SKILL.md`](skill/SKILL.md)
2. Copy the `skill/` folder to your Claude skills directory:
   ```bash
   cp -r skill/ ~/.claude/skills/experiment-doc/
   ```
3. Register it by adding an entry to your skills manifest (Claude Code picks it up on next restart).

## Usage

Once installed, trigger it by saying anything like:

- "I want to run an experiment"
- "Help me write an exp doc"
- "We have a metric that's broken and I want to fix it"
- "I have an idea I want to test"

Claude will start the conversation and guide you through the rest.

## Template origin

The template structure comes from a battle-tested experiment doc format used by product teams. The key principles:

- **One head metric** — forces clarity on what actually matters
- **Metric equation** — makes the causal chain explicit; often reveals that a sub-metric isn't in the chain at all
- **Max 2 attacked sub-metrics** — you can't move too many things at once
- **Pre-mortem before you run** — surfaces hidden assumptions while there's still time to redesign
- **Critical assumption** — the single belief everything rests on; if it's wrong, the experiment is wrong

## License

MIT
