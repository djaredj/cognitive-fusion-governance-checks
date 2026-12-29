# Cognitive Fusion AI Governance Checks

![icon](.claude-plugin/icon.png)

Fourteen guided self-checks for the AI governance questions that boards, risk owners, compliance leads and IT teams are being asked right now. Each check is a skill: Claude asks eight to ten questions one at a time, scores each answer Green, Amber or Red, and finishes with a short findings report and the first three things to fix.

The checks are complete on their own. Nothing to buy, no account, no setup.

## What it does and doesn't do

- **Runs entirely in your conversation.** The skills are instructions only: no scripts, hooks, MCP servers or network calls.
- **Sends nothing anywhere.** The plugin collects no data. Your answers stay in your Claude conversation, under your own Claude settings.
- **Never changes your systems.** If you have other tools connected, a check may offer to look an answer up for you; it never edits anything.
- **Not legal, insurance or security-engineering advice.** Each report produces questions for your counsel, broker or engineers.

## The checks

| Skill | Check | The question it answers |
|---|---|---|
| `agentic-browser-exposure-check` | The Agentic Browser Exposure Check | Can a browser act inside your logged-in apps without anyone deciding it should? |
| `ai-claims-ledger-check` | AI Claims Ledger Check | Twelve AI claims to trace to evidence before your 10-K |
| `ai-exclusion-gap-check` | AI Exclusion Gap Check | Ten questions to ask before you sign your next renewal |
| `ai-fluency-record-check` | The AI Fluency Record Check | Could you show the evidence behind your board's AI expertise and your staff's AI literacy? |
| `ai-questionnaire-readiness-check` | The AI Questionnaire Readiness Check | Could you answer the AI section of your next customer security questionnaire this week? |
| `connector-provenance-check` | The Connector Provenance Check | Every connector your agents use is a vendor that never went through onboarding |
| `emotion-ai-exposure-check` | The Emotion AI Exposure Check | Does any tool infer how your employees feel? |
| `human-in-the-loop-reality-check` | Human-in-the-Loop Reality Check | Three numbers that show whether your human reviewer counts |
| `model-sunset-check` | The Model Sunset Check | Which of your production prompts depend on a model with a shutdown date? |
| `nine-second-gate-check` | The 9-Second Gate Check | Can one AI agent delete production and the backups? |
| `orphaned-agent-sweep` | Orphaned Agent Sweep | What still runs under the names of people who left? |
| `out-of-scope-ai-check` | The Out-of-Scope AI Check | Which of your AI tools fell out of your model inventory on April 17? |
| `synthetic-content-disclosure-check` | The Synthetic Content Disclosure Check | Do your AI-made images, video, audio and text carry the labels the EU now expects? |
| `traiga-evidence-check` | The TRAIGA Evidence Check | If a Texas complaint lands, could you answer the Attorney General in 60 days? |

## Example prompts

1. "Run the AI exclusion gap check before our insurance renewal next month."
2. "We still call gpt-5 in two production workflows. Run the model sunset check with me."
3. "Our bank's model inventory dropped our generative AI tools in April. Walk me through the out-of-scope AI check."
4. "Do the orphaned agent sweep for a 200-person company that uses Copilot agents and Zapier."
5. "We deploy AI in Texas. Run the TRAIGA evidence check and write up the findings."

## Install

- **Claude (claude.ai, desktop, Cowork):** add it from the plugin directory once listed.
- **Claude Code:** `/plugin install cognitive-fusion-governance-checks --marketplace djaredj/cognitive-fusion-governance-checks`
- **Other agents (Codex, Cursor and more):** the same skills are in [cognitive-fusion-free-checks](https://github.com/djaredj/cognitive-fusion-free-checks) for `npx skills add`.

## Keeping the checks current

The rules these checks cover change often. Each check names its sources and the date they were checked. Report anything out of date in [Issues](https://github.com/djaredj/cognitive-fusion-governance-checks/issues).

## Support

Questions or problems: open an issue or email djj@cognitivefusion.systems. More checks and the full kits: https://cognitivefusion.systems/kits/

## License

[CC BY-NC-ND 4.0](LICENSE): free to use and share with credit; no commercial redistribution or modified versions.

---

_Disclosure: Dee Jared Johnson uses Claude and is a Claude Partner Network member. Independent; not endorsed by Anthropic or any vendor named._

_Cognitive Fusion™ · CognitiveFusion Systems LC_
