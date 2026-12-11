# Annex B: Test Procedures (Informative)

This annex provides example procedures for evaluating TimeCard functions and declared performance. It does not define additional conformance requirements. The applicable normative clause and supplier declaration provide the pass/fail limit.

## B.1 Test record structure

Each test record should identify:

- Test identifier and applicable clause, profile, interface, or optional feature.
- Device under test, hardware revision, firmware or gateware revision, and configuration.
- Entrance conditions, including warm-up, lock state, TimeCard synchronization source, power, and environment.
- Equipment, calibration status, traceability chain, and measurement uncertainty.
- Cabling, termination, corrections, and measurement points.
- Procedure and data-processing method.
- Declared limit, decision rule, and treatment of uncertainty.
- Result, retained evidence, and any deviation from the planned method.

A representative arrangement is shown in Figure 3. Signal and protocol adapters depend on the implemented interfaces; the illustration does not require a GNSS input, physical output, or particular analysis metric. Reference origin, such as a characterized laboratory or GNSS reference, is distinct from the interface carrying that reference. The measurement reference may be independent of the applied input reference; identify any common source and correlated error contributions.

![Representative TimeCard test fixture](figures/rendered/test-fixture.pdf)

## B.2 General measurement conditions

The environment should be controlled and recorded at a level appropriate to the declared limit. The TimeCard should complete the supplier-declared warm-up and stabilization interval before a full-performance measurement begins.

A calibrated laboratory reference, characterized GNSS reference, or characterized simulator can be used when its relationship to the measurand and its uncertainty are known. The instrument alone does not establish traceability of the result.

The measurement system should have sufficient bandwidth, noise floor, resolution, stability, and uncertainty to distinguish the declared limit. A fixed ratio between instrument uncertainty and the declared limit is not assumed; the test report should justify the selected system and decision rule.

Cable delay, connector adapters, splitters, terminations, and reference-distribution paths should be characterized when their contribution is material. Corrections should be stated with sign convention and uncertainty.

When an auxiliary test point or fixture is used, document its connection, loading, safe access procedure, and calibrated relationship to the claimed measurement point. Prefer non-destructive access, including a specified fixture where ordinary probes are unsuitable. For logical interfaces, describe how independent observations verify the claimed timing behavior rather than relying solely on the device's own status or error estimate. This guidance does not require new physical test points or unimplemented signal types.

### B.2.1 G.703 measurement interface context

G.703 (04/2016), including Amendment 1 (05/2021) [9], distinguishes a distribution interface in 19.1 from the unbalanced 50 ohm measurement interface in 19.2. For the latter, the timing marker is the leading-edge midpoint, rise time is below 5 ns, pulse width is 100 ns to 500 ms, and the stated measurement-cable length is at most 3 m. Table 19-6 supplies voltage information; its informative status is distinct from the binding voltage limits in P3335 7.3.2.

For an additional claim to Annex B of G.703, record the measurement threshold, edge characterization, cable delay correction, and termination used. That annex concerns the 50 ohm pulse measurement path, not serial Time of Day encoding. An example of an optional serial Time of Day format is G.8271/Y.1366 [B11], Annex A, A.1.3. When a companion message is offered, compare its decoded label with the designated pulse, including across a seconds rollover.

This summary does not change the P3335 profile or imply G.703 conformance. Test 7.3.2 as written, and separately evaluate any claimed G.703 conformance under 7.3.3 against the dated reference. The G.703 requirements control the G.703 claim, including qualifications not reproduced here. The measurement-cable assumption is not a universal limit on antenna cables or other distribution interfaces. The [official ITU catalog](https://www.itu.int/rec/T-REC-G.703-202105-I!Amd1/en) provides the freely available source.

## B.3 Functional verification

### B.3.1 Receive interfaces

| Test | Applicability | Method | Example pass/fail basis |
|------|---------------|--------|-------------------------|
| Discovery and declaration | Each receive interface | Inspect documentation and control capabilities, then compare them with the physical or logical interface. | Type, direction, protocol or signal, limits, measurement point, and synchronization-source identifier are consistent. |
| Reference qualification and status | Each receive interface | Apply supplier-declared acceptable conditions and selected unacceptable counterexamples, then observe state. | Reported acceptance, rejection, synchronization-source identity, and alarms agree with the declared qualification rules for the tested conditions. |
| Boundary behavior | Physical receive interfaces | Exercise declared amplitude, frequency, pulse, or protocol acceptance boundaries without exceeding protection limits. | Accepted and rejected conditions agree with the declared thresholds and hysteresis. |
| Loss and reacquisition | Each receive interface used for synchronization | Remove or invalidate the active reference, then restore it. | State, alarms, transition behavior, and reacquisition time agree with the declaration. |
| Synchronization-source selection | Multiple-reference implementations | Exercise automatic and operator-controlled selection policies. | Active TimeCard synchronization source and selection mode agree with the documented policy. |

P3335 does not prescribe a universal test that proves a reference valid under every possible condition. Reference qualification is evaluated using a finite, declared set of acceptable conditions and counterexamples. The test record should identify that set, the implemented qualification rules, and the limits of the resulting evidence.

### B.3.2 Providing interfaces

| Test | Applicability | Method | Example pass/fail basis |
|------|---------------|--------|-------------------------|
| 1PPS electrical profile | Physical Timing Output profile | Measure low level, high level, on-time edge, pulse width, and rise time into 50 ohms at the declared connector. | Every measured characteristic satisfies 7.3.2 after applying the stated decision rule. |
| 1PPS alignment | Physical Timing Output profile | Compare the 1PPS measurement point with the unified-timescale reference and each interface claiming alignment. | Error remains within the applicable declared and profile limits. |
| Format and epoch | Digital time output | Decode values across startup, normal operation, and a relevant boundary such as second rollover. | Format, epoch, timescale, validity, and rollover agree with the declaration. |
| Discontinuity indication | Interface that can step or become invalid | Cause a declared failover, manual adjustment, reset, or fault. | Output behavior and validity indication agree with 7.3.4 and the supplier declaration. |
| PTM behavior | PCIe Host Mapping profile with PTM | Negotiate PTM and compare its represented measurement point with the unified timescale. | Capability discovery, timestamps, correction model, and uncertainty agree with the declaration. |
| PTP output | Implemented PTP providing interface | Exercise the declared protocol/profile, timestamping points, timescale fields, and validity behavior under normal operation and relevant transitions. | Behavior satisfies the claimed protocol/profile and the declared time-transfer limits. |
| IRIG output | Implemented IRIG providing interface | Decode the claimed code, modulation, on-time marker, and status during normal operation and relevant transitions. | Format and marker agree with the claimed IRIG options and declared alignment. |
| Other host or logical output | Implemented non-PTM host or logical timing interface | Observe timestamp delivery and its declared measurement point; exercise rollover, invalid state, and a relevant host transition. | Format, validity, latency/correction model, alignment, and continuity agree with the mapping and applicable Clause 6 declarations. |

### B.3.3 Control interfaces

| Test | Applicability | Method | Example pass/fail basis |
|------|---------------|--------|-------------------------|
| Required objects | All implementations | Read every object in 8.10.2 through the declared baseline control mapping. | Every object is present and reports neither `unsupported` nor `unspecified` at object level. Any unavailable, stale, or fault status is meaningful and distinguishable from a valid value. |
| Atomic time read | All implementations | Repeatedly read `TC_TIME`, emphasizing second rollover and concurrent updates. | No result combines fields from different measurement instants; nanoseconds remain in range. |
| Object status and freshness | All implementations | Exercise valid values and each mapping-supported unavailable, unsupported, unspecified, stale, and fault condition. Include a valid zero value and a field-level status where the mapping supports one. | Each condition is distinguishable according to 8.10.1; a valid zero is not treated as absent, and stale or faulted data is not presented as current valid data. |
| Conditional discovery | Implementations advertising conditional capabilities | Match each advertised capability to its applicable objects and access modes. Read status objects; verify write-only operations by their documented completion or effect in a suitable test configuration. | Required capability mappings are present. A write-only command need not support readback. A fixed-configuration GNSS receiver reports the applicable read-only objects in 8.10.7 without claiming enable controls. |
| Version and extension compatibility | Versioned or extensible mappings | Submit a supported message containing an unknown optional field or symbolic value, an unsupported mandatory element, an unsupported version, and a nonzero reserved field. | Recognized content is processed; unknown optional content is skipped or preserved as documented; incompatible requests are rejected without changing state; reserved values are not assigned implementation-specific meaning. |
| Invalid and reserved write | Writable mappings | Submit an out-of-range or reserved value in a non-destructive configuration. | The write is rejected and the prior value remains unchanged. |
| Reset and persistence | Reset-capable mappings | Exercise each documented reset type. | Discovery, state, persisted configuration, and time behavior agree with the mapping declaration. |
| Events and telemetry | Mappings implementing events or telemetry | Generate the applicable state-change events in 8.7, including a case without valid time. For streaming, exercise the declared rate, backpressure, and a controlled interruption or overflow. | Event content and time-validity indication satisfy 8.7. Streaming timestamps, ordering, dropped-sample indication, and relation to on-demand reads agree with the declaration. |
| Access control | Managed or Secure Infrastructure profile | Exercise monitoring, configuration, update, and security roles with authorized and unauthorized identities. | Each operation is allowed or denied according to the claimed profile and is reported unambiguously. |

### B.3.4 Host and driver mappings

| Test | Applicability | Method | Example pass/fail basis |
|------|---------------|--------|-------------------------|
| Discovery descriptor | PCIe Host Mapping profile | Locate the descriptor using only the declared baseline locator; validate signature, version, lengths, consistency generation, and every advertised range. | The descriptor is found without guessed MMIO probing, and every resource lies within an assigned BAR and matches its declared capability. |
| Ambiguous or unknown implementation | PCIe Host Mapping profile | Present an unsupported mapping version, inconsistent image identity, out-of-range entry, unknown optional entry, and unrecognized board profile using a fixture or controlled fault injection. | Baseline access is limited to unambiguously valid resources; optional access is rejected without an undocumented MMIO transaction. |
| Binary ABI framing | Binary host mappings | Exercise exact, shorter, longer, unsupported-version, inconsistent-length, and nonzero-reserved-field requests. | Accepted and rejected cases match the documented compatibility rules, and rejected requests do not change device state. |
| Multi-card identity | Host mappings supporting multiple TimeCards | Enumerate at least two instances, record identifiers, reorder or remove them, restart the driver, and reinsert a card. | Selection remains unambiguous; persistent state follows the declared stable identity rather than an enumeration index. |
| Host-time correlation | Mappings advertising host-time correlation | Capture repeated records under normal load and at a second boundary; independently instrument the host calls where practical. | The card read is bounded by the two host readings, sequences advance as declared, the correlation window is consistent, and all timescales and measurement points are identified. |
| Timescale and eligibility safety | Mappings offering samples for host discipline | Exceed the declared window or age limit, remove the known timescale relation, and cause a host-clock discontinuity in separate captures. | A valid raw timestamp can be ineligible for discipline. No cross-timescale offset is asserted without a known relation. A discontinuity inside the bracket yields an unavailable or faulted record; earlier-generation correlations become stale or unavailable. None is submitted as an eligible sample. |
| Time-control ownership | Host mappings permitting multiple timing-control clients | Race two authorized clients for ownership; exercise non-owner writes, timeout, client termination, reset, sleep, and removal. | At most one client controls timing state; non-owner writes have no effect; release and recovery follow the declared rules. |
| Power and removal lifecycle | Host-connected implementations | Exercise supported sleep, hibernation, wake, orderly removal, surprise removal or tunnel disconnect, reinsertion, and driver reload while reads, events, and a bounded write are outstanding. | Operations complete or cancel within declared bounds, no stale sample is returned as current, resources are not accessed while absent, and discovery is revalidated before optional access resumes. |

### B.3.5 Security functions

| Test | Applicability | Method | Example pass/fail basis |
|------|---------------|--------|-------------------------|
| Security declaration | All implementations | Compare every control interface and implemented security function with the declaration required by 8.11.1. | Authentication, authorization, transport protection, update, boot integrity, key storage, anti-rollback, auditing, tamper response, sanitization, and physical-access assumptions are each identified as supported or `none`. |
| Update integrity and authorization | Implementations supporting update; Managed or Secure Infrastructure profile as applicable | Attempt a valid update and controlled invalid cases, including a corrupted payload, an unauthorized signer where signatures are required, and a disallowed rollback where anti-rollback is required. | Only updates satisfying the claimed profile and documented recovery policy are accepted; failure is reported without presenting the rejected image as active. |
| Boot integrity and protected storage | Secure Infrastructure TimeCard profile | Exercise the documented integrity-verification path with an authorized image and a controlled invalid-image or measurement-failure case. Inspect evidence for protection of private keys and credentials. | Timing service does not enter the locked state after failed executable-integrity verification, and protected-storage behavior agrees with the declaration. |
| Transport and replay protection | Secure Infrastructure TimeCard profile with remote IP management | Attempt unauthenticated, incorrectly authenticated, replayed, and modified privileged requests in a controlled environment. | The transport authenticates peers, protects confidentiality and integrity, and rejects replayed or injected privileged operations without applying them. |
| Sanitization | Implementations claiming sanitization | Provision representative data within the declared sanitization scope, invoke sanitization, and exercise a controlled failure where supported. | In-scope data is no longer recoverable through supported interfaces, completion or failure is reported accurately, and a failed operation is not reported as successful. |

Security tests should use controlled fixtures, test credentials, and recoverable configurations. Interface-level sanitization checks alone do not establish erasure of all storage copies; the evidence should also address the declared storage and erasure mechanism, including protected storage, backups, and failure recovery where applicable.

## B.4 Performance measurements

### B.4.1 Time accuracy and TimeCard timestamp accuracy

Compare the declared output or timestamping measurement point with the declared reference timescale. For TimeCard timestamp accuracy, apply events at known instants and compare the assigned timestamps with the reference time at those instants. Record enough data to support the stated maximum, percentile, RMS, or confidence result. Include fixed-delay corrections, uncertainty between the TimeCard synchronization source and reference timescale, event-generation uncertainty, and measurement-system uncertainty. Verify that resolution and granularity are reported separately from the bounded TimeCard timestamp-accuracy result.

A characterized GNSS reference or simulator may be suitable; Appendix I of the dated G.8272 (07/2025) edition [B34] illustrates reference arrangements. Document the simulator's RF-to-timing-output alignment and reference uncertainty when those paths are used. Distinguish a transfer comparison relative to the applied stimulus from an absolute UTC claim, and account for any common-reference cancellation as required by 6.3.

### B.4.2 ADEV and TDEV

Acquire a continuous phase or time-error record for a duration sufficient to support the declared averaging intervals. State the sample interval, estimator, overlap, detrending, gap handling, and confidence basis. Compare the resulting curve or points with the bounded declaration.

### B.4.3 MTIE

Acquire the time-error sequence at the declared measurement point and compute MTIE for the stated observation intervals. Record total data length, sample interval, window implementation, missing-data treatment, and preprocessing. Compare each applicable interval with the declared bound.

### B.4.4 Frequency output stability

Measure at the declared frequency providing-interface point using the stated reference, termination, operating mode, and environmental conditions. Acquire timing observations with adequate bandwidth and duration for the metric. Record the instrument floor and reference uncertainty, sampling and filtering, missing observations, and any removal of offset or drift permitted by the method.

For jitter, apply the specified measurement band and compare the stated statistic with the corresponding limit. For wander, compute the specified time-domain measure, such as MTIE or TDEV, at the applicable intervals and compare it with its own bound or mask. Report fractional frequency offset separately over the stated averaging interval when evaluating a frequency-offset claim. Apply the decision rule in 6.3 to each result. An observation stream that does not resolve the specified jitter band is not evidence of compliance with that limit.

**Example: reusing a 10 MHz measurement record.** Consider a TimeCard that provides a 10 MHz output. A uniformly sampled record of phase difference at the output connector relative to a characterized reference can be expressed as time error in seconds by dividing the unwrapped phase difference in radians by $2\pi$ times the nominal frequency in hertz [B16]. No absolute epoch or separate time-of-day output is needed for this comparison. Record the reference and instrument noise floor, operating state, termination, sample interval, record duration, and filtering. For example, a record taken while locked documents that state, not holdover.

At each intended averaging interval, check separately whether the sampling, filtering, record length, gaps, and measurement uncertainty support TDEV (seconds) and ADEV (dimensionless). When supported, compute both from the same time-error sequence using their respective estimators. An ADEV summary alone does not provide the underlying observations needed for TDEV. Report any unsupported intervals and identify whether a new capture is needed. This example does not require a 10 MHz output, either metric, or a performance limit. See B.6 for handling the supporting record.

### B.4.5 Pulse timing variation

Capture the declared edge using the stated termination and bandwidth. Use the declared sample population and ideal-event model. Compute the exact RMS, standard-deviation, percentile, peak-to-peak, or bounded statistic stated by the supplier.

### B.4.6 Noise transfer

Apply the declared timing-variation stimulus at the receive-interface measurement point while the TimeCard is synchronized to that input. Simultaneously measure the applied input variation and the response at each applicable providing-interface measurement point. Sweep or otherwise exercise the declared frequency range, observation intervals, amplitudes, and operating configurations. Remove or bound fixture and reference-distribution contributions, compute the declared transfer response or mask, and compare the result with the supplier's bounded declaration.

### B.4.7 Noise tolerance

Apply the declared timing-variation profile at the receive-interface measurement point while monitoring reference validity, alarms, selected TimeCard synchronization source, lock state, holdover state, and the providing-interface metrics named in the acceptance criteria. Exercise the declared threshold or mask and enough adjacent conditions to establish the boundary, including any specified dwell and hysteresis. Compare the observed threshold and every monitored outcome with the supplier's bounded declaration. The test should distinguish loss of an input acceptance criterion from an output limit exceeded through otherwise valid noise transfer.

### B.4.8 Holdover

Lock the TimeCard for the declared preconditioning interval. At holdover entry, remove or reject the synchronization references used by the TimeCard, but retain an independent measurement reference. Record the entry comparison, its uncertainty, elapsed time, and the temperature and power profile. For an absolute claim, establish the entry time error relative to the declared timescale. If that offset is unknown, compare only the change from the entry reading against an initial-offset-relative bound (see A.9).

Compare the observed envelope over the declared holdover duration with the corresponding limit. Compute MTIE separately when required by the claimed variation bound or performance class, identifying its observation intervals and the elapsed holdover record used. Do not substitute MTIE for the error envelope. Verify reference-restoration behavior and any additional conditions in a referenced holdover profile.

## B.5 Environmental and transition tests

Environmental tests should follow the supplier-declared profile and the reporting fields in 9.5. Timing measurements should continue during the applied stimulus when the claim concerns operational performance, rather than relying only on a post-test functional check.

Transition testing should cover each state change identified in 6.9. The record should correlate physical outputs, digital timestamps, host-time correlations, control state, ownership, alarms, events, and host lifecycle state so that continuity and reporting behavior can be evaluated against the same timeline.

## B.6 Reporting

For example, consider a declared upper limit of 100 ns and a measured value of 96 ns with an expanded uncertainty of 8 ns. If the stated decision rule requires the entire coverage interval to lie at or below the limit for a pass, the upper endpoint of 104 ns prevents a pass. It does not by itself prove the device exceeded 100 ns. Record the outcome defined by the rule, its uncertainty basis, and the measured result separately. This example does not prescribe a universal guard band.

The retained evidence package should include raw or losslessly transformed data, processing software and version, configuration files, plots with units and uncertainty, and a clear mapping from every conclusion to the applicable requirement and declared limit. The report should identify these records, their revisions, and the access authority when they are retained separately or shared under confidentiality arrangements. The public conformance statement and performance declarations (see 4.7 and 6.1) are distinct from this evidence package. A restricted-access package still needs to support evaluation of the claim under 4.7 and 4.8.
