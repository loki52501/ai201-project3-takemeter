# TakeMeter: Movie Recommendation Discourse Classifier

This repository is a GitHub-ready starter for CodePath AI201 Unit 3, TakeMeter. The project adapts the "movie recommendation assistant" idea into a text classification task: given a post or comment from a movie recommendation community, classify what kind of recommendation discourse it represents.

Important: `movie_recommendation_assistant.csv` is a synthetic seed dataset for testing the Colab notebook format and training pipeline. Before final submission, replace these rows with at least 200 real public posts or comments collected from your chosen community, then update the source, difficult examples, metrics, and reflections below.

## Community

The target community is public movie recommendation discussion, especially spaces like r/MovieSuggestions, r/ifyoulikeblank movie threads, and movie forum recommendation posts. This is a good fit for TakeMeter because the discourse is varied: some replies closely match a request, some are generic title drops, some ignore constraints, and some are pure side chatter.

## Label Taxonomy

Each example receives exactly one label.

| Label | Definition | Clear examples |
| --- | --- | --- |
| `specific_fit` | A recommendation that explicitly connects the movie to the requester's stated taste, mood, constraint, or comparison point. | "Try Arrival because it has adult sci-fi, grief, and mystery without turning into action." / "The Farewell fits if you want family drama with dry humor and a gentle pace." |
| `surface_pick` | A recommendation that names a movie or gives generic praise without explaining why it fits the request. | "Watch The Prestige. It is amazing." / "Parasite for sure." |
| `constraint_mismatch` | A recommendation that violates or ignores a clear constraint in the request. | Recommending a horror film to someone who asked for no horror. / Recommending a three-hour film to someone who asked for something under 100 minutes. |
| `discussion_noise` | A reply that does not provide a usable recommendation, such as jokes, meta-commentary, arguments, or vague reactions. | "This thread again?" / "I cannot believe nobody mentioned my favorite director." |

Decision rule: if a reply violates a hard constraint, label it `constraint_mismatch` even if it includes some reasoning. If it recommends a title without explaining the fit, label it `surface_pick`. If it does not recommend a movie at all, label it `discussion_noise`.

## Dataset

Current file: `movie_recommendation_assistant.csv`

Current seed distribution:

| Label | Count |
| --- | ---: |
| `specific_fit` | 50 |
| `surface_pick` | 50 |
| `constraint_mismatch` | 50 |
| `discussion_noise` | 50 |

For the final project, replace the synthetic seed rows with public community examples. Keep the required columns:

- `text`: the post or comment text
- `label`: one of the four labels above
- `notes`: annotation notes, especially for difficult cases

## Data Collection Plan

Collect at least 200 public examples from movie recommendation communities. Aim for about 50 examples per label so no class dominates the dataset. If one label is underrepresented after an initial pass, search specifically for threads that surface that behavior, such as strict-request threads for `constraint_mismatch` or broad request threads for `surface_pick`.

Do not include private messages, deleted content, usernames, or personally identifying information. Keep only the text needed for classification.

## Fine-Tuning Approach

The planned base model is `distilbert-base-uncased`, trained in the CodePath starter Colab notebook. The notebook should split the single CSV into train, validation, and test sets using a 70 / 15 / 15 split.

Initial hyperparameters:

- Epochs: 3
- Learning rate: 2e-5
- Batch size: 16

Rationale: the dataset is small, so a conservative learning rate and short training run reduce overfitting while still giving DistilBERT enough signal to learn the label boundaries.

## Zero-Shot Baseline

The baseline will use Groq `llama-3.3-70b-versatile` on the same held-out test set. The prompt should include the four label definitions and require the model to output only one label name.

Prompt draft:

```text
You are classifying movie recommendation community posts.

Labels:
- specific_fit: A recommendation that explicitly connects the movie to the requester's taste, mood, constraint, or comparison point.
- surface_pick: A recommendation that names a movie or gives generic praise without explaining why it fits.
- constraint_mismatch: A recommendation that violates or ignores a clear constraint in the request.
- discussion_noise: A reply that does not provide a usable recommendation.

Return only one label: specific_fit, surface_pick, constraint_mismatch, or discussion_noise.

Text: {text}
Label:
```

## Evaluation Report

Fill this section after running the Colab notebook on a real collected dataset.

| Model | Overall accuracy |
| --- | ---: |
| Groq zero-shot baseline | To be filled after baseline run |
| Fine-tuned DistilBERT | To be filled after training |

### Per-Class Metrics

Replace this table with the notebook results.

| Model | Label | Precision | Recall | F1 |
| --- | --- | ---: | ---: | ---: |
| Baseline | `specific_fit` | TBD | TBD | TBD |
| Baseline | `surface_pick` | TBD | TBD | TBD |
| Baseline | `constraint_mismatch` | TBD | TBD | TBD |
| Baseline | `discussion_noise` | TBD | TBD | TBD |
| Fine-tuned | `specific_fit` | TBD | TBD | TBD |
| Fine-tuned | `surface_pick` | TBD | TBD | TBD |
| Fine-tuned | `constraint_mismatch` | TBD | TBD | TBD |
| Fine-tuned | `discussion_noise` | TBD | TBD | TBD |

### Fine-Tuned Confusion Matrix

Replace this table after evaluation.

| True label \ Predicted label | `specific_fit` | `surface_pick` | `constraint_mismatch` | `discussion_noise` |
| --- | ---: | ---: | ---: | ---: |
| `specific_fit` | TBD | TBD | TBD | TBD |
| `surface_pick` | TBD | TBD | TBD | TBD |
| `constraint_mismatch` | TBD | TBD | TBD | TBD |
| `discussion_noise` | TBD | TBD | TBD | TBD |

### Wrong Predictions to Analyze

After evaluation, include at least three misclassified examples. For each one, record the true label, predicted label, and why the boundary was hard.

### Sample Classifications

After running inference, include 3-5 sample posts with predicted labels and confidence scores.

## Reflection

The intended classifier should learn discourse function rather than movie taste. The main risk is that the model may overfit to surface phrases, such as "because" for `specific_fit` or title-only shortness for `surface_pick`, instead of learning whether a recommendation actually responds to the request. The final reflection should compare this intent to the actual error patterns.

## Spec Reflection

The planning document helps by defining decision rules before annotation starts, especially for title-only replies and constraint violations. The implementation may diverge if real data shows that one label is too rare or too overlapping; if that happens, update `planning.md` and document the change here.

## AI Usage

Planned AI usage:

1. Label stress-testing: ask an AI tool to generate borderline examples between `specific_fit` and `surface_pick`, then tighten decision rules based on any confusing cases.
2. Failure analysis: after evaluation, ask an AI tool to look for patterns in wrong predictions, then manually verify whether those patterns are real.

If an AI tool is used to pre-label any real examples, disclose the tool, the prompt, how many examples were pre-labeled, and how every label was manually reviewed.

## Repository Files

- `planning.md`: project design, label rules, data collection plan, evaluation plan, and AI tool plan.
- `movie_recommendation_assistant.csv`: synthetic starter CSV in the format expected by the notebook.
- `requirements.txt`: optional local Python dependencies.
- `.env.example`: example environment variable name for Groq.

## How to Run

1. Open the CodePath TakeMeter starter Colab notebook.
2. Set runtime to T4 GPU.
3. Upload `movie_recommendation_assistant.csv` for a smoke test, or upload your final collected CSV for submission.
4. Set `GROQ_API_KEY` in Colab Secrets.
5. Run the baseline, fine-tuning, evaluation, and export sections.
6. Download `evaluation_results.json` and `confusion_matrix.png`, commit them, and replace the TBD sections in this README.
