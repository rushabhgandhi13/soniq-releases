# Soniq AI model releases

`models.json` is the live model manifest for the Soniq AI Android app.
The app fetches it from the stable raw URL of this file; publishing a new
assistant build means uploading the model file to its host and editing this
manifest (version, exact sizeBytes, sha256, url). No app release is needed.

Rules:
- `url` must be `https://...` or `kaggle://owner/dataset/file`
  (Kaggle datasets referenced here MUST be public).
- `sizeBytes` and `sha256` must match the artifact exactly — the app refuses
  any download that does not verify.
- Keep versions and filenames model-agnostic (no base-model names).
