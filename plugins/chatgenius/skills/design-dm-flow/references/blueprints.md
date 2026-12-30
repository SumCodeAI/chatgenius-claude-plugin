# Flow blueprints

Starting points that pass `validate_flow` once the marked values are replaced. Rewrite every message for the business. Replace all `example.com` links, keywords in capitals, and `YOUR SERVICE NAME`. Each uses 10 nodes or fewer.

For `dm` keywords, `exact` means the whole message is the keyword, and `contains` means the keyword appears as a word in the message.

## 1. Qualify, then book

For high-price or custom work. Ready buyers get questions and a time. Everyone else gets something useful and stays with the AI. `book_appointment` needs a real service from `live.services`. If there are none, create one or replace node 5 with the handoff.

```json
{
  "trigger": {"source": "dm", "keywords": ["QUOTE"], "match_type": "exact"},
  "nodes": [
    {"id": "1", "type": "trigger", "config": {"source": "dm", "keywords": ["QUOTE"], "match_type": "exact"}},
    {"id": "2", "type": "message", "config": {"text": "Hey {name}! Happy to help. Where are you at right now?", "buttons": [{"title": "Ready to start", "type": "postback"}, {"title": "Just looking", "type": "postback"}], "timeout_minutes": 240}},
    {"id": "3", "type": "ai_step", "config": {"ai_instructions": "Find out what they need, when they want it and their budget range. One question per message. Never quote a price that is not in the knowledge base.", "max_turns": 5, "extract_variables": ["need", "timeline", "budget"]}},
    {"id": "4", "type": "action", "config": {"action_type": "mark_as_lead"}},
    {"id": "5", "type": "book_appointment", "config": {"service_type": "YOUR SERVICE NAME", "intro_message": "Thanks, that helps. Pick a time that works:", "success_message": "Booked for {appointment_date} at {appointment_time}.", "no_slots_message": "Nothing open right now. I will have someone message you."}},
    {"id": "6", "type": "action", "config": {"action_type": "hand_off_to_human"}},
    {"id": "7", "type": "message", "config": {"text": "No rush. Here is how it works and what it costs:", "buttons": [{"title": "See pricing", "type": "url", "url": "https://example.com/pricing"}]}},
    {"id": "8", "type": "action", "config": {"action_type": "tag_conversation", "tag_value": "nurture"}},
    {"id": "9", "type": "ai_handoff", "config": {}}
  ],
  "edges": [
    {"from": "1", "from_port": "output_1", "to": "2"},
    {"from": "2", "from_port": "output_1", "to": "3"},
    {"from": "2", "from_port": "output_2", "to": "7"},
    {"from": "2", "from_port": "output_timeout", "to": "7"},
    {"from": "3", "from_port": "output_1", "to": "4"},
    {"from": "3", "from_port": "output_2", "to": "4"},
    {"from": "4", "from_port": "output_1", "to": "5"},
    {"from": "5", "from_port": "output_1", "to": "9"},
    {"from": "5", "from_port": "output_2", "to": "6"},
    {"from": "7", "from_port": "output_1", "to": "8"},
    {"from": "8", "from_port": "output_1", "to": "9"}
  ]
}
```

## 2. Resource with a follow gate and a check-in

For a guide, template or list. Instagram only, because it checks `is_follower`. The gate loops back, so someone who follows gets through on the next tap. To drop the gate, connect node 2 straight to node 5 and remove nodes 3 and 4. The check-in is 20 hours after the last answer, inside the 24-hour window.

```json
{
  "trigger": {"source": "comment", "comment_keywords": ["GUIDE"], "comment_match_type": "contains"},
  "nodes": [
    {"id": "1", "type": "trigger", "config": {"source": "comment", "comment_keywords": ["GUIDE"], "comment_match_type": "contains"}},
    {"id": "2", "type": "message", "config": {"text": "Hey {name}! Your guide is ready. Want it here?", "buttons": [{"title": "Send it", "type": "postback"}]}},
    {"id": "3", "type": "condition", "config": {"rules": [{"type": "is_follower"}]}},
    {"id": "4", "type": "message", "config": {"text": "This one is for followers. Follow the page, then tap below.", "buttons": [{"title": "I followed", "type": "postback"}]}},
    {"id": "5", "type": "message", "config": {"text": "Here you go:", "buttons": [{"title": "Open the guide", "type": "url", "url": "https://example.com/guide"}]}},
    {"id": "6", "type": "collect_input", "config": {"question": "Want the bonus checklist by email too? Send me your best email.", "input_type": "email", "variable_name": "email", "retry_message": "That does not look like an email. Try again?", "max_retries": 1}},
    {"id": "7", "type": "action", "config": {"action_type": "mark_as_lead"}},
    {"id": "8", "type": "delay", "config": {"delay_value": 20, "delay_unit": "hours"}},
    {"id": "9", "type": "message", "config": {"text": "Did you get a chance to look at it? What are you trying to fix first?"}},
    {"id": "10", "type": "ai_handoff", "config": {}}
  ],
  "edges": [
    {"from": "1", "from_port": "output_1", "to": "2"},
    {"from": "2", "from_port": "output_1", "to": "3"},
    {"from": "3", "from_port": "output_1", "to": "5"},
    {"from": "3", "from_port": "output_2", "to": "4"},
    {"from": "4", "from_port": "output_1", "to": "3"},
    {"from": "5", "from_port": "output_1", "to": "6"},
    {"from": "6", "from_port": "output_1", "to": "7"},
    {"from": "6", "from_port": "output_2", "to": "8"},
    {"from": "7", "from_port": "output_1", "to": "8"},
    {"from": "8", "from_port": "output_1", "to": "9"},
    {"from": "9", "from_port": "output_1", "to": "10"}
  ]
}
```

## 3. Hesitation router

Starts when the AI notices someone is interested but holding back. It finds the reason and gives the matching answer once, then offers a person. Write the three answers from facts the owner confirmed. Include proof only if it is real.

```json
{
  "trigger": {"source": "ai_intent", "intent_description": "The person is interested but hesitating: price, timing, or whether it will work for them."},
  "nodes": [
    {"id": "1", "type": "trigger", "config": {"source": "ai_intent", "intent_description": "The person is interested but hesitating: price, timing, or whether it will work for them."}},
    {"id": "2", "type": "ai_step", "config": {"ai_instructions": "Ask one short question to find what is holding them back. Set concern to exactly one of: price, timing, fit.", "max_turns": 3, "extract_variables": ["concern"]}},
    {"id": "3", "type": "condition", "config": {"rules": [{"type": "variable_equals", "variable": "concern", "value": "price"}, {"type": "variable_equals", "variable": "concern", "value": "timing"}, {"type": "variable_equals", "variable": "concern", "value": "fit"}]}},
    {"id": "4", "type": "message", "config": {"text": "YOUR PRICE ANSWER", "buttons": [{"title": "Talk it through", "type": "postback"}], "timeout_minutes": 720}},
    {"id": "5", "type": "message", "config": {"text": "YOUR TIMING ANSWER", "buttons": [{"title": "Talk it through", "type": "postback"}], "timeout_minutes": 720}},
    {"id": "6", "type": "message", "config": {"text": "YOUR FIT ANSWER", "buttons": [{"title": "Talk it through", "type": "postback"}], "timeout_minutes": 720}},
    {"id": "7", "type": "action", "config": {"action_type": "hand_off_to_human"}},
    {"id": "8", "type": "ai_handoff", "config": {}}
  ],
  "edges": [
    {"from": "1", "from_port": "output_1", "to": "2"},
    {"from": "2", "from_port": "output_1", "to": "3"},
    {"from": "2", "from_port": "output_2", "to": "8"},
    {"from": "3", "from_port": "output_1", "to": "4"},
    {"from": "3", "from_port": "output_2", "to": "5"},
    {"from": "3", "from_port": "output_3", "to": "6"},
    {"from": "3", "from_port": "output_4", "to": "8"},
    {"from": "4", "from_port": "output_1", "to": "7"},
    {"from": "5", "from_port": "output_1", "to": "7"},
    {"from": "6", "from_port": "output_1", "to": "7"},
    {"from": "4", "from_port": "output_timeout", "to": "8"},
    {"from": "5", "from_port": "output_timeout", "to": "8"},
    {"from": "6", "from_port": "output_timeout", "to": "8"}
  ]
}
```

## Variations

- **A/B test the opener:** put a `randomizer` after the trigger with two paths whose weights total 100, each to its own message, both joining the same next node. Change one thing only.
- **Returning people:** a first `condition` on `has_email` or `has_tag` skips questions they already answered.
- **Score a quiz:** use `ai_step` with `extract_variables` for one result name from a fixed list, then a `condition` with `variable_equals` for each result.
- **Send leads to another system:** `http_request` after `mark_as_lead`. Connect `output_2` to the same next node, so a failed request never strands the customer. Never put a secret key in the flow without telling the owner it is stored there.
