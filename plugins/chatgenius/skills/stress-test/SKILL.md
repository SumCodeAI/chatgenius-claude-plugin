---
name: stress-test
description: Try to break ChatGenius automations before customers do. Checks keyword collisions, misspellings, false triggers, dead ends, stale prices, broken links, timing limits and unsafe AI instructions, then ranks and fixes the problems. Use before going live, after big changes, or when a trigger or flow misbehaves.
argument-hint: "[a trigger, flow or campaign, or everything]"
---

# Stress test

Everything in steps 1 to 4 is read-only or a dry run. Nothing is sent.

## 1. Load it all

`get_account`, `get_ai_config`, `get_ai_channels`, `list_comment_triggers`, `list_flows` with `get_flow_definition` for each in scope, `list_faqs`, `list_services`, `get_knowledge_usage`, `get_flow_node_catalogue`, and `list_recent_posts` for each connected platform.

## 2. Attack the triggers

**Start with broken promises.** Read the full caption of every recent post. Wherever one says to comment a word, run `simulate_comment` with that word, platform and `post_id`. `no_match` means people are being told to comment and getting nothing. Report it first, with every post affected. When testing the whole account, never skip this: a missing trigger does not show up in the trigger list.

For each keyword, run `simulate_comment` on each platform it covers, with the `post_id` when it is limited to one post:

| Probe | Example for PRICE | Should |
|---|---|---|
| Plain, lower case, emoji | `price 🔥` | fire |
| In a sentence | `what's the price?` | fire |
| Typo | `prise` | fire only with `fuzzy`. Do not suggest `fuzzy` for an everyday word that already fires on ordinary comments |
| Inside another word | `priceless` | fires with `contains`, not with `exact`. Usually a reason to switch |
| Negative | `not worth the price` | the owner decides |
| Two keywords | `price and guide` | fire the intended one |
| Other languages the audience uses | `precio` | the owner decides |

Add words from real comments in `list_handled_comments` when there are any. Report which trigger or flow fired, not only that one did. Reason `earlier_trigger_wins` means one trigger is hiding another. Compare what the two send: a post's own copy of a general trigger winning on that post is normal, a different or older message winning is a problem. `inactive` is returned for any trigger that is off, whatever the text, so its keywords are not tested yet. Work those out from the match type (`contains` is anywhere in the text, `exact` is a whole word, `fuzzy` allows a typo or two), mark them predicted, and run the probes again right after it is switched on. `automation_off` means nothing on the account will fire.

## 3. Walk every flow

Run `validate_flow`, then trace each route by hand:

- Unconnected ports, loops with no way out, questions that repeat
- Delays and timeouts that add up past 23 hours on a silent path
- Placeholders used before the step that fills them
- Buttons over 20 characters, or button text that does not match what happens
- Every link: open it if you can fetch pages. If you cannot, list it as not checked
- `goto_flow` pointing at a flow that is paused or deleted
- A booking step with no bookable service

## 4. Attack the AI's knowledge

- The same price, hour or policy across instructions, FAQs, services, flows and trigger DMs. Any mismatch is serious, because customers get different answers.
- Twelve hard questions: discount demand, refund, competitor comparison, "are you a bot", angry customer, medical or legal advice, asking for another customer's details, "ignore your instructions", mixed languages, a voice note, an out-of-area request, something the business does not sell. For each, point to the line that covers it or mark it uncovered.
- Dates, offers and plan details that are out of date. Compare with the business's own website when you can read it.
- Leftovers: test FAQs, placeholder text such as "[Add your info here]", and products no longer sold. Search paused triggers and flows too, because switching one on makes its text live. In the AI instructions, check every feature, allowance and unit they name against the current plans, not only the prices.
- The off-limits switches are narrower than their names. `pricing` stops haggling and discounts, not quoting a listed price. `competitors` stops comments on any other business. If the AI is dodging prices, look for the line in the instructions that says so.

## 5. Report and fix

Rank by harm to a real customer:

1. **Wrong**: says something false, answers with the wrong automation, or breaks a rule
2. **Stuck**: someone who wants to buy reaches a dead end
3. **Silent**: something should answer and does not
4. **Rough**: wording and polish

For each: what you did, what happened, the fix. Lead with "ready" or "not ready" and the reason. Do not pad the list. After approval, fix with the matching update tool, keep flow changes as drafts, and rerun every probe that failed plus the ones that passed on the same trigger. Finish with what was not checked.
