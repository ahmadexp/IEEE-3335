# P3335 TDEV decision proposal

Prepared 1 December 2026 and updated 10 December 2026 for WG discussion. The candidate clause text below has not been adopted, balloted, or inserted into the unofficial draft. Annex B includes an informative procedure example, not measurement results. Decision references: R5 (ADEV), AI-035 (output stability), and R2 and WG-K08 (public claims and evidence).

## Next step: evaluate one 10 MHz record

Comparable measurements help buyers evaluate results. Agreeing on how to measure does not determine whether a supplier must publish its results, how much additional testing a supplier would need, or what performance a buyer or profile requires.

Ask participants for an existing phase or time-error record from a general-purpose 10 MHz TimeCard output, with permission to use it for WG evaluation. Use controlled access if needed. Record the actual measurement point, reference and instrument floor, operating state, termination, sampling and filtering, and the acquisition duration and processing settings. Agree on useful averaging intervals before analyzing the record.

Compute TDEV and ADEV separately where the same record supports them. Report which intervals each result supports, the applicable uncertainty or confidence basis, and why any intervals are unsupported. If the existing record is insufficient, identify what a new capture would need to change. An example evaluated on one record can demonstrate reuse; it does not establish cross-vendor reproducibility or impose a conformance requirement. No hardware measurement is included in this revision.

## Decisions after reviewing the example

1. **Measurement and reporting:** Decide whether base conformance requires any common metric for a frequency-only output, including when no stochastic time-stability claim is made. Compare a common metric with the narrower claim- or profile-triggered candidate below, and consider a choice of applicable metrics where one acquisition cannot support both adequately. Decide how ADEV fits. A measurement or reporting decision does not create a universal pass/fail limit.
2. **Publication and evidence access:** Decide what, if any, stability result or summary belongs in the public conformance statement or performance declarations, and what supporting reports or records can be supplied on request. The current draft requires public performance declarations under 6.1 and already permits controlled access to detailed supporting records under 4.7. Changing that split is a separate WG decision.

## Original claim-triggered candidate

Require TDEV as evidence **when a supplier declares stochastic time stability** at a TimeCard measurement point, including at a frequency-only output. Do not require every implementation to make such a declaration or set a universal TDEV limit. Keep the existing MTIE requirement for claims of bounded time-error variation and keep ADEV available as a complementary fractional-frequency stability metric.

Greg Armstrong's three-slide contribution *P3335_TDEV_Mandatory_System_Metric_Standards* makes the case for measuring stability at the system boundary. Its opening position calls TDEV mandatory even for a frequency-only source; the proposed normative wording on slide 3 ties reporting to a stochastic-stability declaration. This proposal adopts that narrower trigger. It does not adopt the slide's new recommendation to report ADEV or modified Allan deviation for oscillator or rate characterization. Magnus Danielson's telecom point supports the use of TDEV and MTIE, without making telecom masks apply to all TimeCards.

## Candidate clause text

### 6.5 Time Stability

Keep the existing first two paragraphs, including the MTIE reporting rule. Replace the final paragraph with:

> Suppliers should report TDEV for time outputs or timestamp streams where stochastic time variation is operationally relevant. When a supplier declares stochastic time stability of the unified timescale or of an output used to transfer time, phase, or frequency, or when a claimed profile requires TDEV, the supplier shall report TDEV at the applicable measurement point. The declaration shall identify the reference, measurement point, operating mode, sampling interval, averaging intervals, estimator, filtering, and treatment of gaps and outliers. The limits and measurement evidence are reported under 6.1 and 6.3.

### 6.6 Frequency Stability

Retain the existing ADEV paragraph and the output jitter, wander, and spectral-limit provisions. Add after the ADEV paragraph:

> When stochastic time stability is declared for a frequency output, the TDEV measurement in 6.5 applies at the declared output measurement point. A phase-difference record relative to the measurement reference can be expressed in time units using the nominal output frequency. A separate time-of-day output or absolute epoch is not required for this measurement. An ADEV result shall not be used to satisfy a required TDEV or MTIE measurement.

Frequency offset, jitter, holdover, and absolute time error remain separate claims with their existing evidence rules. TDEV alone does not establish any of those limits. A suitably sampled phase record can support more than one statistic; each result still needs its own method and intervals.

## Applicability check for the WG

| Example | Result under the candidate |
|---------|----------------------------|
| 10 MHz output with a stochastic time-stability declaration | Report TDEV at the specified connector or other declared output measurement point. ADEV can supplement it. |
| 10 MHz output with only mean frequency offset and temperature stability declared | No new TDEV obligation solely because the output exists. A claimed profile can require more. |
| 1PPS output with both bounded time-error variation and stochastic time stability declared | Report both MTIE and TDEV. Retain the separate evidence for any absolute time-error claim. |
| PTP output under a profile with a TDEV limit | Use the profile's measurement point, states, method, intervals, and limit. Do not treat uncontrolled network variation or an internal oscillator measurement as output performance. |

## Review questions for the claim-triggered candidate

1. If the WG chooses this candidate, confirm that the trigger is a stochastic time-stability declaration at an identified point or a claimed profile requirement, not the mere presence of an output. Confirm that a frequency-only output is in scope under the same trigger.
2. Check whether a specific use case needs TDEV even without an explicit stochastic time-stability claim. If so, identify the output, reference, operating state, sampling and filtering, and averaging intervals. Consider a limit and acceptance rule separately if they are also proposed. Preserve the distinction between ADEV, MTIE, and jitter regardless of the trigger selected.
3. After a WG decision, align 6.5, 6.6, 6.11, and Annexes B and D in the same revision. If the WG changes the public reporting policy, review 4.7, 6.1, and Annex D together. Review the resulting text under R5, AI-035, R2, and WG-K08 before circulating it.

## Technical references

[ITU-T G.811, Amendment 1 (04/2016)](https://www.itu.int/rec/dologin_pub.asp?id=T-REC-G.811-201604-I%21Amd1%21PDF-E&lang=e&type=items#page=7) and [ITU-T G.811.1 (08/2017)](https://www.itu.int/rec/dologin_pub.asp?id=T-REC-G.811.1-201708-I%21%21PDF-E&lang=e&type=items#page=10) support the use of time-domain wander metrics for frequency-synchronization clocks. Their interfaces, test conditions, and limits are precedents, not proposed P3335 limits. [NIST SP 1065](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication1065.pdf) distinguishes the frequency- and time-stability measures and provides analysis guidance.
