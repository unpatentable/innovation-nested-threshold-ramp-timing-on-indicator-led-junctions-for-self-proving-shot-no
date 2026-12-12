# Nested-Threshold Ramp Timing on Indicator LED Junctions for Self-Proving Shot-Noise Entropy

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Quantum Cryptography](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=quantum-cryptography)

---

### Why We Invented This Technology
Every encryption key is only as strong as the random numbers behind it, and cheap connected devices (home routers, cameras, baby monitors, medical sensors, smart meters) often start up with too little entropy. A 2019 Keyfactor study of about 75 million RSA certificates found roughly 1 in 172 shared a factor and were trivially breakable, mostly from IoT-class devices. Chip-scale quantum random number generators that could fix this at the source sit behind patent clusters held by a few firms (e.g. ID Quantique/SK Telecom, Quintessence Labs, Toshiba), so they ship in premium phones and data-centre gear rather than in the cheap microcontrollers inside most of the world's ~15-20 billion connected devices. Hundreds of millions of households and small clinics are left exposed to silent key compromise, device hijacking and privacy loss. These figures are from memory and were not checked by a web search for this run.

### The Innovation
## Abstract
A firmware-only entropy source turns an LED that a device already carries into a charge-integrating detector. The floating junction ramps under photocurrent while a comparator with a stepped reference and a hardware timer capture timestamp four nested threshold crossings on one ramp. Each step transfers a fixed charge, so shot noise imposes a relative timing jitter of 1/√N that no change in light level can remove. Covariances between time increments separate shot noise (zero), readout noise (negative) and slow classical drift (positive). Combined with an in-situ capacitance measurement, this yields a live estimate of the elementary charge as the health proof. Every output carries an entropy credit computed from its own ramp duration.

## Background & Prior Work
Commercial QRNG chips (e.g., ID Quantique's Quantis family) pair an LED with a CMOS image sensor and rely on pixel variance tracking the mean, the approach of Sanguinetti et al. (2014). Other designs use balanced photodiodes with amplifiers and ADCs (arXiv:2409.20515), LED–phototransistor pairs with digitised voltage (US 10,048,941), or a shot-noise threshold check on differenced signals (US 10,635,403). All need dedicated detectors, analog front ends or controlled intensity. Separately, Dietz, Yerazunis and Leigh (2003) showed that a GPIO-connected LED senses light through junction discharge timing. Infrared astronomy uses up-the-ramp sampling to separate read noise from photon noise (Fixsen et al. 2000; Rauscher et al. 2007).

This concept differs in four ways:
- **Measured quantity:** first-passage time to a fixed charge, not counts in a fixed time.
- **No intensity control:** the proof works under uncontrolled light.
- **Noise separation:** noise classes are told apart by the sign of increment covariances within one ramp.
- **Absolute check:** measuring node capacitance in place turns the shot term into an elementary-charge estimate.

## Competitive Landscape & Strategic Edge
ID Quantique, Quside, QuintessenceLabs, Quantum eMotion and EYL sell dedicated QRNG silicon or modules. MCU vendors ship ring-oscillator TRNGs whose health tests are purely statistical (NIST SP 800-90B repetition-count and adaptive-proportion tests). The blind spot is that all of them treat the sensor's voltage or count as the observable. That requires an amplifier or a fine ADC, because shot noise on a picofarad node is tens of microvolts, below one LSB of a 12-bit MCU ADC (about 0.8 mV at 3.3 V). Timing a slow ramp converts those microvolts into several timer ticks using only a comparator and a capture register. The health evidence is a physical constant rather than a bit-pattern statistic, and the bill-of-materials cost is zero.

## Core Concept
**Configurations.** Two wiring modes cover most boards.
- *Mode R (reverse bias, preferred):* the LED sits between two GPIOs, or between a GPIO and a rail such that it can be reverse-biased. The anode side is held low and the cathode is driven to VDD for at least 1 µs. The pin is then released to high impedance and routed to the MCU's analog comparator. Photocurrent discharges the node.
- *Mode P (photovoltaic, single pin):* the anode is on an analog-capable pin and the cathode is grounded. The pin is driven low and released, and photocurrent charges the node upward. Thresholds stay at or below 0.6 V, where forward conduction of a red or amber LED is negligible (estimated below 1 pA).

In both modes the comparator reference steps through four levels as each crossing fires: for example 2.7/1.9/1.1/0.3 V in Mode R, or 0.15/0.30/0.45/0.60 V in Mode P. Each crossing latches a free-running timer through hardware input capture, so interrupt latency does not enter. This gives timestamps t0…t3 and increments D1, D2, D3. Using t0 at the first threshold, rather than at reset, cancels kTC reset noise and charge injection (correlated double sampling).

**Governing physics.** Each step moves charge CΔV, i.e. N = C·ΔV/q carriers. For independent carrier generation, the first-passage time to N events has relative standard deviation 1/√N, whatever the photocurrent or its waveform. Example for Mode R with C = 15 pF and ΔV = 0.8 V:
- N ≈ 7.5×10⁷ per step, giving a relative jitter of 1.16×10⁻⁴.
- The full 2.4 V ramp has N ≈ 2.25×10⁸; at 6 ms duration (photocurrent ≈ 6 nA) the shot jitter is about 0.40 µs.
- That is 6.4 ticks of a 16 MHz timer or 19 ticks at 48 MHz.
- The equivalent node noise is √(qΔV/C) ≈ 92 µV per step.
- Shot variance exceeds kTC variance by qΔV/kT ≈ 31.

**Covariance decomposition.** Normalise each increment by its own running mean, x_j = D_j/⟨D_j⟩. This also absorbs the voltage dependence of junction capacitance. Three noise classes contribute.
- *Shot noise:* independent between increments, variance 1/N.
- *Per-crossing readout error:* comparator noise, reference-step noise and tick quantisation, with relative variance σ_e² per crossing. It enters adjacent increments with opposite sign.
- *Slow multiplicative fluctuation:* ambient flicker slower than the ramp and clock wander, with relative variance ρ². It scales all increments together.

Hence:
- v = Var(x_j) = 1/N + 2σ_e² + ρ²
- c1 = Cov(x_j, x_j+1) = −σ_e² + ρ²
- c2 = Cov(x_1, x_3) = ρ²
- Solving: **1/N̂ = v + 2·c1 − 3·c2**

Running sums over M ramps suffice, using a few 32-bit accumulators. The relative precision δ of N̂ needs roughly M ≈ 2[(1+κ)/δ]² ramps, where κ is the ratio of non-shot to shot variance. For κ = 3 and δ = 0.15, M ≈ 1,400, about 10 s.

**Elementary-charge proof.** Node capacitance C_eff is measured in place by one of two methods.
- A capacitive voltage divider against the ADC hold capacitor, the standard capacitive-touch technique: precharge the node, share charge with a discharged hold capacitor, and read the ratio.
- In new designs, the ratio of mean ramp times with and without a 1–5 % C0G reference capacitor (10–22 pF) switched in by a spare GPIO.

Then q̂ = C_eff·ΔV/N̂ and F̂ = q̂/(1.602×10⁻¹⁹ C). The proof passes when three conditions hold:
1. F̂ lies in an acceptance window, proposed as 0.7–2.0 (estimate, set by C_eff tolerance and bidirectional pin leakage, which can only raise F̂).
2. N̂ agrees within tolerance at two photocurrent levels differing by at least 3×.
3. Standard SP 800-90B repetition-count and adaptive-proportion tests pass on the raw ticks.

Condition 2 matters because fast classical noise and thermal noise from a resistive leakage path both change relative variance with ramp duration, whereas the shot term does not. A resistive path such as flux residue or moisture carries current with thermal rather than shot noise, lower by about 2kT/qV, and drives F̂ below the window.

**Light levels.** Photocurrent comes from ambient light or from a partner LED. A co-packaged RGB die is ideal: the red die absorbs green or blue emission. The partner is driven push-pull, through the internal pull-up (tens of µA), or left off. Firmware selects the combination that puts ramp duration in a target window of 2–20 ms.

**Per-ramp entropy credit.** The raw sample is (t3 − t0) in ticks. Its shot-noise standard deviation is σ = (t3 − t0)/√N_tot, computed with the nominal q. The credited min-entropy is h = log2(√(2π)·σ/τ) minus a derating margin (proposed 50 %), where τ is the tick period. All classical components are treated as known to an adversary.
- Ramps shorter than T_min = m·τ·√N_tot (m ≥ 4) receive zero credit. Flooding the LED with bright light therefore reduces the claimed entropy instead of silently degrading it.
- In darkness with no partner LED, the source reports "no entropy".
- Credited samples feed an SP 800-90B vetted conditioner (e.g., HMAC-SHA-256) that seeds a DRBG.
- Estimated yield: about 150 ramps/s × about 2 credited bits ≈ 300 bit/s, i.e. a 256-bit seed per second.

**Proof record.** The tuple {v, c1, c2, ⟨D_j⟩, C_eff, M, τ, drive level} for both levels is exported with a hash chain. Audit ramps that are never used for keys can be released raw, so a third party can recompute F̂.

## Physics & Logical Feasibility
The design rests on four established results:
- Carrier generation in a reverse-biased or weakly illuminated junction is Poissonian (Schottky).
- First-passage time to a fixed count has a Gamma distribution, which is Gaussian for N ~ 10⁸.
- Independent increments are uncorrelated.
- Differencing adjacent timestamps anticorrelates per-crossing errors with coefficient −½.

Charge balance holds: I·T = C·ΔV, so 6 nA for 6 ms gives 36 pC, matching 15 pF × 2.4 V. Reference settling takes microseconds against millisecond steps. LED reverse ratings (typically 5 V) exceed 3.3 V.

Critical assumptions:
- Photocurrent of at least about 1 nA is available (estimate for indicator LEDs under indoor light, higher with a partner emitter).
- Pin leakage is small relative to photocurrent.
- Readout noise is uncorrelated between crossings.
- Classical fluctuations are either slow across a ramp or exposed by the two-rate check.
- The entropy bound is device-dependent (trusted firmware), not device-independent.

## Implementation Readiness & Key Constraints
Development needs only evaluation boards, a dark box, a calibrated light source and an oscilloscope, estimated under $25,000 including labour over about six months.

1. **Months 1–2:** measure κ and comparator noise on three MCU families with comparators and selectable references (e.g., nRF52, ATtiny 1-series, PIC16F1xxx). This is the main unknown, since vendors rarely specify comparator noise.
2. **Months 2–4:** build the reference firmware (a few kilobytes, estimated), the capacitance calibration, and temperature sweeps from −20 to 70 °C.
3. **Months 4–6:** produce the SP 800-90B entropy-assessment package and release the open reference implementation.

Constraints:
- The board must expose the LED on a comparator-capable pin with reversible or floatable wiring.
- Many existing boards will qualify only for Mode P or not at all.
- Leakage roughly doubles per 10 °C.
- The high-impedance node picks up mains and RF interference, which must show up in ρ² or fail the rate check.

## Utility & Purpose
Low-cost connected devices often seed key generation from weak sources, and dedicated QRNG parts add a price premium out of proportion to commodity LED costs. This method gives qualifying devices already in the field a physics-referenced entropy source through a firmware update. It gives new designs one at zero or one-cent added cost. Beneficiaries include makers of home routers, sensors, medical peripherals and utility meters, and the households, clinics and utilities that depend on their keys. Immediate uses are boot-time DRBG seeding, TLS and DTLS key generation, device-identity provisioning, and seed material for post-quantum key generation.

## Potential Applications & Impact
Beyond indicator LEDs, the same nested-threshold timing applies to any junction that firmware can float against a comparator. Candidates include optical-port diodes in meters, optical smoke-chamber photodiodes and pulse-oximeter probes, where the circuit allows it. Certification bodies gain a compact, recomputable health record tied to a physical constant, which could complement the statistical health tests in SP 800-90B and AIS 31 evaluations.

For research and teaching, the estimator doubles as a sub-dollar measurement of the elementary charge. More broadly, open publication of the timing and covariance method makes "verifiable shot-noise entropy" a firmware feature rather than a licensed component. It also lowers the barrier for open hardware security modules, mesh-network nodes and community infrastructure.

## Market/Adoption Feasibility (If Applicable)
Marginal hardware cost is zero for retrofit and about $0.01 for a reference capacitor in new designs. Adoption channels are open RTOS entropy drivers (Zephyr, Mbed TLS entropy hooks) and vendor SDK examples. The barriers are per-board qualification of wiring, capacitance and leakage, modest throughput (hundreds of bits per second, adequate for seeding only), and conservatism among certification laboratories. The enabling factors are already widespread: comparators with internal reference ladders, timer input capture, and hash-based conditioners in standard libraries. Scaling requires no supply chain, only a maintained compatibility list and automated self-qualification at first boot.

## Risk & Counterarguments
- **Readout noise:** it may exceed shot noise by a large factor on some MCUs, lengthening proof convergence to minutes.
- **Noise model:** 1/f comparator noise or interference near the ramp rate could bias the three-term model.
- **Capacitance error:** tolerance on the hold capacitor widens the F̂ window and weakens the absolute claim in retrofits.
- **Compromised firmware:** it can forge any proof record. The scheme detects faults, environmental failure and optical flooding, not a malicious device.
- **Availability:** a dark enclosure with no partner LED yields no output.
- **Overclaiming:** marketing this as "device-independent quantum randomness" would be false.
- **Prior use:** hobby-level LED-timing randomness may exist undocumented.

## Open Questions & Future Research Directions
- How large is κ across MCU families and temperatures?
- Can a Schmitt-trigger digital input replace the comparator, using varied precharge to create nested charge quanta?
- What is the tightest min-entropy bound when classical noise is adversarial and non-Gaussian?
- Can the proof record be bound to remote attestation (e.g., PSA or DICE) so that verified firmware vouches for it?
- How do LED ageing and encapsulant yellowing shift C_eff and photocurrent?
- Would five or more thresholds permit a model-mismatch test through higher-lag covariances, which shot and readout noise both predict to be zero?
- Can the method extend to SiPM-free low-light medical sensors as a self-test?

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is Sanguinetti et al.'s camera QRNG with its variance-to-mean check, Dietz et al.'s GPIO LED discharge sensing, and up-the-ramp noise models from astronomy. Three searches found no publication combining them, and none describing either of the following:
- Fixed-charge first-passage timing on an LED junction as the entropy observable.
- A health proof that separates shot, readout and drift noise by the sign of increment covariances on a single ramp, then converts the shot term to an elementary-charge estimate through in-situ capacitance measurement.

The search was limited to three queries, so absence of earlier disclosure is not established. The components are known; the claimed contribution is this specific combination and estimator.

## References & Prior Art Checks
From recall:
- Dietz, Yerazunis, Leigh, "Very Low-Cost Sensing and Communication Using Bidirectional LEDs," UbiComp 2003.
- Fixsen et al., PASP 2000; Rauscher et al., PASP 2007 (up-the-ramp sampling).
- Janesick, *Photon Transfer*, SPIE 2007.
- NIST SP 800-90B (2018).

Found by search:
- [Sanguinetti et al., PRX 4, 031056](https://arxiv.org/pdf/1405.0435)
- [Herrero-Collantes & Garcia-Escartin review](https://arxiv.org/pdf/1604.03304)
- [Compact balanced LED QRNG](https://arxiv.org/pdf/2409.20515)
- [US 10,048,941](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10048941)
- [US 10,635,403](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10635403)

**Prior art searched:**
1. "LED as photodiode discharge time random number generator microcontroller GPIO shot noise entropy source". Used: arXiv:2409.20515 and US 10,048,941. No GPIO discharge-timing generator was found.
2. "quantum random number generator photocurrent integrate capacitor threshold crossing time jitter shot noise first-passage self-test Fano factor". Used: arXiv:1405.0435, arXiv:1604.03304 and US 10,635,403. No first-passage scheme was found.
3. "\"time-to-threshold\" OR \"integrate-and-fire\" OR \"relaxation oscillator\" photodiode capacitor random number generator shot noise comparator timer patent". Results were generic relaxation-oscillator and light-to-frequency patents (e.g., [US 6,590,372](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6590372)), none for random number generation.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/nested-threshold-ramp-timing-on-indicator-led-junctions-for-self-proving-shot-noise-entropy)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-nested-threshold-ramp-timing-on-indicator-led-junctions-for-self-proving-shot-noise-entropy)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-nested-threshold-ramp-timing-on-indicator-led-junctions-for-self-proving-shot-noise-entropy)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Nested-Threshold-Ramp-Timing-on-Indicator-LED-Junctions-for-Self-Proving-Shot-Noise-Entropy.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Nested-Threshold-Ramp-Timing-on-Indicator-LED-Junctions-for-Self-Provi.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Nested-Threshold-Ramp-Timing-on-Indicator-LED-Junctions-for-Self-Pro.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/plHbBUkZjNIfNSw5QGkOz_qbJoBVWBkfuuCXQyF0HTE)
- [View Implementation Guide on Arweave](https://arweave.net/aIe3YmetLtcgRqddg46LOCMyPQ2Rp4soh8aEv5rbkaA)

**Suggested Citation:**
> Unpatentable.org (2026). *Nested-Threshold Ramp Timing on Indicator LED Junctions for Self-Proving Shot-Noise Entropy.* Defensive Publication Series.
> https://unpatentable.org/innovation/nested-threshold-ramp-timing-on-indicator-led-junctions-for-self-proving-shot-noise-entropy

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Quantum Cryptography",
  "published": "2026-12-12",
  "arweave_main_tx": "plHbBUkZjNIfNSw5QGkOz_qbJoBVWBkfuuCXQyF0HTE",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "aIe3YmetLtcgRqddg46LOCMyPQ2Rp4soh8aEv5rbkaA",
  "value_unlocked": "$25B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
