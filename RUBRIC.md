# Tagging rubric: intent, friction, outcome

`tag_conversations.py` applies this rubric with rules (regular expressions plus Taskmaster's own slot labels).
Every friction tag is written to `data/friction_events.csv` along with the line that triggered it. Every
outcome has a reason and a confidence. The `human_*` columns in `data/tagged_sample.csv` are left blank for
you to fill in when you check the tags by hand.

## 1. Intent: how the customer approached the order

| Tag | Rule |
|---|---|
| `direct_order` | The customer states order content (item, size, modifier or quantity) without asking about the menu first. |
| `browse_then_order` | The customer asks a menu or recommendation question ("what kinds of…", "do you have…", "what do you recommend") **before** stating order content. |
| `modify_existing_order` | The customer refers to changing or adding to an existing order. |
| `inquiry_only` | The customer never states order content (chit-chat or questions only). |

`intent_secondary` lists any of `menu`, `recommend`, `price` or `time` that the customer asked about at any point.

## 2. Friction: repeats, corrections, misunderstandings

Each event is one utterance that matches a rule.

| Type | Rule (`rule` column) | Example |
|---|---|---|
| **Repeat** | `assistant_asks_to_repeat`: the assistant asks the customer to say it again | "Can you please repeat the location?" |
| | `user_asks_to_repeat`: the customer asks the assistant to say it again | "Sorry?" / "Could you repeat that?" |
| | `user_repeats_self`: the customer says nearly the same thing again (≥60% word overlap, ≥4 content words) right after an assistant turn | |
| | `assistant_reasks_same_question`: the assistant asks the same question again (≥70% overlap). Generic "anything else?" and out-of-stock questions are excluded | "What kind of milk did you want?" |
| **Correction** | `user_changes_request`: after first stating the order, the customer changes it ("actually, make it…", "on second thought", "change the milk to…", "instead of a small…") | "Okay. Change the milk to soy milk." |
| **Misunderstanding** | `user_says_assistant_wrong`: "I said…", "that's not what I ordered", "no, I wanted…" | "No, I wanted them both to be pepperoni…" |
| | `user_rejects_readback`: a plain "no" plus a fix, right after the assistant reads the order back. "No, that's all" does not count | |
| | `assistant_did_not_understand`: "I don't understand", "not sure what you mean" | |

**`friction_level`:** `none` (0 events), `low` (1), `medium` (2–3), `high` (4+).

An item being out of stock is **not** counted as friction. It is tracked separately in `had_unavailable_item`
and affects the outcome instead.

## 3. Outcome: how the conversation ended

The checks run in this order, and the first match wins.

| Tag | Rule | Confidence |
|---|---|---|
| `cancelled` | The customer cancels in the last third of the call ("cancel", "never mind", "forget it") and nothing is placed afterwards | high |
| `completed` / `completed_after_substitution` | The assistant says the order is placed or ready ("will be ready for pickup", "I'll place it with…", "receipt will be sent"), or there is an order-level accept label. The `_after_substitution` version means something was unavailable along the way | high |
| `failed_unavailable` | The last labelled slot was rejected (unavailable) and no order was placed | medium |
| `completed` / `completed_after_substitution` | No placement phrase, but all required order details were captured | medium |
| `incomplete` | Something was ordered, but details are missing and nothing was placed | low |
| `no_order` | Nothing was ever ordered | low |

## Known limits

- **High precision, unmeasured recall.** The rules were tuned by reading the flagged lines and removing false
  positives. Friction phrased in ways the rules don't cover will be missed. To measure recall, fill in the
  `human_*` columns.
- **Intent is mostly `direct_order`.** That reflects the data: Taskmaster workers were given an order scenario
  to carry out.
- In written self-dialogs the "friction" was scripted by the writer. Report spoken and written dialogs
  separately.
