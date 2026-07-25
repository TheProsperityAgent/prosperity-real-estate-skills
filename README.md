# Claude Skills for Real Estate Agents

**Free Claude skills for real estate agents**, built by [Al & Victoria Pinder](https://theprosperityagent.com/claude-for-real-estate-agents/), The Prosperity Agent, ICON agents at eXp Realty.

Every skill is **Fair Housing compliant by default**. We do not knock a town, builder, neighborhood, platform, or competing agent. These are the free, run-it-yourself versions of the work agents do every week.

New to Claude? Start with the [beginner guide for real estate agents](https://theprosperityagent.com/claude-for-real-estate-agents/). Want the full picture? See [Our Stack](https://theprosperityagent.com/claude-code-for-real-estate-agents/) and [every AI tool we run and what it costs](https://theprosperityagent.com/ai-tools/).

## The free skills

1. **[`listing-description`](skills/listing-description/)** — Turn the facts of a listing into compelling, Fair-Housing-compliant MLS remarks plus a short social caption. [How it works.](https://theprosperityagent.com/ai-tools/listing-copy/)
2. **[`connect-mls-to-claude`](skills/connect-mls-to-claude/)** — **MLS integration with Claude Code.** Bring your own MLS and county data into Claude so it works from real numbers, not guesses: market reports, comps, and listing analysis. [How it works.](https://theprosperityagent.com/ai-tools/mls-county-data/)
3. **[`fair-housing-overlay`](skills/fair-housing-overlay/)** — The compliance foundation. Load it alongside any skill so your AI output stays Fair-Housing safe. [How it works.](https://theprosperityagent.com/ai-tools/brand-voice/)
4. **[`quick-start-3-wins`](skills/quick-start-3-wins/)** — Three workflows you can run in your first 15 minutes with Claude. [How it works.](https://theprosperityagent.com/ai-tools/claude-code/)

Want the bigger picture? See [15 Claude Skills for Real Estate Agents](https://theprosperityagent.com/2026/06/15-claude-skills-for-real-estate-agents/) for the full list of jobs Claude can run.

## Example output

Real run of `listing-description` with `fair-housing-overlay` loaded. Input: a $385K 4-bed/2.5-bath, 2,150 sq ft, 0.6-acre lot, built 2018, primary on main, screened porch, fenced yard.

> Four-bedroom plan with the primary suite on the main level and a screened back porch that opens to a level, fenced backyard. Three more bedrooms upstairs plus a bonus room give you flex space for an office or playroom. Two-and-a-half baths, 2,150 square feet on a 0.6-acre lot. Built in 2018 — recent systems and current finishes throughout. Indoor flow is open from the kitchen through the family room to the screened porch, and the main-level primary makes single-story living right there if you want it. Hardwood floors on the main level, granite counters, stainless appliances. Twelve minutes to the regional medical center.

145 words — at the MLS cap, zero clichés, zero Fair Housing violations. The hand-written "before" version of this same listing had **eleven separate compliance issues** ("great schools," "family-friendly," "won't last long"...). Full side-by-side with every violation annotated: [`skills/listing-description/examples/before-after.md`](skills/listing-description/examples/before-after.md). Every skill in this repo ships with its own `examples/` folder — before/after runs and failure modes, not just instructions.

## MLS integration with Claude Code

The [`connect-mls-to-claude`](skills/connect-mls-to-claude/) skill is how you give Claude your real numbers. Export your MLS and county data, load it, and Claude can build market reports, run comps, and analyze a listing from the actual data instead of guessing. It is the connector most agents are missing. [Full walkthrough.](https://theprosperityagent.com/ai-tools/mls-county-data/)

## Install

1. Install Claude Code: https://claude.ai/download
2. Add the marketplace: `/plugin marketplace add TheProsperityAgent/prosperity-real-estate-skills`
3. Install the skills: `/plugin install real-estate-skills@prosperity-real-estate-skills`
4. Always load `fair-housing-overlay` alongside the others. It is the compliance floor.
5. Start with `quick-start-3-wins`.

Prefer to clone instead? `git clone https://github.com/TheProsperityAgent/prosperity-real-estate-skills.git`

## Want the version that runs without you?

These free skills are the manual version. You run them when you sit down at the keyboard.

The agents who partner with Al & Victoria get the advanced set: the work that runs on a schedule and does itself, including

- automated lead follow-up the moment a new lead comes in,
- your daily market and listing content created and scheduled for you,
- a compliance check on every piece before it goes out,
- your CRM and your social tools wired together so they talk to each other.

That is the difference between using AI and handing it the wheel. See [Our Stack](https://theprosperityagent.com/claude-code-for-real-estate-agents/), or if you want that built for your business, reach out at [theprosperityagent.com](https://theprosperityagent.com).

To be straight with you: partnering means joining eXp Realty and naming us as your sponsor, and we receive revenue share when you do. The four skills above are free and MIT licensed either way — they are yours whether you ever talk to us or not.

## Compliance baked in

Every skill here is built to be Fair Housing compliant, TCPA-aware, and MLS-rule respecting by default: no school references, no demographic targeting, no scarcity language that hurts MLS data quality, and always positive. We do not knock a town, builder, platform, or competing agent.

The `fair-housing-overlay` skill is the foundation. Load it alongside any other skill, and when the rules change you update one place.

## License

MIT. Use it, fork it, modify it, ship it. If you build something on top, tag us at [@theprosperityagents on YouTube](https://youtube.com/@theprosperityagents).

## Built by

**Al & Victoria Pinder** · The Prosperity Agent · ICON Agents, eXp Realty
Licensed real estate agents, eXp Realty · NC Real Estate Licenses #334543 and #335051
[theprosperityagent.com](https://theprosperityagent.com)

Not affiliated with or endorsed by Anthropic. Claude and Claude Code are products of Anthropic.

Companion to the [Claude Code for Realtors](https://youtube.com/@theprosperityagents) series.
