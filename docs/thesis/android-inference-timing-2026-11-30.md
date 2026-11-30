# Android inference and photo-processing time

## Chapter 3 · Inference Speed · printed p. 41

Replace the final sentence beginning “The system is therefore designed” with the following.

> The application uses a lightweight decision tree and a 256 × 256 image for facial analysis. It processes and prepares the result at the original image dimensions. Model prediction time and the time required to prepare the complete result were measured separately on an Android smartphone.

## Chapter 4 · §4.10 Verification, Validation, and Testing · printed pp. 78–79

Replace the **Inference Speed Measurement** paragraph with the following. Remove the preceding sentence that says timing measurements remained pending.

> **Inference Speed Measurement.** Model prediction and full photo processing were timed separately on an OPPO A94 running Android 13 with TrueHue Android build 1.0-wb314-highlight-test.27. The decision-tree benchmark used 314-element feature vectors that exercised all ten leaves. Following five warm-up batches, 20 batches of 5,000 predictions were timed. Each batch time was divided by the number of predictions. Full photo-processing time was measured from the start of the app's correction operation to the return of the files needed to display the result. This interval included image decoding, facial analysis, feature extraction, prediction, correction where applicable, and writing the result files. The glasses option was specified before each run. Three 3,072 × 4,080 JPEG portraits were processed once for warm-up and four times each in the recorded measurement rounds. Photo selection, interaction with the glasses prompt, drawing the comparison screen, and saving to the gallery were outside the timed interval.

## Chapter 5 · §5.6 Android Application Integration and Testing · printed p. 108

Insert before the paragraph beginning “Overall, the results demonstrate that the researchers successfully integrated.”

> On the OPPO A94, the WB314 decision tree averaged 51.34 μs per prediction across 100,000 measured predictions. The full photo-processing operation averaged 25.03 s across 12 recorded runs on three original-resolution portraits. Measured processing times ranged from 20.25 to 29.70 s. The first photo run of the session took 38.41 s and was part of the warm-up. The results show that the decision-tree prediction itself was brief, while preparing a full-resolution result took tens of seconds on the tested device.

**Table 15**  
*Model Prediction and Full Photo-Processing Time on the OPPO A94*

| Measurement | Recorded trials | Mean | Minimum | Maximum |
| --- | ---: | ---: | ---: | ---: |
| WB314 decision-tree prediction | 20 batches × 5,000 predictions | 51.34 μs | 49.61 μs | 72.65 μs |
| Full photo processing to result files ready for display | 12 runs across three portraits | 25.03 s | 20.25 s | 29.70 s |

*Note.* The tree's minimum and maximum are based on average time per prediction in each batch. The photo totals describe repeated processing on one device. The host command timed out during the planned fifth measured photo round. The table uses four complete measured rounds, with four observations per portrait. All 15 saved photo trials, including the three warm-ups, reported successful processing.

## Verification record

- The phone ran the exact archived .27 APK and the pinned WB314 assets. The foreground instrumentation exercised the application repository used by the picker. Each portrait kept the same source, mask and output hashes across repeats.
- The initial setup stopped at input-transfer integrity checking. Two subsequent attempts stopped at the glasses prompt and at a timeout in the UI-driven harness. The successful records above come from the foreground test with the glasses option set in advance. The desktop's instrumentation wait ended at 420 seconds and build .23 was restored and verified by APK hash.
- [Aggregate timing data](evidence-snapshot.json). The per-trial receipt and test assets are retained locally.
