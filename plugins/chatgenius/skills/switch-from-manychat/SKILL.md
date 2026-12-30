---
name: switch-from-manychat
description: Rebuild ManyChat, Chatfuel or other DM automations in ChatGenius from screenshots, pasted text or a description, then plan a cutover without double replies. Use when the user wants to switch, migrate, copy, or recreate automations from another tool.
argument-hint: "[screenshots or a description of the old automations]"
---

# Move from another DM tool

There is no file import. Work from screenshots of each automation, pasted messages, or the user walking you through it. That is enough to rebuild it properly.

## 1. Inventory

Ask for a screenshot of the automation list first, then of each live automation. Transcribe every one into a table: trigger, keywords and match type, which posts, each message word for word, buttons and links, tags and fields, conditions, delays, and where it ends. Mark anything cut off or unreadable and ask for that part. Never fill a gap with a guess.

Ask which ones still bring in people. Old accounts are full of dead automations, and those should not be moved.

## 2. Map it

| Old tool | ChatGenius |
|---|---|
| Comment keyword with one DM | Comment trigger |
| Comment keyword with several steps | Flow with source `comment` |
| DM keyword | Flow with source `dm` |
| Story reply, story mention, ad entry | Flow sources `story_reply`, `story_mention`, `ad_referral` |
| "AI understands what they want" entry | Flow source `ai_intent` |
| Message, buttons, question, condition, randomizer, delay | `message`, `collect_input`, `condition`, `randomizer`, `delay` |
| AI step | `ai_step` |
| Webhook or external request | `http_request` |
| Start another automation | `goto_flow` |
| Follow gate | Trigger button with `followers_only`, or an `is_follower` condition |
| Default reply | The ChatGenius AI with instructions and FAQs |

Read `get_flow_node_catalogue` before mapping. It is the truth for limits, such as three buttons per message, 20 characters per button and a 24-hour maximum delay. Where something has no match, say so and offer the closest honest option. Contacts and chat history do not move with this process.

## 3. Improve while moving

Look for what a rebuild should fix, and show each as a choice:

- Several automations that differ only by link: one trigger with `post_links`.
- Long menus of buttons that stand in for questions: the AI plus FAQs.
- Follow-ups set longer than 24 hours after the customer's last message, which Instagram and Facebook do not allow for normal messages.
- Two automations fighting over one keyword.
- Dead links, expired offers and old prices.

## 4. Build, all switched off

Save triggers with `draft: true` and flows with `create_flow`, which always makes a draft. Loop `validate_flow` until `errors` is empty. Check the plan's trigger, flow and node limits before starting. If everything does not fit, rank by what still brings people in and let the user choose.

## 5. Parity report

One row per old automation: moved the same, moved and improved (what changed), merged, dropped (why), or cannot be matched. Show message text side by side wherever wording changed.

## 6. Cutover

Meta allows one private reply per comment, so if both tools are live on a keyword, whichever answers first wins. For each automation, in this order:

1. The user switches off that keyword in the old tool.
2. You switch on the ChatGenius version, after a yes.
3. Run `simulate_comment`, then the user comments from a second account.
4. Check the result with `get_comment_trigger_stats` or `list_flow_sessions`.

Move the least busy automation first. Keep the old tool's copy paused, not deleted, until the new ones have run for a week. To go back, pause ours and switch theirs on.
