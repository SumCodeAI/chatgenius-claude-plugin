---
name: design-dm-flow
description: Design, build or repair a ChatGenius DM flow with branching, qualifying questions, follow gates, AI steps, booking, follow-up timing and A/B tests. Use when the user wants a multi-step conversation, a funnel, a quiz, lead qualification, or says a flow is losing people or not working.
argument-hint: "[what the flow should achieve]"
---

# Design a DM flow

## 1. Know the limits

Call `get_flow_node_catalogue` every time. It returns the nodes, their ports, and this account's plan limits, services, custom fields and existing flows. Do not build from memory. For a new flow, start from the closest blueprint in [references/blueprints.md](references/blueprints.md).

## 2. Design the conversation before the graph

Write it as a script: what the person thinks at each point, what we say, what they can do. Rules that hold up in DMs:

- Give value before asking for anything. The email question comes after the first useful thing.
- One question per message. Two sentences at most.
- Every message earns the next tap. If a step only passes someone along, delete it.
- Use buttons when there are two or three real answers. Use an `ai_step` when people answer in their own words. Long button trees are where people leave.
- Ask only what changes what happens next. If "budget" does not alter the path, do not ask it.
- Always leave a way to a real person.

## 3. Cover the paths people really take

For each step decide what happens when they tap, type something unexpected, ask a question, go silent, or have been here before. In graph terms: connect `output_timeout`, the `output_2` failure port on questions, AI steps and bookings, and the no-match port on conditions. An unconnected port just ends the conversation.

**The clock.** On Instagram and Facebook a flow can message someone only within 24 hours of their last message. A session past that is cancelled. Add up every delay and timeout along each silent path and keep it under 23 hours. A "3 day follow-up" will not send.

## 4. Build and validate

Write the definition, then loop `validate_flow` until `errors` is empty. Resolve each warning or explain why it is intended. Then walk every route from trigger to end yourself, as four people: ready to buy, curious, confused, and annoyed. Fix any route that repeats a question, sends a link twice, or ends without a next step.

Show the user the conversation as a readable script with branches, not JSON. After approval, `create_flow` saves it as a draft. It goes live only with `publish_flow`, after a separate yes.

## 5. Repair a flow that is losing people

1. `get_flow_analytics` for 30 and 90 days, and `get_flow_definition`. The numbers cover only the current version, so a flow republished recently can look empty. Check `other_version_runs_excluded` and `versions`, and pass `version` to read the one people actually used.
2. Find the step with the largest number of people lost, not only the worst percentage.
3. Read 10 to 20 sessions that ended there with `list_flow_events` and `node_key` (oldest first, so set `since`), then `list_flow_session_events`. Open the matching conversations to see what people actually typed.
4. Name the cause: wrong promise from the post, asking too early, unclear question, technical dead end, or simply the wrong people.
5. Change one thing, save with `update_flow` as a draft, and show before and after. Analytics are kept per published version, so note the version number and compare the two later.

If the drop is at the first message, the fix is usually the post or the keyword, not the flow.
