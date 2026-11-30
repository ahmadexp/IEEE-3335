# P3335 output stability proposal

30 November 2026. Proposed for working group discussion. The associated PDF is an unofficial discussion draft; the proposed text does not record a working group decision.

**Recommendation:** Use time-domain metrics to characterize the timing delivered at the applicable TimeCard output. Remove the general recommendation to report carrier phase-noise spectra. Keep phase noise as informative background and preserve evaluation of spectral limits when a claimed external specification actually requires them. Do not create a universal jitter or wander mask or require both metrics on every output.

## Review of the contributions

Kevin Godfrey's *P3335 v12 Phase Noise* (25 November) supplies section-by-section edits against the 12 November draft and explicitly excludes ADEV changes. Stefano Ruffini's *Discussion on Phase Noise in P3335* (30 November), especially slides 2 through 5, makes the measurement and adoption case for time-domain characterization. Both focus on output behavior rather than the spectrum of an internal oscillator.

The starting draft did not impose a universal spectral mask. But 5.7 listed phase noise under a mandatory applicability lead-in, 6.6 recommended reporting it for periodic outputs, and both reporting checklists listed it. Taken together, these provisions did not clearly tell suppliers when a spectral measurement was expected.

| Draft location | Treatment in the discussion draft |
|----------------|-----------------------------------|
| 4.6, 5.7 | Preserve the reporting model and applicable profile limits. Replace the architecture's phase-noise entry with conditional time-domain characterization at frequency outputs. |
| 6.3, 6.6 | Remove the general carrier-spectrum recommendation. Define what to record for a reported jitter or wander result. Apply test conditions and limits to the identified output. Retain separate frequency-offset and temperature-stability reporting and the existing ADEV treatment. |
| 6.11, D.7 | Replace the spectral entry with conditional jitter or wander fields. Do not alter the other reporting categories. |
| 10.2.5, A.1, A.5 | Keep scientific and metrology guidance and a brief explanation of phase noise. Explain the limits of relating a time-domain result to a spectrum. |
| B.4.4 | Replace the generic spectrum-analyzer procedure with a time-domain output test. Distinguish jitter, wander and fractional frequency offset; record the settings, uncertainty and decision rule needed to reproduce the result. |

Two points should be clarified before accepting Kevin's wording as written:

1. A requirement that a claimed application profile specify jitter or wander could apply even to profiles with no relevant frequency output. P3335 can specify what the supplier measures for an applicable claim; it cannot make every external profile author provide a mask. The candidate therefore makes the obligation conditional on the output and claim.
2. Jitter and wander are not interchangeable with a spectrum. An integrated RMS jitter estimate depends on the carrier, band and weighting. TDEV supplies information about the spectrum through its averaging-time-dependent weighting but does not determine a unique spectrum. MTIE describes observed time excursion, not absolute time error. Keep these distinctions informative and test a spectral limit separately when claiming one.

## Decision requested

Agree on the metric and applicability rule first. If the working group wants a mandatory time-domain requirement for a particular output, identify the output and measurement point, operating state and reference, metric and mask, bandwidth and filtering or observation intervals, and acceptance rule. For example, a continuous 10 MHz output and a 1PPS edge record do not necessarily support the same measurement bandwidth. Review the test and declaration together before adopting a requirement. Keep the ADEV decision under R5 in the Rodney dispositions.

Suggested meeting question: **Can P3335 drop general carrier-spectrum testing and require jitter or wander evidence only for a stated output claim or applicable specification? If no, which output needs a different rule, and why?**

## Technical references for the discussion

- [ITU-T G.8262 (10/2024)](https://www.itu.int/rec/T-REC-G.8262-202410-I/en) and [ITU-T G.8273.2 (06/2023), 7.1.2](https://www.itu.int/epublications/publication/itu-t-g-8273-2-y-1368-2-2023-06-timing-characteristics-of-telecom-boundary-clocks-and-telecom-time-synchronous-clocks-for-use-with-full-timing-support-from-the-network) illustrate application-specific jitter and wander measurements. These examples do not establish requirements for all TimeCards. The recommendation called out as G.8266 in the Word contribution is an [ITU-T recommendation](https://www.itu.int/rec/T-REC-G.8266/en), not ITU-R.
- [ITU-T G.812 (06/2004), Appendix I](https://www.itu.int/dms_pubrec/itu-t/rec/g/T-REC-G.812-200406-I%21%21TOC-HTM-E.htm) is the dated source for the relationship cited on slide 4, not a proposed reference edition for P3335. [NIST SP 1065](https://www.nist.gov/publications/handbook-frequency-stability-analysis), already cited as [B16], explains the relation between time-domain and frequency-domain stability measures and the limits of converting between them.
