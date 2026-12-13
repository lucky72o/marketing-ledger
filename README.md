# Marketing Ledger

The Marketing Ledger is a set of rules about marketing. It starts with search engine optimisation and visibility in AI answers, and other areas are added as topics. Each rule carries a grade, and each grade is computed from the evidence items listed under the rule. Every evidence item links its source, quotes it, and says how the source measured what it claims. The ledger is kept current by a nightly process. A model check decides every move into or out of Confirmed.

Grades are computed from the listed evidence, not asserted.

For the current rule counts per topic, see [rules/index.md](rules/index.md). They change nightly and are not repeated here.

## The five grades

| Grade | Criteria | Reads as |
|---|---|---|
| Confirmed | The platform's own documentation says it, or two independent data studies agree, or it was reproduced on the maintainer's sites | Do this |
| Likely | One solid data study, or several practitioners with data, and nothing strong against it | Do this unless it costs a lot |
| Contested | Credible evidence on both sides | Both sides shown, no instruction |
| Unproven | Opinion, a single anecdote, or a claim from someone selling the fix | A claim to watch |
| Retired | Was true and no longer is | Kept, with the date it stopped |

The criteria column is the short form. The counting rules below are the exact form, and they are narrower in places.

## How grades are set

Every evidence item has a strength:

- **A**: platform documentation, or a controlled experiment with its method stated.
- **B**: a data study with a stated sample and method, or a first-hand public statement by a platform's own official account or named representative (a press report of such a statement counts as D).
- **C**: a practitioner case with numbers or screenshots.
- **D**: opinion or assertion.

Evidence counts only after its source was opened and the quote was found there. An item that was imported but not yet opened counts for nothing.

The grade follows from counts:

- **Confirmed**: one A from the platform concerned, or two independent B items that agree, with no unresolved A or B against.
- **Likely**: one B, or three independent C items, with no A or B against.
- **Contested**: A or B items on both sides, or three C items on each side.
- **Unproven**: everything else.
- **Retired**: only for a rule that was Confirmed or Likely. It is retired when the platform concerned documents or announces the change, or when two independent B items contradict it and both are newer than all of its support. Contrary evidence short of that follows the ordinary counts: the rule becomes Contested when they are met, and otherwise keeps its grade with the item listed against it.

Some details that change the counts:

- **Independent** means different organisations and different data. A vendor quoting another vendor's study is one source. The owner of the data is what counts, not whoever published or repeated it. When the owner of the data is not established, the item keeps its own strength but is never counted as an extra independent source.
- **Self-interest** lowers an item by one strength level unless someone independent replicated it. The author selling the fix or the tool the claim favours is self-interest.
- **Results from the maintainer's own sites** count as B when they have a control, or a before and after with the sample stated. Otherwise they count as C. They confirm a rule only together with one independent outside item at B or better. Alone they give at most Likely.
- **Age.** Platform documentation is dated from the last time the page was opened and found unchanged. Studies and cases are dated from publication. Evidence older than 24 months cannot bring a rule into Confirmed by itself. It can make it Likely, marked "dated evidence". A rule that is already Confirmed keeps its grade when its support passes 24 months. In a conflict, when one side's newest item is more than 12 months older than the other side's newest item, an item on the older side counts one strength level lower only if the newer side has an item at least as strong dated more than 12 months later, so a weak new item never lowers strong older evidence. Age alone never downgrades a rule. A rule whose support has all passed 24 months is flagged for recheck, and newer evidence is looked for.
- **Review dates.** Every Confirmed and Likely rule has a review-by date: 90 days for AI search topics, 180 days for the rest. At that date the sources are opened again.
- **A popular claim that the evidence shows to be false** is not Retired. It is written as a rule in the negative ("X is not a ranking factor") and graded like any other.

Who changes what:

- Appending evidence, and any rule entering or moving among Unproven, Contested and Likely, happens automatically. Retiring a Likely rule is automatic too.
- A model check decides every move into Confirmed and out of it (downgrade or retirement). It reads the rule and its counted evidence and answers yes or no with a reason, and it can only accept or refuse a change the counts already allow. The pull request that publishes a change lists the model check's decisions with their reasons.
- Any change to these criteria needs the maintainer's yes.

## Reading a topic file

Each topic is one file in `rules/`. It starts with the topic's scope, and a line on the maintainer's own results for the topic. Then come the rules, each under its own id. A rule has these fields:

- **Id and heading**: a stable id such as `structured-data-002`, and the rule as one sentence.
- **Grade**: one of the five above.
- **Reads as**: the plain meaning of the grade.
- **Platforms**: which search or AI engines the rule is about.
- **Applies when** and **Does not apply when**: the conditions.
- **Evidence for** and **Evidence against**: ids of evidence items, or `none`.
- **Would change it**: what new evidence would move the grade.
- **Reviewed** and **Review by**: when the rule was last reviewed and when it must be reviewed again.
- **Flags**: marks such as "dated evidence" or a recheck, or `none`.
- **Was**: the earlier grade, for a rule that has moved.

Some rules have a short note under the fields.

## Reading an evidence item

Each item is one file under `evidence/YYYY/MM/`. It records one observation from one source at one date. The frontmatter fields:

- `id`: the item's id, such as `e-202612-0810`.
- `captured`: the date the item was written.
- `published`: the date the source was published.
- `last_verified`: the last date the source was opened and the quote found.
- `source`: the source's id in the loop's registry.
- `url`: the page the claim comes from.
- `via`: how the item entered the ledger.
- `kind`: platform documentation, controlled experiment, data study, first-party measurement, practitioner case or opinion.
- `platform`: the engine the claim is about, if any.
- `data_org`: who owns the data behind the claim.
- `strength`: A to D, as above.
- `self_interest`: whether the author sells the fix or the tool the claim favours.
- `replicated`: whether someone independent replicated it.
- `first_party`: whether it is a result from the maintainer's own sites.
- `announces_change`: whether the source announces that something changed.
- `access`: whether the source is readable without signing in.
- `verification`: whether the source was opened and the quote found, or the item is imported and not yet opened.
- `hold_until`, `parent`: bookkeeping fields, often empty.
- `supports` and `contradicts`: the rule ids the item counts for and against.

The body has four sections:

- **Claim**: what the source says, in one sentence.
- **Quote**: a short verbatim quote from the source, only when the source is readable without signing in.
- **Method**: how the claim was measured, with sample size and whether the data is public.
- **Reaction**: how others replied, for items from social platforms. Often empty.
