# Frequently Asked Questions

### Do I need Python or an AI account?
Not for the native desktop download. There is no required cloud account, login, or automatic upload.

### Is LaserLab connected to Veilbreak or Discord?
LaserLab optionally browses Veilbreak's published protocols and experiments using its public **read-only MCP catalog**. It links selected optical metadata to your local experiment as context only, not detector evidence. No Discord connection, automatic upload, or login is required.

Live public catalog and exact-ID reads were verified on November 2, 2026. Development source from [PR #60](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/60) adds local title/equipment/tag search, a reported-wavelength filter and paging through all downloaded references. It also fixes nested optical fields and converts Veilbreak's reported projection distance from feet to meters. Choose **Use selected protocol as reference**, then confirm the local link; reported community settings do not measure or replace your own setup.

The opt-in maintainer probe from [PR #66](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/66) checks both catalogs in one run. It observed nine public protocols and 94 experiments, matching exact-ID lookups and missing-ID errors for both. Counts can change; the output contains compatibility facts, not provider record content or local experiment data.

Existing native v0.8.2 downloads do not include these fixes. A live service check does not establish native/volunteer acceptance, a compatibility guarantee from Veilbreak, or permission to contribute results. Those remain open in [#41](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/41). See the [integration and compatibility notes](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/VEILBREAK_INTEGRATION.md) for limits and the opt-in maintainer check.

### How do I get a Veilbreak API key?
**You do not need a key to use LaserLab's public Veilbreak catalog.** If you want one for Veilbreak's separate read-only REST API, choose **Help > Get optional Veilbreak API key** in LaserLab or visit [Veilbreak API Access](https://veilbreak.ai/api-access). Veilbreak asks for an email address; no account is required. Keys expire after 30 days, with one active key per email. LaserLab opens the official page but does not request, receive, or store the key. Never share a key in a bug report or Discord message.

### Can I open public catalog references offline?
Development source from [PR #62](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/62) has an optional cache under **Export > Show community data tools**. Saving defaults off. Enable it, then explicitly choose **Browse / refresh** while online to save limited public metadata. **Open saved** reads only the local copy and refuses expired data; it never fetches a replacement automatically. The picker shows retrieval and expiry times, and linking preserves the original retrieval time.

Copies are usable for 24 hours and remain on disk until **Clear saved catalogs** is selected. Turning saving off stops normal cache use. Public titles and equipment labels can still disclose context; per-record license/attribution remains unverified. See the [snapshot boundaries](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/public_catalog_cache.md). Existing native v0.8.2 downloads do not include this feature, and it does not authorize contributing results to Veilbreak.

### Can I use a phone recording?
Yes, if it decodes successfully and you can record comparable laser and control footage. A stable mount and fixed exposure/focus improve interpretability.

### Can it decode mysterious symbols?
It can suggest regions and optionally run OCR. The output may be ordinary visual structure or recognition error; the software does not validate meaning or origin.

### Why do I need controls?
Without meaningful matched controls, differences may reflect ordinary camera, surface, laser, or processing artifacts. A compelling-looking image alone is not a statistical comparison.

Generated negatives do not supply recorded controls. In the development `paired-capture-v2` method, one laser video versus one control video remains descriptive: hundreds of frames are not hundreds of independent experiments. Missing controls/designs are **not tested**, and too few independently acquired declared pairs are **insufficient independent samples**, rather than a negative finding. Read [Understanding Results](/ProhibitedTV/LaserAnalysisAI/wiki/Understanding-Results) for the current method and the older native v0.8.2 limitation.

### Why isn't Tesseract giving me text?
Tesseract is optional and may not be installed. The non-OCR detectors still work. See [Troubleshooting](/ProhibitedTV/LaserAnalysisAI/wiki/Troubleshooting).

Development source merged in [PR #64](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/64) uses **primary-metric-v1** to distinguish successful empty recognition from unavailable, failed or null OCR. The latter is **Unscored OCR**. If OCR is the primary metric and an empirical observation is incomplete, its comparison is **not tested**, not a null finding. Older saved reports are reassessed without overwriting originals. Existing native v0.8.2 downloads predate this fix; see [Understanding Results](/ProhibitedTV/LaserAnalysisAI/wiki/Understanding-Results).

### What if Review is too tall for my window?
Development source from [PR #63](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/63) scrolls the Review page inside the window. Use its outer vertical scrollbar to reach annotations and the filmstrip, then return to the top for the review-complete/unblind buttons. Existing native v0.8.2 downloads predate this fix; native and beginner acceptance of the next candidate remains open under [#48](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/48).

### Can I check how often ordinary artifacts trigger the software?
Development source includes the offline **optical-probes-v1** benchmark: ten synthetic cases with known task-specific truth, original/blur/JPEG probes, hashes and recorded feature/OCR failures. The public demo clips remain demonstration footage, not matched controls. Missing OCR is untested rather than a clean negative, and software-generated fixtures are never independent experimental evidence. See the [benchmark method and reference observations](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/optical_benchmark.md). Existing native v0.8.2 downloads do not include its command.

### What if I get no signal?
A null result for the tested metrics and footage is a valuable outcome, not a failure to find something.

### Can I compare repeated sessions?
Development source offers **Compare unblinded sessions** (`session-comparison-v1`) for two to eight local experiments. It distinguishes frame persistence from independently acquired repeats, flags reused sources and missing/incompatible designs, and keeps each session's result separate. Local pre-run commitments and acquisition declarations do not prove independence or preregistration, and no significance is pooled. Export is optional and requires privacy review. Read the [method and compatibility notes](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/session_comparison.md); existing native v0.8.2 downloads do not include the feature.

### Can I share results publicly?
Yes, when lawful and consensual, after carefully reviewing the bundle and any unblinded provenance. Do not post private recordings or identifying information as part of troubleshooting.

### Can I save a smaller summary without recordings or private text?
Development source from [PR #61](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/61) offers **Export > Show community data tools > Review local results exchange** after explicit unblinding. It previews a media-free JSON summary with the evidence level, settings, saved quality and limited setup fields. Recorded source hashes and one linked community reference ID default off; changing options requires a fresh review. Consent/privacy acknowledgement is required before saving to a new local file, and a changed experiment requires a new preview.

This is a LaserLab draft format, not a Veilbreak submission or publication permission. No upload occurs. Omitting names does not guarantee anonymity; inspect settings and outcomes too. Existing native v0.8.2 downloads do not include this flow. Read the [mapping and privacy boundaries](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/research_exchange.md) before sharing.

### How can I help?
Try a demo, describe a reproducible problem using an [issue template](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/new/choose), or discuss experiment design in [GitHub Discussions](https://github.com/ProhibitedTV/LaserAnalysisAI/discussions).
