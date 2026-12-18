# AI ordering conversations — built from Google Taskmaster

Analysis-ready CSVs of **5,630 coffee, pizza and take-out food ordering conversations** taken from Google's Taskmaster corpus. The conversation text and slot labels are the original Taskmaster data. They are not synthetic and not edited.

## Source and license 

> Taskmaster-1 (2019) and Taskmaster-2 (2020), by Bill Byrne, Karthik Krishnamoorthi, Chinnadhurai Sankar,
> Arvind Neelakantan, Saravanan Ganesh, Amit Dubey, Kyu-Young Kim and Andy Cedilnik, Google LLC.
> https://github.com/google-research-datasets/Taskmaster —
> licensed under **CC BY 4.0** (https://creativecommons.org/licenses/by/4.0/).
>
> Changes: filtered to ordering domains, flattened from JSON to CSV, derived columns added.

If you publish or share anything built on this data, keep that attribution.

| Source file (in `raw/`) | Kept | Dialogs | How it was made |
|---|---|---:|---|
| `tm1_woz-dialogs.json` | coffee, pizza | 766 + 970 | **Spoken.** A crowd worker talked to what they believed was an automated assistant. A trained human operator played the assistant ("Wizard of Oz"). User turns are transcribed speech. |
| `tm1_self-dialogs.json` | coffee, pizza | 1,376 + 1,468 | **Written.** One crowd worker wrote both sides from a scenario. |
| `tm2_food-ordering.json` | food ordering | 1,050 | **Spoken** Wizard of Oz, take-out ordering for a randomly assigned cuisine. |

## Files in `data/`

| File | Grain (one row per…) | Rows |
|---|---|---:|
| `conversations.csv` | conversation | 5,630 |
| `utterances.csv` | utterance (a line of speech or text) | 111,771 |
| `slot_annotations.csv` | annotated text span × label | 114,567 |
| `slot_dictionary.csv` | domain × label, with counts | 100 |

Join everything on `conversation_id`. `utterances` and `slot_annotations` also share `utterance_index`.

### `conversations.csv`
- **Identity:** `conversation_id`, `corpus` (TM-1 / TM-2), `collection_method` (spoken / written), `domain`
  (coffee / pizza / food), `instruction_id` (the scenario variant the worker was given).
- **Size:** `n_utterances`, `n_turns` (consecutive lines by the same speaker are one turn),
  `user_/assistant_utterances`, `_words`, `_questions`.
- **Task:** `n_slot_labels`, `n_distinct_slots`, `accepted_labels`, `rejected_labels`, `required_slots_total`,
  `required_slots_filled`, `order_complete_flag` (all required slots captured and not rejected),
  `first_item_utterance_index` (how early the first item was named), `unannotated_flag`.
- **`outcome`:**
  - `accepted`: has accept labels and no reject labels.
  - `has_rejection`: at least one slot was rejected, usually because the item was out of stock or unavailable.
  - `no_status_label`.
  - `not_labelled_in_tm2`: TM-2 has no accept/reject labels.
- **Cue counts** `n_<speaker>_<cue>`: keyword heuristics for repair_request, correction, confirmation,
  unavailable, upsell_or_suggestion, filler, thanks.

### `utterances.csv`
`conversation_id, utterance_index, turn_number, speaker, text, n_words, is_question, n_slot_labels, slot_labels`
(labels joined with `|`) and one 0/1 `cue_*` column per heuristic.

### `slot_annotations.csv`
`label` is the original label, e.g. `pizza_ordering.type.topping.accept`. It is split into `vertical`, `slot`
(`type.topping`) and `status` (accept / reject / blank). `canonical_slot` maps every domain onto one shared
vocabulary for cross-domain comparison: store, item, size, quantity, modifier, preference, pickup_time, cuisine,
party_size, meal_type, fulfilment, order_transaction. Also included: `value_text`, `start_index` and `end_index`
(character offsets into the utterance text).

**Required slots** come from TM-1's `ontology.json`:
- coffee: store location, drink, size
- pizza: store name, pizza, size
- TM-2 food: no published list, so this uses item, pickup time and cuisine

## Snapshot (from this build)

| Domain · method | Dialogs | Avg utterances | Order complete | Has rejection |
|---|---:|---:|---:|---:|
| coffee · spoken | 766 | 20.9 | 90.2% | 89 |
| coffee · written | 1,376 | 21.8 | 81.9% | 726 |
| pizza · spoken | 970 | 19.7 | 67.8% | 84 |
| pizza · written | 1,468 | 22.3 | 59.7% | 907 |
| food · spoken | 1,050 | 13.3 | 66.6% | n/a |

## Caveats for analysis

- **The "assistant" is a human in every dialog.** In spoken dialogs the user *believed* it was an AI. In written
  dialogs one person wrote both sides. Treat this as realistic customer language toward an ordering assistant,
  not as logs of a deployed AI.
- **Spoken and written dialogs behave differently.** Written dialogs contain far more scripted rejections, for
  example "we're out of that". Compare within `collection_method`, or control for it.
- **Incomplete orders are often a data artefact.** Taskmaster notes that workers sometimes skipped fields, such
  as not naming the store because they assumed they were already talking to it. So `order_complete_flag = 0` is
  not always a failed order.
- **Cue columns are regex heuristics.** Check a sample by hand before treating them as ground truth.
- Some dialogs carry stray labels from another domain, for example a few `movie_ticket.*` labels in coffee and
  pizza dialogs. Those labels are kept, with `canonical_slot = other`. Their `domain` column is the dialog's
  domain, not the label's.
- About 17 dialogs are unannotated (`unannotated_flag = 1`).

## Rebuild

```powershell
py -I build_taskmaster_ordering.py --download
```

`--download` fetches the three source files (about 108 MB) into `raw/` only if they are missing. Without it the
script uses what is already in `raw/`.

## Tagging a sample (intent, friction, outcome)

```powershell
py -I tag_conversations.py --n 150
```

This takes a stratified sample of 100–200 annotated conversations (an equal share from each domain × collection
method; change it with `--seed`) and tags each one using the rule-based rubric in [RUBRIC.md](RUBRIC.md).
Outputs in `data/`:

| File | Contents |
|---|---|
| `tagged_sample.csv` | One row per conversation: intent, friction level and counts, outcome with reason and confidence, plus blank `human_*` columns for manual checking |
| `friction_events.csv` | One row per friction event, with the triggering utterance |
| `tagged_sample_transcripts.md` | Full transcripts with tags. Lines that triggered friction rules are marked ⚑ |

## Manual tagging (human review)

[`manual_tagging/`](manual_tagging/README.md) has a workbook for tagging the same 150 conversations by hand,
blind to the rule tags, plus `compare_tags.py`, which computes friction and success rates from your tags and
measures agreement with the rules (percent agreement and Cohen's kappa).

