---
name: build-my-account
description: Build a complete ChatGenius setup from a website, price list, menu, old chats or a short interview. Produces AI instructions, FAQs, services, comment triggers and a DM flow in one pass. Use when the user just connected ChatGenius, asks what to do first, or says set this up for my business.
argument-hint: "[website URL, or what the business does]"
---

# Build the whole account

The user should do two things: hand over what they already have, and approve one build sheet. You do the rest.

## 1. Read the account

Call `get_account`, `get_ai_config`, `list_faqs`, `list_services`, `list_comment_triggers`, `list_flows`, `get_knowledge_usage` and `get_flow_node_catalogue`. The last one gives the plan's flow and node limits. Never overwrite existing work silently: anything already there is kept, improved with approval, or left alone.

If `setup.channels_connected` is false, say so now, give `setup.connect_url`, and explain that the build can be finished first so real customers never meet a half-built setup.

## 2. Get the raw material

Ask for whatever exists: website, price list, booking page, a screenshot of an old menu, saved replies, pasted DMs. Read all of it, including the policy and FAQ pages. Then ask only what is still unknown, in one message, five questions at most. The ones that matter most:

- What does someone usually ask right before they buy?
- What makes a person a bad fit?
- What should happen when someone is ready: book, pay at a link, or talk to you?
- What must the AI never say or promise?

## 3. Make a fact table first

Before writing any copy, list every price, hour, policy, link and claim with where it came from. Anything without a source goes on a "need from you" list, never into the AI. If two sources disagree on a price, show both and ask.

## 4. Write the build sheet

One document, everything in final wording:

1. **AI instructions** (`identity.instructions`): who it is, how it talks, what it asks first, how it moves someone to the next step, when it hands over to a person, and what it does when it does not know. Behavior goes here. Facts go in FAQs and services, so a price is changed in one place.
2. **FAQs**: written the way customers ask, not the way the website says it. Cover price, what is included, how it works, location or delivery, time, refunds, "is it right for me", and the top two hesitations.
3. **Services** with price and duration.
4. **Comment triggers**: one per real offer, with public reply variations and the DM.
5. **One flow** for the main goal. Use the `design-dm-flow` skill.
6. **Need from you**: missing facts and any limit that forced a choice. If the plan holds 15 knowledge items, say which 15 you chose and why.

Take one approval for the sheet. If the user changes part of it, show only what changed.

## 5. Build it

Order: `update_ai_config`, `create_service`, `create_faq`, `create_comment_trigger` with `draft: true`, `validate_flow` until clean, `create_flow`. Keep a running list of ids. If a call fails, continue with what does not depend on it and report it.

## 6. Prove it works

Write ten realistic customer messages: four easy, three vague or misspelled, two outside the business, one trying to get a discount or a promise. Answer each using only the saved instructions, FAQs and services, and mark it covered, thin or missing. Fix the thin and missing ones with the user. Say that this is a coverage check done by you, and that the Test Bot in the portal's AI Configuration shows the AI's real replies.

## 7. Hand over

Give a short list: live, saved but off, and waiting on the user. Channels are connected at `setup.connect_url`, and only the owner can turn the AI on, at the second link `get_account` returns under `setup`. After the user says it is done, call `get_account` to confirm, run the `stress-test` skill, then offer to switch on each trigger and flow.
