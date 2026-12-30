---
name: learn-my-voice
description: Study how the owner personally replies in DMs and make the ChatGenius AI sound like them, then check it against real replies it has not seen. Use when the user says the AI sounds robotic, generic or off-brand, or wants replies in their own voice.
argument-hint: "[optional: replies you are proud of]"
---

# Make the AI sound like the owner

## 1. Collect only human replies

Page `list_conversations`, then `list_messages`. Keep messages where `sender_type` is `owner_app` (typed in the Instagram or WhatsApp app) or `agent` (typed in the ChatGenius inbox). Exclude `bot`, `followup` and `broadcast`, or the AI will be learning from itself. `owner_app` also covers automatic messages sent by Instagram or another tool: skip any with `sender_name` "Sent by automation", anything sent within a few seconds of the customer's message, and any text that appears word for word in more than one thread. Drop shared posts, attachments without text, pasted templates and one-word replies.

Aim for 40 or more across different situations. With under 15, say the sample is too small and ask the user to paste replies they like, or ten captions. If several people answer, ask whose voice to use.

Set aside a fifth of the exchanges, spread across topics. Do not use them until step 4.

## 2. Find the patterns

Measure, then describe:

- Typical length, sentences per message, one long message or several short ones
- Greetings and sign-offs, and how often there is none
- Punctuation, capitals, emoji: which ones, how often, and where never
- Words they reuse, and words they never use
- How they give a price: straight away, with context, or after a question
- How they say no, handle a complaint, and ask for the sale
- What changes between a new person and a regular

Separate **voice** from **facts**. Old prices, promises and one-off discounts in past replies are not voice. List useful facts apart and offer them as FAQs after the user confirms they are still true.

## 3. Write the voice section

Turn it into instructions an AI can follow. "Friendly and casual" is useless. "Answers in one or two short sentences. Starts with the answer. Uses the first name once. One emoji at most, never in a complaint" works. Add four to six short example exchanges, reworded so no customer can be recognized and with no names or personal details.

## 4. Test it blind

For each exchange you set aside, write a reply using only the new voice section and the knowledge base, before looking at the real one. Then compare them on length, tone, directness and next step. Show the user five pairs without labels and ask which one they wrote. If they can tell every time, ask what gave it away, fix that and run it again. Two rounds at most.

You are writing these test replies, so this checks the instructions. The Test Bot in the portal's AI Configuration shows the AI's own replies.

## 5. Save

Read `get_ai_config` and merge the voice section into `identity.instructions`. Keep every existing rule and limit. The field holds 20,000 characters. Show the old and new text side by side, keep a copy of the old text in the chat so it can be restored, and call `update_ai_config` only after a yes. Set `identity.tone` and `behavior.reply_pacing` if the evidence supports it.

The voice must never have the AI claim to be a human when someone asks.
