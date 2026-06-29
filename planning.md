# Planning: TakeMeter for Movie Recommendation Discourse

## Project Summary

This project classifies the quality and function of comments in public movie recommendation communities. The goal is not to decide whether a movie is objectively good. The goal is to identify whether a reply is a useful fit for the request, a generic title drop, a recommendation that ignores constraints, or noise that does not help the requester.

## Community

I chose movie recommendation communities such as r/MovieSuggestions and public movie recommendation threads because the discourse is active, text-heavy, and varied. A regular participant can tell the difference between a reply that thoughtfully fits the request and one that simply names a popular movie. These distinctions matter because recommendation threads are useful only when replies respect the requester's taste, constraints, and context.

## Labels

### `specific_fit`

A recommendation that explicitly connects the movie to the requester's stated taste, mood, constraint, or comparison point.

Examples:

- "Try Arrival because it has thoughtful sci-fi, emotional stakes, and very little action."
- "If you liked Knives Out for the ensemble banter, Game Night has a similar playful mystery rhythm."

### `surface_pick`

A recommendation that names a movie or gives generic praise without explaining why it fits the request.

Examples:

- "Watch The Prestige. Great movie."
- "Parasite for sure."

### `constraint_mismatch`

A recommendation that violates or ignores a clear constraint in the request.

Examples:

- The requester asks for no horror, and the reply recommends The Descent.
- The requester asks for movies under 100 minutes, and the reply recommends The Irishman.

### `discussion_noise`

A reply that does not provide a usable recommendation, such as jokes, meta-commentary, arguments, or vague reactions.

Examples:

- "This exact question gets asked every week."
- "I cannot believe people still recommend that movie."

## Hard Edge Cases

The hardest boundary is between `specific_fit` and `surface_pick`. A title-only reply may be a good recommendation, but the classifier cannot infer that the commenter intentionally matched the request unless the text explains the match. Decision rule: label title-only or generic praise as `surface_pick`, even if the movie probably fits.

Another hard boundary is between `specific_fit` and `constraint_mismatch`. A reply can contain detailed reasoning but still violate a hard constraint. Decision rule: if the requester clearly said "no horror," "under 100 minutes," "family friendly," or another hard requirement, and the recommendation violates it, label it `constraint_mismatch`.

For comments that discuss the thread without recommending anything, use `discussion_noise` even if the comment is thoughtful.

## Data Collection Plan

For the final dataset, collect at least 200 public posts or comments from movie recommendation communities. The target distribution is roughly:

| Label | Target count |
| --- | ---: |
| `specific_fit` | 50 |
| `surface_pick` | 50 |
| `constraint_mismatch` | 50 |
| `discussion_noise` | 50 |

Potential sources:

- Public r/MovieSuggestions threads
- Public r/ifyoulikeblank threads where the requested medium is movies
- Public movie forum recommendation threads

The current CSV is synthetic seed data for pipeline testing. It should be replaced before final submission. When collecting real examples, remove usernames and links unless they are necessary to understand the text.

If a label is underrepresented after 200 examples, collect targeted examples:

- For `constraint_mismatch`, use threads with explicit constraints such as "no horror," "no subtitles," "under 90 minutes," or "family friendly."
- For `discussion_noise`, use high-comment threads where meta replies and side arguments are common.
- For `specific_fit`, look for longer replies that explain why a movie matches the request.

## Evaluation Metrics

Accuracy is useful because the labels are mutually exclusive and the dataset should be balanced. Accuracy alone is not enough because a model could perform well overall while failing on the most useful label boundary.

I will report:

- Overall accuracy for the Groq zero-shot baseline and fine-tuned DistilBERT.
- Per-class F1 for every label, because false positives and false negatives both matter.
- A confusion matrix, because the most important result is which label pairs the model confuses.

The most important classes are `specific_fit` and `constraint_mismatch`. In a real community tool, falsely marking a constraint-violating reply as useful would be especially bad.

## Definition of Success

For a first useful model, fine-tuned DistilBERT should beat the Groq zero-shot baseline on the same test set and reach at least 0.70 macro F1. I would consider it deployment-ready only if every class has at least 0.65 F1 and the model does not frequently confuse `constraint_mismatch` with `specific_fit`.

If the model performs below those thresholds, the next step is not more hyperparameter tuning first. The next step is to inspect labels, add more hard boundary examples, and check whether the taxonomy is too ambiguous.

## Baseline Plan

The zero-shot baseline will use Groq `llama-3.3-70b-versatile`. The prompt will include the four label definitions and instruct the model to output only one label name. The baseline will run on the same locked test split as the fine-tuned model.

## Fine-Tuning Plan

The starting model is `distilbert-base-uncased`. The initial run will use:

- 3 epochs
- Learning rate 2e-5
- Batch size 16
- Automatic 70 / 15 / 15 split from the starter notebook

I will keep these defaults for the first run so the baseline comparison is easy to interpret. If results show underfitting or instability, I will document any change before rerunning.

## AI Tool Plan

### Label stress-testing

I will give the label definitions and decision rules to an AI tool and ask for 5-10 borderline examples. I will not add those examples directly to the final collected dataset unless they are clearly marked as synthetic. The goal is to find weaknesses in the taxonomy before labeling real examples.

### Annotation assistance

For the final dataset, I may use an LLM to pre-label a small batch, but every label must be manually reviewed. If I use this, I will track it in the `notes` column and disclose it in the README.

### Failure analysis

After evaluation, I will paste the wrong predictions into an AI tool and ask it to identify patterns, such as short comments, sarcasm, or a specific label pair. I will verify each pattern myself before writing the final analysis.

## Difficult Examples to Track

The seed CSV includes synthetic difficult-case notes. For final submission, replace these with real examples from annotation.

1. A title-only recommendation that probably fits the request should still be `surface_pick` because the text gives no reasoning.
2. A detailed recommendation that violates "no horror" should be `constraint_mismatch` because hard constraints override explanation quality.
3. A thoughtful reply about why a genre is overrated should be `discussion_noise` if it does not recommend a movie.

## Stretch Feature Options

Potential stretch features:

- Inter-annotator reliability: ask one other person to label 30 examples and compare agreement.
- Error pattern analysis: group wrong predictions by boundary type after evaluation.
- Deployed interface: build a small classifier form only after the model and evaluation report are complete.
