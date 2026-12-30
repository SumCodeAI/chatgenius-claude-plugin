---
name: plan-content
description: Plan Instagram, Facebook, TikTok and Threads content from what customers ask in DMs, which posts performed, and where competitors are ahead, with a DM automation behind each post that should bring leads. Use when the user asks what to post, wants a content calendar, or gets views but no leads.
argument-hint: "[period, default 2 weeks, and any launch dates]"
---

# Plan content from demand

Most content plans start from ideas. This one starts from what people already ask for.

## 1. Gather the evidence

- **Demand:** recent `list_conversations` and `list_messages`, `list_knowledge_gaps`, `list_handled_comments`. Count distinct people per question, not messages.
- **Performance:** `list_post_performance` with `limit: 50`. It can return far fewer posts than the account has, with captions cut short, so say how many posts and which dates the numbers cover. Use `list_recent_posts` for full captions and older posts. Ask before `refresh_market_intel` if the numbers look old.
- **Conversion:** `get_comment_trigger_stats` and `get_flow_analytics`, to see which posts brought DMs and not just views.
- **Competitors:** `get_competitor_leaderboard` and `get_wins_and_opportunities`. If none are tracked, offer to add one. Learn formats and topics from accounts of a similar size. Engagement rate against a much bigger account means little.
- **Audience:** `get_audience_demographics`, when available.

If a source is empty or not on the plan, say so and carry on with the rest.

## 2. Read it properly

Compare posts with the account's own median for that format, never with the average, which one viral post distorts. Reels against Reels, carousels against carousels. Separate three things people mix up: posts that reach new people (reach, watch time), posts that build trust (saves, shares), and posts that start conversations (comments, DMs).

Look for the gaps that matter:

- Asked about often in DMs, never posted about
- Strong reach and no way to respond, or a caption that asks for a keyword no trigger answers (check with `simulate_comment`)
- Good DM results from a post most followers never saw: remake it with a new opening line
- A format competitors use more and do better with

With fewer than about 10 posts in a format, call the pattern a guess.

## 3. Build the plan

Default to a pace the user has actually kept, from their own posting history. For each post give: date, format, **the evidence that earned it a place**, the opening line word for word, a beat by beat outline, the caption, the job it does (reach, trust or conversation), and the call to action.

Only conversation posts get a keyword. For those, define the trigger and DM, and check the word with `simulate_comment`. Reuse an existing trigger where the offer is the same, and watch the plan's live trigger limit.

Include one deliberate experiment: the thing being tested, and what result would change the plan.

## 4. Put it in place

After approval, create drafts with `create_post`, with the auto-reply in `comment_auto_reply` where there is one. Check `get_posting_capabilities` first for connected accounts and monthly limits. Instagram and TikTok need media before they can publish, so list exactly what the user has to film or design, grouped so it can be shot in one session. Schedule only the posts the user names, with the time zone stated.

If Content Studio is not on the plan, deliver the calendar as a table with captions ready to paste.

## 5. Close the loop

When asked how it went, compare against the evidence and the experiment from step 3. Say what to repeat, what to stop, and what is still unknown. Do not credit one post for sales that cannot be traced to it.
