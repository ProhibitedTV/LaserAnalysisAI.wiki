# Understanding Results

LaserLab uses image processing to detect and quantify structure. A detection is **not** by itself proof of a message, a language, or an unusual origin.

**Version boundary:** development source using `paired-capture-v2` separates generated probes from empirical controls and tests independent capture pairs. Existing native v0.8.2 downloads retain the older frame-level method. Do not interpret their frame counts, candidate q-values, or within-video persistence as independent evidence. See the [method and saved-run migration notes](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/statistical_inference.md).

## Why review is blinded

During **Review**, source labels are concealed so the reviewer can inspect candidate patterns without knowing whether an image came from the laser or control footage. Notes are associated with blind IDs. After review is marked complete, the explicit **Unblind and compare** step reveals attribution and computes matched-control comparisons.

This sequence helps reduce confirmation bias. It does not remove all experimental confounds.

## Reading the evidence ladder

| Level | Practical meaning |
| --- | --- |
| **Not tested** | A suitable comparison, independent design or completed primary measurement was not established. Exploratory, not a negative finding. |
| **Insufficient independent samples** | Fewer than five declared independent matched capture pairs; extra frames do not increase independent replication. |
| **No signal** | A supported capture-pair comparison did not clear the selected threshold. |
| **Artifact** | Control behavior or processing better explains the apparent detection. |
| **Anomaly** | Something scored unusually, but the controlled evidence is insufficient. |
| **Above-control candidate** | Whole-pair permutation and normalized score thresholds were exceeded under the declared exchangeability assumptions. |

Frame persistence is descriptive. It never produces **repeatable candidate** in the current source method or establishes replication across independent sessions. Even an above-control candidate is only a bounded measurement result, not proof of language, communication, consciousness, or origin.

Generated rotations, shuffles, blanks and noise are synthetic null probes. Synthetic positives test calibration. Public demo clips, unrelated controls and sensor-noise recordings are separate diagnostics; none substitutes for empirical matched recordings. Candidate-level FDR and confidence intervals are not estimated for related frames and preprocessing variants, so candidate q-values remain unset.

The current paired method requires exactly one laser capture and one declared matched control per independent pair, a justified exchangeable design, distinct source/frame hashes and at least five pairs. Five is a minimum p-value-resolution rule, not a power guarantee. Pair IDs and assumptions are researcher declarations; different hashes cannot prove independent acquisition. Unknown or unsupported designs remain descriptive.

New development runs also record **Pair Quality** (`pair-quality-v1`). Missing or mismatched comparison details withhold otherwise eligible inference; consistent checks do not establish optical validity, independence or statistical power. The check uses limited imported previews and researcher declarations, so it can miss problems. Older saved runs show **Not assessed in this saved run**, with original artifacts preserved and no retrospective pass invented. The check is unavailable during sealed review; details appear after unblinding in reports and exports. Existing native v0.8.2 downloads do not include it. See the [method and migration notes](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/pair_quality.md).

## Why OCR sometimes prints text

The development **optical-probes-v1** benchmark records responses on known-text and no-text synthetic cases, including sensor noise, speckle-like intensity, block artifacts and static patterns. Its finite reference observations include false OCR responses; text output by itself is not validated language. The fixtures and preprocessing derivatives are correlated software probes, not independent experiments or estimates of real-world accuracy. See the [benchmark method and observations](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/optical_benchmark.md). Existing native v0.8.2 downloads do not include the benchmark command.

Optical character recognition can generate plausible letters from noise, fringes, and textures. Examine the crop and preprocessing method, compare with null controls, and repeat with newly recorded data. A readable string is not automatically meaningful.

The candidate in [PR #64](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/64), pending merge, records **primary-metric-v1** for measurement completion. When OCR is the selected primary metric, unavailable engines, failed attempts, null output and missing audit states are **Unscored OCR**, not zero detections. Successful recognition returning empty text is a measured zero. If any empirical laser/matched observation has incomplete OCR, the paired test remains **not tested**, with no p-value; a successful subset of ROIs or processing variants is not selected afterward. This checks completion, not accuracy. Optional OCR does not block a different predeclared primary metric.

In that candidate, older OCR reports are reassessed from saved attempt states in a separate versioned view. Original files stay intact, and missing states are not invented. Review current exports before sharing; already shared artifacts, current main before this merge, and existing native v0.8.2 downloads keep their original behavior. See the [candidate measurement eligibility and migration notes](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/1f5091253d1b30a3573f99c5445c66c37a4ee958/docs/statistical_inference.md#ocr-measurement-eligibility).

## What a null result means

The current recordings, detector settings, and control baseline did not establish a difference. Null findings are useful; they do not disprove every possible explanation of a subjective observation.

**Not tested** and **insufficient independent samples** are not null findings. The needed measurements, empirical comparison or independent replication were not established. Old reports remain preserved; regenerate a current-method view/export before sharing legacy results.

## Sharing results for review

Development source now has **Compare → Compare unblinded sessions** (`session-comparison-v1`). Choose two to eight explicitly unblinded local experiments to view separate outcomes, source/control counts and compatibility warnings. Copied sources, frames or shared original acquisition lineage cannot establish independent replication. Missing lineage, different settings or absent pre-run commitments remain exploratory; there is no pooled p-value or combined score. Frame persistence, repeats within one capture and independent-session replication are distinct concepts.

An optional plan can be recorded before an experiment's first analysis, fixing a non-identifying hypothesis token and primary-metric criterion. Original acquisition hashes and independence remain declarations, not proof or external preregistration. A privacy-reviewed summary export uses session/capture aliases and omits paths, raw hashes, private notes and OCR text; nothing uploads automatically. See the [session comparison method and saved-run notes](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/session_comparison.md). Existing native v0.8.2 downloads do not include this feature.

Include protocol, version, capture geometry, control design, exclusions, and privacy-reviewed output. Avoid selective screenshots of only the most striking crops. Keep individual observations separate from image-detector scores. See [Community and Privacy](/ProhibitedTV/LaserAnalysisAI/wiki/Community-and-Privacy).
