# GigShield: AI-Powered Parametric Income Protection for Food Delivery Workers

## Problem Statement
Food delivery workers on platforms like Swiggy and Zomato lose income when external disruptions such as heavy rain, floods, severe pollution, curfews, local strikes, or sudden zone closures reduce their ability to work. Traditional insurance does not protect these workers from short-term wage loss.

GigShield is an AI-enabled parametric insurance platform built specifically for **food delivery partners**. It predicts weekly risk, offers **weekly-priced income protection**, automatically detects covered disruptions, initiates claims with minimal user effort, validates authenticity through fraud intelligence, and enables **instant lost-income payout processing**.

> **Important Scope**  
> This platform covers **loss of income only**. It does **not** cover health, life, accidents, or vehicle repair.

---

## Why GigShield is Different
Most solutions stop at “bad weather happened, so claim payout triggered.”

GigShield goes further.

We do not only detect a disruption. We determine whether that disruption is likely to cause **real earning interruption** for a specific worker in a specific micro-zone during a specific earning window.

Our core innovation is a **worker-specific income interruption engine** that combines:
- hyperlocal disruption intelligence,
- persona-based weekly risk scoring,
- proof-of-work style fraud validation,
- and automated trigger-to-payout orchestration.

This makes the platform smarter, fairer, and more practical for gig workers.

---

# Deliverable Coverage

## Our solution demonstrates:
- **Optimized onboarding** for the food delivery persona
- **Risk profiling using AI/ML**
- **Policy creation with weekly pricing**
- **Claim triggering through parametric loss-of-income events**
- **Payout processing through appropriate channels**
- **Analytics dashboard with worker and insurer insights**

---

# Chosen Persona
## Food Delivery Worker
We focus on platform-based workers delivering food in urban areas.

### Key characteristics of this persona
- highly dependent on daily/weekly cash flow,
- mostly active during lunch and dinner peaks,
- highly exposed to weather and access disruptions,
- works in hyperlocal zones where conditions vary sharply,
- may lose income even when physically safe if deliveries halt.

---

# System Overview
GigShield is built as a real-time **Signal Fusion + Decision + Payout** platform.

It continuously ingests weather, traffic, and platform-side activity signals, converts them into worker-specific disruption context, predicts income-loss risk, monitors trigger thresholds, validates claims through an AI fraud layer, and processes instant payouts for eligible events.

---

# Core Features

## 1. AI-Powered Risk Assessment
### Goal
Predict the probability that a food delivery worker will lose income in the coming week and calculate an appropriate **weekly premium**.

### Key Idea
We use an **Earning Interruption Risk Score** instead of just a weather score.

### Inputs
- worker onboarding profile,
- primary delivery micro-zones,
- preferred shift windows,
- historical earnings pattern,
- local disruption history,
- weather forecast,
- pollution forecast,
- traffic friction score,
- closure / strike indicators.

### AI/ML Logic
We compute a worker-specific **Weekly Risk Twin** using:
- hazard severity score,
- work-pattern dependency score,
- micro-zone fragility score,
- continuity/resilience score.

### Output
- weekly risk level: Low / Medium / High
- expected income-loss probability
- dynamic weekly premium recommendation

### Weekly Premium Formula
`Weekly Premium = Base Premium + Zone Risk Adjustment + Shift Vulnerability Adjustment + Forecasted Disruption Adjustment - Safe Behavior Discount`

This ensures pricing is:
- simple,
- explainable,
- weekly,
- persona-specific.

---

## 2. Intelligent Fraud Detection
### Goal
Prevent false claims, spoofed location claims, and repeated or duplicate payout abuse.

### Key Idea
A valid payout should not depend only on “bad weather happened.”  
It should depend on whether the worker was **authentically in an earning situation** when the disruption occurred.

### Fraud Modules

#### A. Behavioral Claim Fingerprint
Learns the worker’s normal pattern:
- usual shift timing,
- normal work zones,
- route rhythm,
- activity consistency,
- expected earning windows.

Then detects anomalies in claims using:
- Isolation Forest,
- anomaly scoring,
- profile deviation checks.

#### B. Location & Activity Validation
Instead of trusting raw GPS alone, we infer authenticity using:
- location continuity,
- geohash transitions,
- route realism,
- timing consistency,
- platform activity overlap,
- disruption-zone overlap.

This reduces GPS spoofing and fake location claims.

#### C. Duplicate Claim Prevention via Claim Graph
We model claims as a graph of:
- worker,
- device,
- zone,
- event,
- time window,
- payout destination.

This helps detect:
- duplicate claims for the same event,
- repeated abuse patterns,
- suspiciously similar claim clusters,
- collusive fraud rings.

### Output
Each claim gets:
- anomaly score,
- location authenticity score,
- duplicate/collusion score,
- final fraud confidence score,
- approval / hold / reject decision.

---

## 3. Parametric Automation
### Goal
Detect valid loss-of-income events in real time, automatically initiate claims, and process payouts instantly.

### Key Idea
We do not use a simple “weather alert = payout” design.  
We use a **composite parametric trigger**.

A claim is auto-initiated only when all of the following align:
1. a real external disruption exists,
2. the worker is likely in an earning window,
3. the disruption is severe enough to interrupt income,
4. fraud confidence remains acceptable.

### Trigger Pipeline

#### Stage 1: Watch Mode
The platform monitors rising risk:
- heavy rain developing,
- AQI worsening,
- mobility slowdown,
- local strike / closure signal,
- route inaccessibility increase.

At this stage, the system:
- identifies potentially affected workers,
- precomputes expected payout exposure,
- prepares evidence packets.

#### Stage 2: Fire Mode
The trigger is activated when thresholds are crossed.

Examples:
- rainfall intensity crosses threshold for a sustained duration,
- AQI crosses unsafe threshold during active delivery hours,
- zone closure/curfew is validated,
- mobility/accessibility drops below delivery feasibility threshold.

Then the system:
- auto-creates the claim,
- runs fraud validation,
- calculates lost-income payout,
- initiates payout.

### Why This is Strong
This makes the system proactive, explainable, and aligned with real worker income loss rather than generic weather alerts.

---

## 4. Integration Capabilities
### Goal
Build a real-time operational platform, not just a static demo.

### Our Integration Design: Signal Fusion Fabric
GigShield uses a unified **Signal Fusion Fabric** that combines:

#### Weather APIs
Used for:
- rainfall intensity,
- heat severity,
- flood likelihood,
- AQI / pollution severity,
- short-term forecasts.

#### Traffic / Mobility Data
Used for:
- route slowdown,
- zone accessibility,
- mobility friction,
- delivery feasibility.

#### Platform APIs (Simulated)
Used for:
- worker active status,
- shift window,
- micro-zone assignment,
- order opportunity trends,
- average earnings per hour,
- order availability drop.

#### Payment Systems (Sandbox / Mock)
Used for:
- payout initiation,
- payout status updates,
- payment confirmation,
- audit trail.

### Why this matters
The integration layer does not just fetch data.  
It converts raw signals into a **worker-specific disruption context** that powers:
- risk pricing,
- fraud validation,
- trigger monitoring,
- automatic claims,
- instant payouts.

---

# System Architecture

```text
                        +-----------------------------+
                        |      External Data APIs     |
                        |-----------------------------|
                        | Weather | Traffic | AQI     |
                        | Curfew/Strike | Closures    |
                        +-------------+---------------+
                                      |
                                      v
+-------------------+      +-----------------------------+      +----------------------+
| Worker Onboarding | ---> |     Signal Fusion Fabric    | ---> |  Event/Feature Store |
|-------------------|      |-----------------------------|      |----------------------|
| Persona profile   |      | Normalize + enrich signals  |      | Risk features        |
| Work zones        |      | Geohash mapping             |      | Worker history       |
| Shift windows     |      | Zone-level context engine   |      | Trigger history      |
| Earnings pattern  |      | Delivery feasibility score  |      | Claim evidence       |
+-------------------+      +-----------------------------+      +----------+-----------+
                                                                                 |
                                                                                 v
                                              +--------------------------------------------------+
                                              |             Intelligence Layer                    |
                                              |--------------------------------------------------|
                                              | 1. Weekly Risk Twin                             |
                                              | 2. Fraud Engine                                 |
                                              | 3. Parametric Trigger Orchestrator              |
                                              +----------------------+---------------------------+
                                                                     |
                           +-----------------------------------------+--------------------------------------+
                           |                                                                                |
                           v                                                                                v
             +-------------------------------+                                          +----------------------------------+
             | Policy & Pricing Engine       |                                          | Claim & Payout Engine            |
             |-------------------------------|                                          |----------------------------------|
             | Weekly premium calculation    |                                          | Auto claim initiation            |
             | Coverage creation             |                                          | Fraud confidence check           |
             | Coverage window management    |                                          | Lost-income payout calculation   |
             +-------------------------------+                                          | Payment sandbox / mock payout    |
                                                                                       +----------------+-----------------+
                                                                                                        |
                                                                                                        v
                                                                                     +----------------------------------+
                                                                                     | Analytics Dashboard              |
                                                                                     |----------------------------------|
                                                                                     | Worker view                      |
                                                                                     | Admin / insurer view            |
                                                                                     | Claims, triggers, payouts       |
                                                                                     | Risk, fraud, zone analytics     |
                                                                                     +----------------------------------+


```
## Workflow

### Step 1: Optimized Onboarding
The worker signs up through a low-friction onboarding flow and provides:

- delivery persona type
- preferred city / micro-zones
- typical work hours
- average weekly earnings band
- platform association
- preferred payout method

The system uses this information to create a **Worker Risk Twin**.

---

### Step 2: Weekly Risk Profiling
The AI risk engine evaluates:

- next-week weather and pollution risk
- local disruption sensitivity
- shift-window vulnerability
- zone fragility
- historical earning exposure

It generates:

- weekly risk score
- expected income-loss probability
- recommended weekly premium

---

### Step 3: Weekly Policy Creation
The worker receives a simple weekly protection plan containing:

- active coverage week
- covered disruption types
- payout logic
- premium amount
- insured earning band

This keeps the policy aligned with gig workers’ weekly earning cycle.

---

### Step 4: Real-Time Trigger Monitoring
The platform continuously monitors:

- weather severity
- traffic / mobility degradation
- pollution spikes
- zone closure / strike signals
- platform activity patterns

This creates a live **Zone Health Score** and worker-specific disruption exposure.

---

### Step 5: Automatic Claim Initiation
When a composite parametric threshold is crossed:

- the affected worker is matched to the disruption zone
- the earning window overlap is verified
- the claim is auto-initiated
- an evidence packet is generated

The worker does not need to fill a long manual claim form.

---

### Step 6: Fraud Validation
Before payout, the AI fraud engine checks:

- claim anomaly score
- location authenticity
- activity consistency
- duplicate event abuse
- collusive or repeated patterns

The system then marks the claim as:

- approved
- soft review
- rejected

---

### Step 7: Instant Lost-Income Payout
If approved:

- expected lost income is estimated
- payout amount is computed
- the payout is sent through a sandbox / mock payment rail
- transaction and status are logged

---

### Step 8: Analytics Dashboard
The system updates both worker and admin dashboards in real time.

#### Worker Dashboard Shows
- active weekly coverage
- premium paid
- earnings protected
- triggered claims
- payout history

#### Admin Dashboard Shows
- active policies
- zone-level risk map
- trigger counts
- fraud alerts
- payout totals
- projected next-week claim pressure
- loss ratio and disruption analytics

---

## Tech Stack

### Frontend
- **React.js** – responsive web interface for worker onboarding, policy view, claim status, and dashboards
- **Tailwind CSS** – fast and clean UI styling
- **Recharts / Chart.js** – analytics dashboard visualizations
- **Leaflet / Mapbox (optional)** – micro-zone and disruption map visualization

### Backend
- **FastAPI (Python)** – core backend APIs for onboarding, pricing, claims, fraud scoring, and trigger orchestration
- **Node.js / Express (optional alternative)** – for mock platform APIs or integration simulation
- **REST APIs** – communication between frontend, backend, and external integrations

### Database & Storage
- **PostgreSQL** – primary relational database for workers, policies, claims, payouts, and disruption events
- **Redis** – caching live trigger states and fast event lookups
- **MongoDB / JSON store (optional)** – storing raw event streams and evidence packets
- **AWS S3 / Cloudinary / local object storage (optional)** – storing screenshots, evidence logs, and exported reports

### AI / ML Stack
- **Python**
- **scikit-learn** – risk scoring and anomaly detection models
- **Pandas / NumPy** – data preprocessing and feature engineering
- **XGBoost / LightGBM (optional)** – predictive weekly risk modeling
- **Isolation Forest** – fraudulent claim anomaly detection
- **Rule Engine + ML hybrid scoring** – trigger confidence, fraud confidence, and payout decisioning

### Geospatial / Risk Modeling
- **Geohash-based zone mapping** – mapping workers to micro-zones
- **GeoPandas / Shapely (optional)** – geospatial reasoning for disruption overlap
- **Custom Zone Health Score** – combines weather, traffic, pollution, and closure signals into one live disruption score

### Integrations
- **Weather APIs** – OpenWeather / WeatherAPI / mock weather feed
- **Traffic Data** – mock congestion API / route slowdown simulator
- **Platform APIs (Simulated)** – mock Swiggy/Zomato-style APIs for worker activity, shift windows, and order trends
- **Payment Systems** – Razorpay Test Mode / Stripe Sandbox / mock UPI payout simulator

### DevOps / Deployment
- **GitHub** – version control and collaboration
- **Render / Railway / Vercel / Netlify** – simple deployment options for demo
- **Docker (optional)** – containerized backend and services
- **Postman** – testing API endpoints
- **GitHub Actions (optional)** – CI/CD for automated testing and deployment

---


## AI/ML Components

### 1. Weekly Risk Twin
Predicts next-week income interruption risk for each worker.

#### Features
- weather forecast severity
- AQI forecast
- traffic friction score
- worker shift dependency
- historical zone disruption
- average earnings by slot
- zone recovery behavior

#### Output
- risk score
- premium band
- expected payout exposure

---

### 2. Fraud Engine
Combines:

- anomaly detection
- activity validation
- location authenticity
- graph-based duplicate prevention

#### Techniques
- Isolation Forest for claim anomaly scoring
- geohash-based movement checks
- route continuity validation
- graph-based duplicate claim detection

---

### 3. Trigger Orchestrator
Evaluates whether a disruption should initiate a claim.

#### Trigger Formula
`Trigger Confidence = Disruption Severity + Worker Exposure + Earning Window Overlap + Delivery Feasibility Drop - Fraud Risk`

#### Action Policy
- **High confidence** → auto claim + payout
- **Medium confidence** → auto claim + hold for soft review
- **Low confidence** → no payout / additional validation

---

## Parametric Events Covered

GigShield can support multiple disruption types, adapted to the food delivery persona.

### Example Covered Triggers
- heavy rain causing halted deliveries
- localized flood / waterlogging
- severe pollution causing unsafe outdoor work
- curfew / local closure restricting access
- strikes or zone shutdowns blocking pickup / drop routes

These triggers are designed for **income-loss events only**.

---

## Dashboard Metrics

### Worker Metrics
- active weekly coverage
- premium for current week
- total earnings protected
- number of claims auto-initiated
- payout status
- recent disruption alerts

### Admin / Insurer Metrics
- policies active by zone
- weekly premium collection
- claims triggered by event type
- average payout amount
- approval vs fraud hold ratio
- high-risk zones
- expected claim pressure for next week
- loss ratio

---



GigShield is not just an insurance demo. It is a worker-centric protection system purpose-built for India’s gig economy.

It solves the challenge in a way that is:

- persona-specific
- AI-driven
- weekly-priced
- parametrically automated
- fraud-aware
- integration-ready
- practically demoable

Most importantly, it protects what matters most to gig workers: **their weekly income continuity**.
