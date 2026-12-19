# Re-scoring clinical predictions without leaking the future

Our [prediction pipeline](https://github.com/subhashnerella/i2cu-prediction-pipeline) turns daily EHR extracts into acuity and delirium predictions for each recruited ICU patient. The first version processed each day's extract once and never looked at it again. Running it against real extracts broke all four assumptions that design relied on:

| Assumption | Reality |
| --- | --- |
| An extract is complete when its `_success` marker appears | A new export format writes no marker, and days differ in which files they carry |
| One day's extract holds everything the model needs | Some tables repeat earlier days' rows, others may not, and that can change |
| Table names are fixed | `vitals_0.csv` became `vitals_new_0.csv`; `labs_0.csv` became `labs_clean_0.csv` |
| The whole extract must be cleaned | Each extract holds every patient ever recruited (1.4M vitals rows) |

## The redesign

1. **Find tables by keyword, not exact name.** A file belongs to the longest keyword its name starts with. Files that match nothing are logged and left out, never guessed at. This also caught a silent collision: the cleaning code names its own output `labs_clean`, the same as the new raw file.
2. **Keep only current recruits.** The study's enrollment log decides the cohort. Cleaning now sees tens of patients instead of every patient since 2020. A withdrawn patient's rows are never processed, and they are removed on the next run.
3. **Add rows, never replace them.** A row counts as already held when it is equal after normalisation: `6` equals `6.0`, and columns known to be unstable between extracts are ignored. One known limit is deliberately accepted. A corrected lab value is held twice, because extracts have no stable row ID that would identify the old one.
4. **Re-score the last 7 days on every run.** EHR data arrives late, so a prediction made on day D can be improved on day D+3.

## Point-in-time correctness

Re-scoring a past day from newer data risks leaking the future into it, and that caused two concrete bugs:

- **Unbounded time filters.** The acuity code selected observations with `time >= yesterday` and no upper bound. On a live run that was harmless. On a re-run of day 2, it would have pulled in days 3 to 5.
- **The cohort rule.** A patient counted as "in hospital" only if they had no discharge time. A re-run would have dropped everyone discharged since.

Both models now take an explicit cutoff, and both rules apply it. The cutoff is inclusive of midnight. A day's extract ends its charted data at exactly 00:00:00, and the first version stopped one tick earlier. A trial comparison against production caught it: a patient whose only Glasgow Coma Scale reading fell on midnight was scored very differently.

## Revisions are data, not overwrites

Each result is written to a staging folder first:

- If it's identical to the current one, it's dropped.
- Otherwise the current files move into `revisions/{timestamp}/`, and the new ones move in, with the completion marker written last.
- If a model fails, the previous predictions stay in place, and the other model is unaffected.

The [data service](https://github.com/subhashnerella/i2cu-data-service) reloads a date whenever its files change. When a reload changes what a clinician reads, such as a score or a state, the old values are appended to the record's revision history. The dashboard then marks the prediction **Revised**. Reordered explanation factors alone don't count as a revision: integrated gradients can reorder them between identical runs.

## A bug worth mentioning

While bringing the acuity model into this pipeline, I found that inference ran with **dropout still active**: the model was never put in `eval()` mode. So the same input could produce different predictions on different runs. It's a one-line fix, and it's a good argument for running the same input twice and checking that the outputs match.
