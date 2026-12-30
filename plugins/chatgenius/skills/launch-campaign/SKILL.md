---
name: launch-campaign
description: Turn one offer, product, event or lead magnet into a complete Instagram and Facebook DM campaign, with post copy, keyword, public replies, DM flow, objection answers, follow-up, tracking and a go-live check. Use when the user is launching or promoting something, or wants a Reel or post to bring in leads through DMs.
argument-hint: "[the offer and its link]"
---

# Launch a DM campaign

A campaign fails at its weakest handoff: post to comment, comment to DM, DM to answer, answer to sale. Design all four together.

## 1. Brief

Get the offer, price, link, who it is for, deadline, and what counts as a win (sale, booking, email). Then look up what is already true: `list_faqs`, `list_services`, `list_comment_triggers`, `list_flows`, `get_posting_capabilities`, `list_post_performance`, and recent questions about this offer in `list_conversations`. Use only real scarcity. No invented deadlines, spots left, results or testimonials.

## 2. Choose the path

| The offer | Path |
|---|---|
| Free resource | Comment, DM with a button, the resource, optional email, check-in |
| Low price, easy yes | Comment, DM with the link and one reason, answers to objections |
| High price or custom | Comment, two or three qualifying questions, booking or a person |
| Event or drop | Comment, join, reminder inside the messaging window, link |

Say which one you chose and why, in one sentence.

## 3. Pick the keyword

One word, easy to spell, tied to the offer, and not a word people use in normal comments. Run `simulate_comment` with it on every platform you plan to use. If an existing trigger or flow already catches it, pick another word or fix the overlap.

## 4. Write the assets

- **Three opening lines** for the post that take different angles: the problem, the result, the surprise. Base one on the pattern behind the account's best posts, and say which posts.
- **Caption** with the comment instruction early and again at the end.
- **Public replies**, four or five that read differently, none with the link.
- **Opening DM**: one or two short sentences and one button. The tap is a reply, which opens the 24-hour messaging window.
- **The flow**: use the `design-dm-flow` skill.
- **Objection pack**: the five reasons someone will hesitate, each answered from facts the user confirmed, saved as FAQs so the AI gives the same answer outside the flow.
- **One test**: a `randomizer` on the opening DM or the first question, changing a single thing. Skip it when the user expects under about 200 people, because the result would be noise.

## 5. Build it switched off

Save the flow as a draft and any trigger with `draft: true`. Create the post as a draft too, without `scheduled_at`. Posts need a media link or a file added in Content Studio, and Content Studio is not on every plan, so if it is unavailable hand over the caption ready to paste.

Use one route for the keyword: a comment trigger, a comment flow, or the post's own `comment_auto_reply`. Never two.

## 6. Go-live check

Run the `stress-test` skill on this campaign only. Then show one approval list with the exact text that will go out, what gets switched on, the publish time and time zone, and what happens if someone replies at 2am. Wait for a yes and switch on the automation first. Rerun `simulate_comment` now that it is live, and only then schedule or publish the post.

## 7. Read the results

At 24 hours and 7 days, use `get_flow_analytics` and `get_comment_trigger_stats`. Report commented, opened, answered, reached the goal, as counts. Name the single biggest drop and change that one thing. With fewer than 30 people at a step, call it too early to tell.
