# TrueHue

**On-device exposure and color correction for Android portraits.**

TrueHue is a University of San Carlos thesis research prototype. It analyzes a photo after capture, estimates skin tone from visible facial skin, and predicts localized brightness and color adjustments. The Android app processes photos locally and prepares a before-and-after comparison at the original image dimensions.

[Research overview](https://github.com/SONDERXO/TrueHue/blob/ffhq-correction-development-20261105/THESIS_START_HERE.md) · [Android source](https://github.com/SONDERXO/TrueHue/tree/ffhq-correction-development-20261105/android-app) · [Setup guide](docs/collaborator-setup.md)

## How it works

```mermaid
flowchart LR
    A[Select a portrait] --> B[Detect the face and build masks]
    B --> C[Measure skin tone and extract image features]
    C --> D[Predict five correction controls]
    D --> E[Apply adjustments inside the correction mask]
    E --> F[Compare and export at original size]
```

The WB314 model is a depth-four regression tree that uses a 314-feature input to predict gamma, exposure gain, red balance, blue balance, and chroma scale. TrueHue computes Individual Typology Angle (ITA) and estimates Monk Skin Tone (MST). The fitted tree's splits use other image features. The app can return an unchanged result when its correction checks determine that an edit should be skipped. [Method and evaluation design](https://github.com/SONDERXO/TrueHue/blob/ffhq-correction-development-20261105/docs/wb314-completion-blockers-and-two-round-plan-2026-11-19.md#cross-check-against-the-proposal)

## Selected results

| Evaluation | Observed result |
| --- | --- |
| Controlled restoration · Android Soft Edge Test .5 | All eight underexposed cases moved closer to their original reference images. Mean CIEDE2000 error fell from **7.41 to 2.43** for underexposure and from **10.11 to 2.92** for underexposure with a color cast. Each condition used four portraits. |
| Decision-tree timing · Android Highlight Test .27 | **51.34 µs per prediction** on an OPPO A94 running Android 13, averaged over 100,000 predictions. |
| Full photo processing · Android Highlight Test .27 | **25.03 s** on average to prepare the result files, with a range of **20.25–29.70 s** across 12 measured runs on three 3072 × 4080 portraits. |

The controlled evaluation used 24 cases from four studio portraits. All four color-only cases and all eight overexposed cases stayed unchanged. A host timeout ended the timing test during the fifth planned photo round, leaving four complete measured rounds. Skin-tone estimation accuracy and correction consistency across independently labeled skin-tone groups remain unverified. [Controlled evaluation](https://github.com/SONDERXO/TrueHue/blob/ffhq-correction-development-20261105/docs/wb314-final-evaluation-preflight-2026-11-22.md#completed-correction-only-test) · [Physical-phone benchmark](https://github.com/SONDERXO/TrueHue/blob/ffhq-correction-development-20261105/docs/thesis/android-inference-timing-2026-11-30.md)

## Explore the repository

| Path | What you’ll find |
| --- | --- |
| [`android-app/`](android-app/) | Kotlin and Jetpack Compose prototype, on-device processing, and Android tests. |
| [`src/`](src/) | Python research implementation for masking, skin measurement, training, and correction. |
| [`tests/`](tests/) | Software checks for the Python pipeline and correction math. |
| [`docs/`](docs/) | Repository guides, experiment protocols, and development records. |

The default branch contains the shared source baseline. The research branch contains newer Android experiments and thesis results. A clone provides source and documentation. Android correction runs require separately provisioned research assets, and the repository excludes private research photos and packaged APKs. Use the setup guide for a source-only smoke test and see the third-party notices for dataset and dependency attribution. [Research branch](https://github.com/SONDERXO/TrueHue/tree/ffhq-correction-development-20261105) · [Third-party notices](docs/third-party/)

## Authors

Nythan John Rivera and Oceane Rim Dardare, University of San Carlos.
