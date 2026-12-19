# Intelligent ICU Platform (I2CU-ADAPT)

An AI-monitored ICU, from the bedside to the clinician's screen. Recording carts at the bedside capture video, depth, sound, light and movement. AI models run on the cart, and EHR-based models predict acuity and delirium. Clinicians see it all on one set of dashboards, where study physicians also review the predictions each day.

Built at the iHeal Lab, University of Florida, for the I2CU-ADAPT study. This repository is the overview; the code is in the five repositories below.

**[Live demo](https://subhashnerella.github.io/i2cu-clinician-ui/)**: the clinician dashboards with one synthetic patient, no sign-in needed.

**[Video tour](https://www.subhashnerella.com/projects/I2CU/demo.mp4)**: 90 seconds, captioned, no sound.

![Patient overview with the physicians' daily review](docs/screenshots/overview.png)

## Architecture

```mermaid
flowchart LR
  subgraph cart["ICU bedside cart · Windows"]
    devices["RGB + depth cameras<br/>Thunderboard (BLE)<br/>ActiGraph"] --> rec["Recording service<br/>on-device AI (ONNX)"]
  end
  rec -- "AI results, encrypted patient records" --> mongo[("MongoDB")]
  rec <-- "commands, live previews" --> mq["RabbitMQ"]
  mq <--> mon["Fleet monitoring<br/>dashboard"]
  ehr[("Daily EHR<br/>extracts")] --> pipe["Prediction pipeline<br/>acuity + delirium"]
  pipe -- "predictions" --> ds["Data service<br/>FastAPI"]
  mongo --> ds
  ds --> ui["Clinician dashboards<br/>Next.js"]
  sso["University SSO<br/>(Shibboleth)"] --> ui
```

| Repository | What it is | Stack |
| --- | --- | --- |
| [RealTimeSystem_I2CU-ADAPT](https://github.com/subhashnerella/RealTimeSystem_I2CU-ADAPT) | Bedside recording carts with on-device AI | Python, FastAPI, ONNX Runtime, Electron, React |
| [RealTimeSystemMonitoring_I2CU-ADAPT](https://github.com/subhashnerella/RealTimeSystemMonitoring_I2CU-ADAPT) | Fleet dashboard: cart health, live previews, remote commands | FastAPI, React, RabbitMQ, Docker |
| [i2cu-prediction-pipeline](https://github.com/subhashnerella/i2cu-prediction-pipeline) | Daily EHR → acuity (APRICOT-M) and delirium predictions | PyTorch, Captum, pandas, Docker |
| [i2cu-data-service](https://github.com/subhashnerella/i2cu-data-service) | The API behind the dashboards: pain scoring, time series, audit log, daily review | FastAPI, MongoDB, pytest |
| [i2cu-clinician-ui](https://github.com/subhashnerella/i2cu-clinician-ui) | Clinician dashboards and the physicians' daily review | Next.js, TypeScript, Tailwind |

## My role

I built the data and prediction side of the platform and most of its clinician-facing software, and took it into production in the hospital:

- **Data service and prediction pipeline.** I designed and wrote both on my own.
- **Clinician dashboards.** I was the main developer.
- **Bedside recording carts.** The lab's software team started them; I led their production releases.
- **Fleet dashboard.** A colleague built it; I secured it and made it deployable.

Each repository's README lists what I did there.

**Highlights**

- **Privacy by design.**
  - The carts keep nothing once the AI results are safely stored.
  - Patient records are encrypted on the cart and in transit.
  - Every view of patient data is audit-logged. If the audit entry can't be written, no data is served.
- **Clinical safety rules as tested pure functions.** Patient attribution, pain scoring, enrollment scope and delirium display rules are all unit-tested.
- **Predictions that stay honest.** The last 7 days are re-scored as late EHR data arrives, with point-in-time cutoffs. Every revision is kept, and the dashboard marks revised predictions.
- **A model bug caught in production.** Inference had been running with dropout active.
- **Efficient dashboards.** A 114-day environmental series is served as **24 KB instead of 208 MB**, verified exact against the raw readings.

## Screenshots

| Acuity | Pain |
| --- | --- |
| ![Acuity](docs/screenshots/acuity.png) | ![Pain](docs/screenshots/pain.png) |

| Nightly disruptions | Bedside cart app |
| --- | --- |
| ![Nightly disruptions](docs/screenshots/disruptions.png) | ![Cart app](docs/screenshots/cart-app.png) |

All dashboard screenshots show the synthetic demo patient. No real patient data appears anywhere in these repositories.

## Run it locally

One command builds the data service and the dashboards from GitHub, starts MongoDB, seeds the synthetic patient and puts nginx in front:

```bash
cd demo
docker compose up --build
# open http://localhost:8080
```

## Engineering notes

- [From 208 MB to 24 KB: rolling up ICU sensor data inside MongoDB](notes/01-mongodb-rollups.md)
- [Fail-closed audit logging for clinical dashboards](notes/02-fail-closed-audit-log.md)
- [Edge AI on ICU carts when the hospital says "keep nothing"](notes/03-edge-ai-keep-nothing.md)
- [Re-scoring clinical predictions without leaking the future](notes/04-rescoring-predictions.md)

## Related publications

To cite the platform, use: iHeal Lab, University of Florida, *I2CU-ADAPT: Intelligent ICU platform*, https://github.com/subhashnerella/intelligent-icu-platform. For the models, cite the papers below.

- Contreras M, …, Nerella S, et al. [Real-time prediction of intensive care unit patient acuity and therapy requirements using state-space modelling](https://doi.org/10.1038/s41467-025-62121-1). *Nature Communications*, 2025. The acuity model (APRICOT-M) used here.
- Contreras M, …, Nerella S, et al. [A large language model for delirium prediction in the intensive care unit using structured electronic health records](https://doi.org/10.1038/s41598-025-22634-7). *Scientific Reports*, 2025.
- Nerella S, et al. [Transformers and large language models in healthcare: a review](https://doi.org/10.1016/j.artmed.2024.102900). *Artificial Intelligence in Medicine*, 2024.

---

© 2025–2026 iHeal Lab, University of Florida. All rights reserved. Published as a portfolio of my work; no license is granted for reuse.
