# Data and AI checklist

Defaults in brackets.

## Analysis and reporting

- **The question,** in one sentence. The whole analysis follows from it, so pin it down before touching the data.
- **The data.** Source, format, size, where it lives; the columns that matter; known quirks (duplicates, missing values, time zones, currencies).
- **The output.** A number, table, chart, dashboard, notebook or slide. [A short written answer plus one chart.]
- **The audience.** Technical or executive; it sets the depth and the vocabulary.
- Done when: the question is answered with numbers, the method is stated, and the caveats are listed.

## Spreadsheets (Excel, Google Sheets)

- The tool and version, the sheet layout (column names, where the data starts), what to calculate or show, who will maintain it. [Formulas over hard-coded values, inputs in one place, a clean summary tab.]
- Done when: the formulas give the right result on a row checked by hand, and the sheet still works when rows are added.

## Machine learning models

- What to predict, how much labelled data exists, the metric that defines "good" (accuracy, F1, RMSE...), the baseline to beat, and where the model will run.
- [A simple baseline first, such as a linear or tree model, before anything deep.]
- Done when: the metric is reported on held-out data against the baseline.

## LLM and AI features (chatbots, RAG, agents, generation)

- What goes in and what should come out, with one example of each.
- Provider and model. [The latest Claude model, unless they already use another provider.]
- What data it may see (privacy), and its cost and latency budget.
- How to tell a good output from a bad one. [A small eval set of 10-20 real examples.]
- Done when: it handles the eval set and the known failure cases are listed.

## Pipelines and automation

- Trigger and schedule, inputs and outputs, what happens on failure (retries, alerts), and whether a rerun is safe (idempotency).
- Done when: one full run succeeds and a deliberately failed run is reported.
