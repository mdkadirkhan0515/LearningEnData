# LearningEn GitHub Data — v1.0.0

First immutable sequential release.

- `manifest.json` is the permanent manifest.
- `releases/v1.0.0/` contains all 10 category JSON files.
- `deliveryMode` is `sequential`; `updateIntervalHours` is 24.
- A fresh install starts from the first entry in `releases` (v1.0.0).
- Keep previous release folders unchanged; append future releases to the end of the manifest `releases` array.

Each category JSON contains `schemaVersion`, `dataVersion`, `date`, `topic`, `ttsPolicy`, and a category-named array with exactly 50 rows.
