# Annex A: Metrics (Informative)

This annex summarizes timing and frequency metrics used by the normative performance declarations in Clause 6. The controlling definitions and calculation methods are those in the normative references cited by the applicable requirement. The environmental-sensitivity discussion in A.11 condenses concepts from IEEE Std 1193-2022 [3] for convenient application to TimeCards; IEEE Std 1193-2022 remains the controlling source where a normative requirement cites it.

## A.1 Metric selection

No single metric characterizes every aspect of a TimeCard. A useful declaration selects metrics according to the behavior being evaluated:

| Behavior | Common metric or result |
|----------|-------------------------|
| Offset from a reference timescale | Time error with a stated bound or statistic |
| Bounded time variation | MTIE |
| Stochastic time variation | TDEV |
| Fractional-frequency stability | ADEV or modified ADEV |
| Jitter or wander of a frequency output | Defined jitter statistic or wander metric, such as MTIE or TDEV, over the specified bandwidth or intervals |
| Pulse or event timing | Time error and an explicitly defined timing-variation statistic |
| Transfer of input timing variation to an output | Noise-transfer response, gain, bandwidth, peaking, or mask |
| Accepted input timing variation without a declared loss of function | Noise-tolerance threshold or mask |
| Reference-loss behavior | Absolute or initial-offset-relative time-error envelope; MTIE additionally when applicable |

The metric name alone is insufficient. The measurement point, operating state, averaging or observation interval, bandwidth, environmental conditions, and uncertainty determine what a result means and therefore should be documented with the result.

## A.2 Allan deviation

Allan deviation (ADEV) characterizes fractional-frequency stability as a function of averaging time $\tau$. For $N$ successive fractional-frequency averages $\bar{y}_i$ of duration $\tau$, the non-overlapping estimator is:

$$
\sigma_y(\tau) = \sqrt{\frac{1}{2(N-1)}\sum_{i=1}^{N-1}\left(\bar{y}_{i+1}-\bar{y}_i\right)^2}.
$$

Overlapping estimators use more of the available data and can provide better confidence, but the estimator, sampling interval, dead time, preprocessing, and confidence basis should be reported. ADEV values from different averaging intervals or estimator configurations are not directly interchangeable.

## A.3 Time deviation

Time deviation (TDEV) characterizes stochastic time variation as a function of averaging time. It is related to modified Allan deviation $\operatorname{mod}\sigma_y(\tau)$ by:

$$
\operatorname{TDEV}(\tau) = \frac{\tau}{\sqrt{3}}\operatorname{mod}\sigma_y(\tau).
$$

TDEV is useful when assessing time-transfer noise and wander. A report should identify the underlying time-error sequence, sampling interval, averaging factors, filtering, and treatment of gaps or outliers.

TDEV is expressed in seconds; labelled submultiples such as nanoseconds may be used. Averaging time is a separate time quantity. TDEV describes time stability, whereas ADEV describes fractional-frequency stability; the equation above uses modified Allan deviation, not ordinary Allan deviation.

## A.4 Maximum time interval error

Maximum time interval error (MTIE) is the maximum peak-to-peak time-error variation in any observation window of duration $\tau$. For a time-error function $x(t)$ over the available record, it can be expressed as:

$$
\operatorname{MTIE}(\tau) = \max_{t_0}\left[\max_{t_0 \le t \le t_0+\tau}x(t)-\min_{t_0 \le t \le t_0+\tau}x(t)\right].
$$

MTIE is a worst-observed-window statistic. The total record length, sampling interval, treatment of missing data, and observation intervals should accompany a reported curve or limit.

MTIE is expressed in seconds, with labelled submultiples permitted. It measures variation, not absolute offset: adding the same constant to every time-error sample leaves MTIE unchanged. A constant 1 microsecond error therefore has zero MTIE. Absolute time-error and holdover claims need the applicable error bound in addition to any MTIE result.

## A.5 Phase noise

Single-sideband phase noise $\mathcal{L}(f)$ characterizes phase fluctuations near a periodic carrier as a function of offset frequency $f$ and is commonly expressed in dBc/Hz (IEEE Std 1139-2022 [2]). It is useful for oscillator and frequency-reference characterization. At a TimeCard output, the local oscillator is only one contributor; disciplining, distribution, and the interface itself can change the timing variation observed there.

An application specification can assess the delivered signal in the time domain. Each statistic describes a different property. For example, TDEV summarizes time fluctuations with an averaging-time-dependent weighting; it does not recover a unique phase-noise spectrum. A spectrum can be used to estimate band-limited RMS time jitter with an identified carrier frequency, integration band and weighting [B16]. Different spectra can yield the same integrated value, so an RMS jitter result alone does not verify a pointwise spectral mask.

## A.6 Pulse and event timing variation

For a pulse or event stream, time error relates the measured event to the declared reference event. Its constant and dynamic components and any timing-variation statistic should be identified without assuming that one statistic describes all behavior. A TimeCard declaration should define:

- The ideal event model and any trend or deterministic component removed.
- The event or edge used as the measurement marker.
- Measurement bandwidth and observation interval.
- Sample count and handling of missing or invalid events.
- Statistic, such as RMS, standard deviation, peak-to-peak observed range, percentile, or bounded maximum.
- Whether fixed offset is included or removed.

State the subtraction order: a positive arrival delay of the output edge relative to a reference edge is not the same convention as indicated clock time minus reference time. For a record in which every edge arrives 50 ns late, the RMS of the uncorrected arrival delays is 50 ns, while their standard deviation and peak-to-peak range are both zero. Removing a mean or fixed delay changes the measurand; a centered result alone does not bound the original offset. Peak-to-peak range also depends on sample count and observation time.

The word *jitter* has domain-specific meanings. ITU-T G.810 [10] separates jitter and wander at a timing-variation frequency of 10 Hz. This is not a boundary defined by the pulse repetition rate. A once-per-second edge-error record does not, by itself, resolve a high-frequency jitter spectrum; the sampling, filtering, and aliasing limitations should be stated. Use time error and timing variation for general 1PPS reporting, and a specific jitter or wander definition only where the applicable method supports it.

## A.7 Noise transfer and noise tolerance

Noise transfer characterizes how timing variation present at a selected receive interface appears at a selected providing interface while the TimeCard is synchronized to that input. A linearized transfer function, gain and phase response, bandwidth and peaking result, or bounded input-to-output mask may be suitable. The declaration should identify both measurement points, the stimulus type and amplitude, the frequency range or observation intervals, the local timing function and servo configuration, and any nonlinear or time-varying behavior that limits the chosen representation.

Noise tolerance characterizes the timing variation that a receive interface can accept while satisfying declared criteria. The criteria can include remaining locked, retaining the selected reference, avoiding a specified alarm or holdover transition, and keeping a providing-interface metric within a declared bound. The result should state the input stimulus or mask, nominal signal conditions, test duration, threshold-search method, hysteresis, monitored state and outputs, and the first criterion that fails. Noise tolerance describes accepted input variation; it does not by itself characterize the variation transferred to an output.

For packet timing inputs, the stimulus may be a reproducible packet-delay-variation model rather than sinusoidal phase modulation. The packet rate, delay distribution or sequence, asymmetry, loss and reordering behavior, traffic conditions, and random seed or retained stimulus record should accompany the result.

For TDEV, MTIE, noise-transfer, noise-tolerance, and holdover masks, identify the governing document and edition, class and mask identifier, parameter set, intervals, filtering, and acceptance rule. These identifiers connect the guidance here to the declaration requirements in 6.1; the annex does not introduce a new mask or limit.

## A.8 Qualified accuracy terms, precision, resolution, and granularity

| Term | Use in IEEE P3335 |
|------|----------------------|
| Time accuracy | Closeness of indicated time to a declared reference timescale; numerical claims are expressed as time error and uncertainty. |
| Frequency accuracy | Closeness of indicated frequency to a declared reference frequency; numerical claims are expressed as fractional-frequency offset and uncertainty. |
| TimeCard timestamp accuracy | Closeness of an event timestamp to the declared reference time at the corresponding event instant and measurement point; numerical claims are expressed as bounded timestamp error and uncertainty. |
| Precision | Closeness of agreement among repeated indications under stated conditions. |
| Resolution | Smallest change in a measured quantity that produces a perceptible change in indication. |
| Granularity | Smallest step representable by an encoding or interface. |

A fine timestamp granularity does not by itself imply equally fine resolution, precision, time accuracy, or TimeCard timestamp accuracy.

These terms define P3335 performance-declaration semantics and are aligned with the corresponding measurement concepts used by IEEE Std 1588-2019 [4]. When an implementation claims an IEEE 1588 mapping, IEEE Std 1588-2019 governs the protocol fields and state-machine behavior, while the definitions in Clause 3 govern P3335 conformance and performance declarations. Under 4.7 and 7.3.3, an implementation-specific departure is identified in the conformance statement and is not to be represented or interpreted as IEEE 1588 conformance.

P3335 does not use unqualified *accuracy* as a quantitative metric. It uses time accuracy, frequency accuracy, and TimeCard timestamp accuracy only in their declared contexts, with numerical claims expressed using the applicable error and uncertainty. An IEEE 1588 `clockAccuracy` value is a protocol encoding that is mapped to the applicable measured or declared time-accuracy range under 6.4. P3335 uses *precision* for repeatability, *resolution* for the smallest perceptible change in indication, and *granularity* for the smallest representable encoding step. These terms are not interchangeable, and an IEEE 1588 timestamp field width or scaling does not, by itself, establish P3335 resolution, precision, time accuracy, or TimeCard timestamp accuracy.

## A.9 Holdover time error

During holdover, time error can be represented conceptually as:

$$
x_H(t)=x_0+y_0t+\frac{1}{2}Dt^2+\int_0^t n_y(u)\,du,
$$

where $x_0$ is time error at holdover entry, $y_0$ is initial fractional-frequency offset, $D$ is a linear fractional-frequency drift rate, and $n_y$ represents residual frequency fluctuations. Temperature, aging, retrace, supply sensitivity, and the quality of the pre-holdover estimate can alter these terms.

A holdover declaration should therefore identify the prior lock duration and TimeCard synchronization source, entry condition, elapsed holdover interval, temperature profile, initial error treatment, and behavior on reference restoration.

An absolute envelope bounds error relative to the declared reference timescale. An initial-offset-relative envelope bounds the change since entry. For example, if the entry and later comparisons use the same measurement reference, their difference cancels a common unknown constant offset. It does not cancel drift of that reference. Report the uncertainty of the change and, for an absolute claim, the entry offset and its uncertainty. MTIE characterizes variation within the record and does not recover a missing initial offset.

## A.10 Ensemble and correlation considerations

For $N$ independent synchronization sources with equal variance, ideal averaging reduces standard deviation by a factor of $\sqrt{N}$, giving an ensemble deviation proportional to $1/\sqrt{N}$. Real synchronization sources can share environmental, receiver, antenna, power, or network errors, so error correlation reduces or eliminates that benefit.

An ensemble result should identify the synchronization-source population, weighting or selection method, error-correlation assumptions, rejection criteria, and behavior as synchronization sources become unavailable or degraded.

## A.11 Environmental sensitivity

Common environmental sensitivity quantities include fractional-frequency change per degree of temperature, fractional-frequency change per unit acceleration, supply sensitivity, and aging rate. Reports should distinguish static sensitivity from transient response and should identify axis, stimulus frequency, rate of change, settling time, and hysteresis when relevant.

Concurrent logging of environmental quantities and timing error helps separate environmental sensitivity from reference or measurement-system noise.
