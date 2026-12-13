<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.webp">
  <img src="assets/banner-light.webp" alt="WAYU: aeration that checks the water answered. Forecast-driven blower control for small wastewater plants, with a 3D-printed home for the bacteria inside." width="100%">
</picture>

<br><br>

![Research prototype](https://img.shields.io/badge/research%20prototype-not%20deployed-12958f)
![Tests](https://img.shields.io/badge/tests-451%20passing-12958f)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?logo=mqtt&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white)
![React](https://img.shields.io/badge/React-18-20232a?logo=react)

[**The idea**](#the-idea) · [**How it works**](#how-it-works) · [**Console**](#console) · [**WAYU Nest**](#wayu-nest) · [**Architecture**](#architecture) · [**Results**](#results) · [**Limits**](#limits)

</div>

> [!IMPORTANT]
> **Real:** the control loop, the oxygen forecast, command verification, the web console, the node firmware and the 3D-printable carrier files.
>
> **Simulated:** every tank reading on this page. WAYU has not treated any wastewater, and no energy saving has been measured. The bench hardware was damaged in transit and is being rebuilt.

## The idea

Bacteria clean wastewater, and they need oxygen to do it. Blowing that air takes a large share of a plant's electricity, and small plants often run the blower on a timer whether the water needs it or not.

WAYU (วายุ, Thai for "wind") works out how much oxygen the tank is using, runs the blower to match, and then checks that the water responded.

The check matters because a broken blower can look healthy. In all three cases below the relay closed and the motor drew the same current. Only the water shows the difference.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/chart-verify-dark.png">
  <img src="assets/chart-verify-light.png" alt="Three simulated tanks after the same blower command, each drawing 0.42 A. With a healthy blower oxygen rises and the command is verified. With a seized blower oxygen keeps falling and the command fails. With a noisy probe the result is inconclusive." width="100%">
</picture>

A noisy probe gets its own answer, **inconclusive**, so nobody is sent to repair a blower that works.

## How it works

### 1. Read the tank with physics

The forecast comes from the oxygen mass balance, not a trained model:

$$\frac{dC}{dt} = k_La \cdot u \cdot (C_s - C) - OUR$$

| Symbol | Meaning |
|---|---|
| $C$, $C_s$ | Dissolved oxygen (DO) now, and the most the water can hold at this temperature |
| $u$ | Blower off or on, 0 or 1 |
| $k_La$ | How well the blower moves oxygen into the water. It falls as the diffuser clogs |
| $OUR$ | How fast the bacteria use oxygen. It rises as they grow |

When the blower is off, the slope of DO gives $OUR$. When it is on, the same equation gives $k_La$. Both numbers mean something to an operator, so the console can explain each decision in plain words.

<details>
<summary><b>Why two small estimators instead of one joint fit</b></summary>
<br>

The usual choice is recursive least squares on both unknowns together. It was tried first and it drifted. The $k_La$ term is zero whenever the blower is off, so a forgetting factor keeps growing the uncertainty during every rest period. This is known as covariance windup.

Splitting the problem removes it. Each estimator updates only from data that tells it something:

- **OUR** is an exponentially weighted mean, taken while the blower rests.
- **kLa** is a weighted least-squares slope, taken while the blower runs. Averaging the raw ratio instead returned 0.244 on a simulated tank whose true value was 0.090.
- Readings taken just after a switch are dropped until the probe has caught up, which takes three of its time constants.

</details>

### 2. Act before the limit, not after

| Strategy | When it starts the blower |
|---|---|
| Timer | On schedule, whatever the water is doing |
| Threshold | After DO has dropped below 3 mg/L |
| **Forecast** | When DO is predicted to reach 3 mg/L within 5 minutes |
| Manual | When the operator says so |

If the forecast has not settled, WAYU falls back to the threshold rule. If the readings or the link cannot be trusted, a simple safe rule takes over.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/chart-control-dark.png">
  <img src="assets/chart-control-light.png" alt="Twelve simulated hours under three strategies. The timer runs the blower 44.4% of the time and stays above the target. The threshold runs it 14.2% of the time. The WAYU forecast runs it 12.2% of the time in many short bursts and stays in the target band." width="100%">
</picture>

Most of the gain over a timer comes from measuring DO at all. The forecast adds a smaller step and keeps DO from dipping below 3 mg/L, but it switches the blower too often for a real motor. That is the next thing to fix.

### 3. Follow every command until the water responds

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Recommended
  Recommended --> Approved
  Approved --> Sent
  Sent --> Acked: device replied
  Acked --> Relay_confirmed: current flows
  Relay_confirmed --> Verified: DO rose
  Relay_confirmed --> Failed: DO did not rise
  Verified --> Audited
  Audited --> [*]
  Failed --> [*]
```

Every step has a deadline and is written to an audit record. Commands can also be rejected, expire, time out, be replaced or be cancelled, which the diagram leaves out.

### 4. Label where every number came from

Each reading carries one of five labels: `measured`, `simulated`, `predicted`, `projected` or `estimated`. The API rejects a reading without one, and the console draws its badge from that field.

## Console

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/web-overview-dark.webp">
  <img src="assets/web-overview-light.webp" alt="Console overview: three tanks with DO readings marked SIM, and a warning that three commands were acknowledged but not confirmed in the water" width="100%">
</picture>

| Forecast and reasons | All sites |
|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/web-tank-dark.webp"><img src="assets/web-tank-light.webp" alt="Tank detail with the last 90 minutes of DO and a 15-minute forecast range"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="assets/web-fleet-dark.webp"><img src="assets/web-fleet-light.webp" alt="Fleet view with one built rig and candidate provinces on a map of Thailand"></picture> |
| DO for the last 90 minutes, the next 15, and how past forecasts scored | One rig built. The other map pins are from a design study, and none is installed |

## WAYU Nest

<div align="center">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/nest.png">
  <img src="assets/nest-turn.webp" alt="The WAYU Nest turning slowly: a teal gyroid lattice with four bumper bars" width="340">
</picture>
</div>

A 16 mm carrier that moves around the tank with the air and gives bacteria a surface to live on. The shape is a gyroid, a surface that curves in every direction and leaves open channels for water.

The geometry is code, so every design can be measured before it is printed. WAYU generated 288 designs and checked each one for wall thickness, channel width, density, trapped resin and more. Sixteen passed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/chart-carriers-dark.png">
  <img src="assets/chart-carriers-light.png" alt="Scatter plot of 288 computed carrier designs, surface per volume against density. Sixteen pass every check, all below a density of 1.03 and above 800 square metres per cubic metre." width="100%">
</picture>

| Property | WAYU Nest (F3) | K1 reference model |
|---|---|---|
| Protected surface | 771 m²/m³ | 764 m²/m³ |
| Share of surface at least 1.5 mm deep | **0.46** | 0.12 |
| Narrowest channel | 2.62 mm | 3.11 mm |

The protected surface is about the same as K1, a common commercial carrier. The difference is depth: more of it sits where collisions cannot scrape the bacteria off. The K1 column is our own model built from published dimensions, not a scan of the real part.

## Architecture

```mermaid
flowchart LR
  subgraph FIELD["At the tank"]
    TANK["Tank<br/>simulated today"] --> NODE["WAYU Node<br/>ESP32"]
    NODE --> BLOW["Blower"] --> TANK
  end
  subgraph CORE["WAYU Core, on site"]
    ING["Ingest"] --> DB[("PostgreSQL")]
    DB --> CHECK["Probe check"] --> EST["Mass balance<br/>and forecast"] --> CTRL["Controller"]
    CTRL --> VER{"Did DO<br/>respond?"}
    DB --> VER
    VER --> DB
    DB --> API["FastAPI"]
  end
  NODE -- "MQTT readings" --> ING
  CTRL -- "MQTT command" --> NODE
  API --> WEB["Web console"]
```

Everything is designed to run on a small computer at the plant, without the internet.

## Results

Software tests and simulation only. None of them is a treatment or energy result.

| Result | Number | Read it with |
|---|---|---|
| Automated tests | 451 of 451 pass | Run on 14 December 2026 |
| Simulated power cuts | 5 of 5 recovered in 4 s, no data lost | Containers were killed while the computer stayed on |
| Continuous run | 19 hours | 72 were planned, and there is a gap in the record near the end |
| Blower on-time | 12.2% forecast, 14.2% threshold, 44.4% timer | Simulated: 7 days, 5 seeds, first day left out. The controller and the tank share the same physics |
| Carrier designs | 16 of 288 pass every check | Measured on 3D files, not in water |

## Limits

- No tank with real wastewater has been run, so treatment quality and energy use are not measured.
- In simulation the forecast controller switches the blower about 323 times a day. A real motor needs longer minimum on and off times, or a variable-speed drive.
- The carrier is calculated to be slightly denser than water, so it needs airflow to keep moving. How much is not measured.
- Growth of bacteria on the carrier, its durability and the safety of its resin have not been tested.

**Next:** rebuild the node, then compare two tanks side by side with a real power meter.

## Team

A team project at King Mongkut's University of Technology Thonburi (KMUTT). It was developed under the name **OASIS** before becoming WAYU.

## Image credits

Screenshots are from the demo running in December 2026 on simulated tanks. Carrier images are computer renders of the print file. Charts are drawn from the project's own code and result files.

## License

All rights reserved. This page is a showcase: the source code, firmware and print files are not public.
