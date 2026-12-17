# AC Supply, Active Filters and Voltage Protection

**ENG209 | Murdoch University | 2026**

Design and Falstad simulation of a regulated dual-rail power supply, three active filter channels and a relay-based voltage monitoring circuit. The project integrates analogue signal processing, power supply design and abnormal-voltage response in one simulated system.

![Complete integrated circuit](images/integrated-circuit.png)

## Engineering objectives

- Simulate a regulated ±12 V supply for the filter stages.
- Separate a composite signal into low-, band- and high-frequency channels.
- Compare calculated and simulated filter performance.
- Evaluate the integrated system under normal, under- and overvoltage conditions.

## Power supply and filter architecture

The documented supply uses a centre-tapped transformer, rectification, 470 µF smoothing capacitors and Zener regulation. The filter stages use LM741 operational amplifiers in the simulation.

| Channel | Topology | Target input component | Expected amplitude (Vpp) | Reported integrated output (Vpp) |
|---|---|---:|---:|---:|
| Low-pass | Second-order Sallen–Key | 50 Hz | 4 | 3.857 |
| Band-pass | Fourth-order multiple feedback | 1,414 Hz | 6 | 6.076 |
| High-pass | Fourth-order Sallen–Key | 5,000 Hz | 9 | 8.930 |

The report lists the band-pass component as 1,413 Hz in some figures and 1,414 Hz in the integrated input expression. The table uses the latter.

### Filter schematics

![Low-pass circuit](images/low-pass-circuit.png)

![Band-pass circuit](images/band-pass-circuit.png)

![High-pass circuit](images/high-pass-circuit.png)

## Integration and measured simulation outputs

Composite input used in the final simulation:

$$v(t)=2\sin(2\pi50t)+3\sin(2\pi1414t)+4.5\sin(2\pi5000t)$$

![Integrated waveforms](images/integrated-waveforms.png)

[Additional composite output evidence](images/composite-outputs.png).

## Voltage protection

The simulated monitoring circuit controls a relay and is supported by an auxiliary supply. The report describes switching thresholds around 228 V and 252 V RMS.

![Voltage protection circuit](images/voltage-protection.png)

| Simulated input | Relay state | Supply rails |
|---|---|---|
| 240 V RMS | Closed | Approximately ±12 V |
| 216 V RMS | Open | Decreasing |
| 264 V RMS | Open | Decreasing |
| Return to 240 V RMS | Closed | Recover toward ±12 V |

[Undervoltage screenshot](images/undervoltage-trip.png) · [Overvoltage screenshot](images/overvoltage-trip.png).

## Engineering evaluation

The group report describes successful simulated separation of target frequencies, fault disconnection and recovery. These are report-derived results, not physical measurements. Further work would assess component tolerances, thermal and loading effects, non-ideal op-amp behaviour, protection coordination and electrical safety.

## Team and scope

Corey Scott-Lobmiller and Maxim Bennett. Individual contributions have not yet been established in the supplied report. Original circuit simulator files were not supplied; the repository contains selected schematic and waveform evidence.

**Simulation-only educational project.** This is not a verified or certified mains-voltage design and must not be used as construction or installation guidance. Obtain permission to share collaborative work.
