# ChatGenius for Claude

Build, launch and improve Instagram and Facebook DM automation by talking to Claude. The plugin connects Claude to your [ChatGenius](https://sumgenius.ai) account and adds eight skills that each finish a real job.

| Skill | What you get |
|---|---|
| `build-my-account` | A complete setup from your website, price list or old chats: AI instructions, FAQs, services, triggers and a flow, approved on one sheet |
| `switch-from-manychat` | Your old automations rebuilt from screenshots, a side by side parity report, and a cutover plan that avoids double replies |
| `launch-campaign` | One offer turned into hooks, caption, keyword, public replies, DM flow, objection answers and a go-live check |
| `design-dm-flow` | A branching flow built from tested blueprints, or a repair of the step where people drop off |
| `find-lost-leads` | An audit of real conversations: who wanted to buy, why they were lost, the fixes, and win-back drafts |
| `learn-my-voice` | An AI that writes like you, learned from your own replies and checked against ones it has not seen |
| `stress-test` | Collisions, misspellings, dead ends, conflicting prices and risky answers, found before customers find them |
| `plan-content` | A content plan built from what people ask in DMs, what performed, and where competitors are ahead |

Nothing goes live until you approve it.

Claude also gets the rest of the ChatGenius tools: contacts, bookings, flows, scheduled posts, competitor tracking and AI settings. WhatsApp and SMS conversations are included when your plan has those channels.

## Install

```
claude plugin marketplace add SumCodeAI/chatgenius-claude-plugin
claude plugin install chatgenius@sumgenius
```

Sign in with your ChatGenius account when Claude asks. In Claude Code, run `/mcp` and pick ChatGenius. There is no API key to copy. The connection works on every ChatGenius plan, including Free.

## Try it

- "Set up ChatGenius for my business. Here is my website."
- "Here are screenshots of my ManyChat automations. Rebuild them."
- "I'm launching a $49 workshop next Friday. Build the whole DM campaign."
- "Read my last 30 days of DMs and tell me which leads we lost and why."
- "The AI sounds like a robot. Make it sound like me."

## What it connects to and what it can do

The plugin contains instructions and one remote server, `https://sumgenius.ai/api/mcp`, run by SumGeniusAI LLC. It runs no code on your computer and has no hooks. What you ask Claude to look up or change in ChatGenius goes to that server and nowhere else from this plugin.

Some tools message real people, publish posts or change live automations. The skills tell Claude to show you the exact text and wait for your yes first. `find-lost-leads`, `learn-my-voice` and `plan-content` read your customer conversations to do their job. You approve access when you sign in.

Docs: https://sumgenius.ai/docs/mcp. Privacy policy: https://sumgenius.ai/privacy-policy. Help: info@sumgenius.ai.
