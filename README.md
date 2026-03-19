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
- hyperlocal disruption intelligence
- persona-based weekly risk scoring
- proof-of-work style fraud validation
- automated trigger-to-payout orchestration

This makes the platform smarter, fairer, and more practical for gig workers.

---

## Deliverable Coverage

### Our solution demonstrates:
- **Optimized onboarding** for the food delivery persona
- **Risk profiling using AI/ML**
- **Policy creation with weekly pricing**
- **Claim triggering through parametric loss-of-income events**
- **Payout processing through appropriate channels**
- **Analytics dashboard with worker and insurer insights**

---

## Chosen Persona

### Food Delivery Worker
We focus on platform-based workers delivering food in urban areas.

#### Key characteristics of this persona
- highly dependent on daily/weekly cash flow
- mostly active during lunch and dinner peaks
- highly exposed to weather and access disruptions
- works in hyperlocal zones where conditions vary sharply
- may lose income even when physically safe if deliveries halt

---

## System Overview
GigShield is built as a real-time **Signal Fusion + Decision + Payout** platform.

It continuously ingests weather, traffic, and platform-side activity signals, converts them into worker-specific disruption context, predicts income-loss risk, monitors trigger thresholds, validates claims through an AI fraud layer, and processes instant payouts for eligible events.

---

## Core Features

## 1. AI-Powered Risk Assessment

### Goal
Predict the probability that a food delivery worker will lose income in the coming week and calculate an appropriate **weekly premium**.

### Key Idea
We use an **Earning Interruption Risk Score** instead of just a weather score.

### Inputs
- worker onboarding profile
- primary delivery micro-zones
- preferred shift windows
- historical earnings pattern
- local disruption history
- weather forecast
- pollution forecast
- traffic friction score
- closure / strike indicators

### Weekly Risk Twin Computation
We compute a worker-specific **Weekly Risk Twin** using:

- **hazard severity score** - how risky the environment is next week
- **work-pattern dependency score** - how dependent the worker is on specific risky hours/zones
- **micro-zone fragility score**
  - how often severe weather actually stops deliveries
  - how fast the zone recovers after disruption
  - whether alternate roads/markets remain active
  - whether delivery activity shifts to nearby zones
- **continuity/resilience score** - how likely the worker can still continue working despite disruption

### Weekly Premium Logic
- **Base Premium** = fixed minimum weekly amount
- **Zone Risk Adjustment** = flood/closure/strike prone area
- **Shift Vulnerability Adjustment** = peak-hour dependence
- **Disruption Forecast Adjustment** = next-week hazard prediction
- **Safe Behavior Discount** = stable zone history / lower exposure / flexible route behavior

### Output
- weekly risk level: Low / Medium / High
- expected income-loss probability
- dynamic weekly premium recommendation

### Weekly Premium Formula
`Weekly Premium = Base Premium + Zone Risk Adjustment + Shift Vulnerability Adjustment + Forecasted Disruption Adjustment - Safe Behavior Discount`

This ensures pricing is:
- simple
- explainable
- weekly
- persona-specific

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
- usual shift timing
- normal work zones
- route rhythm
- activity consistency
- expected earning windows

Then detects anomalies in claims using:
- Isolation Forest
- anomaly scoring
- profile deviation checks

#### B. Location & Activity Validation
Instead of trusting raw GPS alone, we infer authenticity using:

- **location continuity** - consistency of worker movement pattern
- **geohash transitions** - smooth movement across nearby mapped zones
- **route realism** - path matches realistic delivery travel
- **timing consistency** - movement timing matches normal work behavior
- **platform activity overlap** - app activity aligns with movement data
- **disruption-zone overlap** - worker presence matches actual disruption areas

This reduces GPS spoofing and fake location claims.

#### C. Duplicate Claim Prevention via Claim Graph
To prevent repeated and collusive fraud, GigShield models every claim as part of a **Claim Graph** instead of checking claims one by one in isolation.

In this graph:

- each **worker** is a node
- each **device** used to file a claim is a node
- each **delivery zone / micro-zone** is a node
- each **disruption event** is a node
- each **time window** is a node
- each **payout destination** (bank account / wallet / UPI ID) is a node
- each **claim** connects these entities together

This allows the system to see the hidden relationships behind claims.

#### How it works
Whenever a new claim is created, the system links it to:
- the worker who submitted it
- the device from which it was submitted
- the zone in which the disruption was claimed
- the event type being claimed (rain, flood, strike, pollution, etc.)
- the claimed time window
- the payout destination chosen for money transfer

The system also asks:
- Has this worker already claimed for the same event?
- Have multiple claims been filed from the same device?
- Are different workers claiming to different accounts but showing the same suspicious event pattern?
- Are multiple claims tied to one payout destination?
- Is the same disruption window being exploited repeatedly across linked entities?

#### Example
Suppose three different claims are submitted:
- by different worker accounts
- from the same device
- for the same flood event
- in the same micro-zone
- during the same time window
- with payouts going to the same bank account or wallet

Individually, each claim may look normal.

But in the Claim Graph, all of them become strongly connected through:
- shared device
- shared event
- shared location
- shared time window
- shared payout destination

This creates a suspicious cluster, which strongly suggests:
- duplicate claim abuse
- fake multi-account usage
- collusive fraud

#### Fraud patterns the graph can detect
The graph helps identify:

- **Exact duplicate claims**  
  the same worker filing multiple claims for the same event and same time window

- **Near-duplicate claims**  
  slightly modified claims that still map to the same disruption, same zone, and same payout pattern

- **Device-sharing fraud**  
  multiple worker accounts submitting claims from one device

- **Payout destination reuse**  
  many claims routing money to the same wallet, bank account, or UPI ID

- **Collusive claim clusters**  
  groups of linked accounts repeatedly filing suspiciously similar claims around the same events

The Claim Graph is stronger because it can detect patterns that are not obvious in a single row of data, such as:
- many workers linked through one device
- many devices linked to one payout account
- repeated claims around the same disruption event across a suspiciously connected cluster

#### Output of the graph check
When a new claim enters the system, the Claim Graph generates:
- a **duplicate risk score**
- a **collusion risk score**
- a **link strength score** showing how closely the claim is connected to previously suspicious claims

Each claim gets:
- anomaly score
- location authenticity score
- duplicate/collusion score
- final fraud confidence score

These scores are then sent to the Fraud Engine, which uses them along with anomaly detection and location validation to decide whether the claim should be:
- approved
- held for review
- rejected

---

## 3. Parametric Automation

### Goal
Detect valid loss-of-income events in real time, automatically initiate claims, and process payouts instantly.

### Key Idea
We do not use a simple “weather alert = payout” design.  
We use a **composite parametric trigger**.

A claim is auto-initiated only when all of the following align:
1. a real external disruption exists
2. the worker is likely in an earning window
3. the disruption is severe enough to interrupt income
4. fraud confidence remains acceptable

### Trigger Pipeline

#### Stage 1: Watch Mode
The platform monitors rising risk:
- heavy rain developing
- AQI worsening
- mobility slowdown
- local strike / closure signal
- route inaccessibility increase

At this stage, the system:
- identifies potentially affected workers
- precomputes expected payout exposure
- prepares evidence packets

#### Stage 2: Fire Mode
The trigger is activated when thresholds are crossed.

Examples:
- rainfall intensity crosses threshold for a sustained duration
- AQI crosses unsafe threshold during active delivery hours
- zone closure/curfew is validated
- mobility/accessibility drops below delivery feasibility threshold

Then the system:
- auto-creates the claim
- runs fraud validation
- calculates lost-income payout
- initiates payout

This makes the system proactive, explainable, and aligned with real worker income loss rather than generic weather alerts.

---

## 4. Integration Capabilities

### Goal
Build a real-time operational platform, not just a static demo.

### Our Integration Design: Signal Fusion Fabric
GigShield uses a unified **Signal Fusion Fabric** that combines:

#### Weather APIs
Used to monitor environmental conditions that can directly reduce delivery activity or make outdoor work unsafe.

These APIs help us detect:
- rainfall intensity
- heat severity
- flood likelihood
- AQI / pollution severity
- short-term weather forecasts
- severe weather alerts

This data is converted into a **disruption severity signal**, which is used in:
- weekly risk profiling
- dynamic premium calculation
- real-time parametric trigger monitoring

For example, heavy rain in a flood-prone delivery micro-zone during peak dinner hours can strongly indicate a likely loss of income for food delivery workers.

#### Traffic / Mobility Data
Used to understand whether deliveries are still practically possible, even if the worker is active.

These signals help us estimate:
- route slowdown
- zone accessibility
- mobility friction
- delivery feasibility
- road blockage or congestion spikes
- access restrictions near pickup / drop areas

This is important because bad weather alone does not always lead to wage loss.  
Income loss becomes much more likely when weather is combined with severe mobility disruption.

For example:
- heavy rain + severe congestion
- political rally + barricaded roads
- curfew + restricted movement
- strike + inaccessible pickup zones

Together, these signals help the system determine whether a delivery worker’s earning opportunity has actually been interrupted.

#### Platform APIs (Simulated)
Used to simulate platform-side operational signals from systems similar to Swiggy or Zomato.

These APIs help us track:
- worker active status
- shift window
- micro-zone assignment
- order opportunity trends
- average earnings per hour
- order availability drop
- cancellation spikes
- restaurant availability
- platform-side outage signals
- pickup point inactivity

This is one of the most important integrations because it helps us distinguish between:
- a bad external condition that exists in general
- and a bad external condition that is actually causing **income loss**

For example, platform-side signals can help detect:
- **sudden restaurant closures** due to strikes, curfews, or low staffing
- **mass shutdown of hotel/restaurant partners** in a local market
- **server downtime in Swiggy/Zomato-like apps**, where workers are available but cannot receive orders
- **sharp order drop-off** in a specific delivery zone
- **cancellation surges** caused by platform instability or disruption events

So instead of only asking:  
**“Was there heavy rain?”**

the system can ask:  
**“Was the worker active, were restaurants operating, was order flow available, and was the platform itself functioning?”**

#### Social / Civic Disruption Feeds (Simulated or Mocked)
Used to model non-environmental disruptions that can still cause immediate loss of income.

These signals can represent:
- local strikes
- unplanned curfews
- sudden market or zone closures
- political rallies or mass public gatherings
- barricaded roads
- protest-related route blocks
- police-imposed movement restrictions

These events are especially relevant for food delivery workers because even when weather is normal, they may still be unable to:
- access restaurants
- reach customers
- enter restricted areas
- complete pickups and drop-offs

This layer helps the platform go beyond weather insurance and become a more complete **income interruption engine**.

#### Payment Systems
Used to simulate the final payout step once a claim is validated and approved.

These integrations help us handle:
- payout initiation
- payout confirmation
- payout status tracking
- transaction logging
- instant support disbursement in sandbox mode

Examples include:
- Razorpay Test Mode
- Stripe Sandbox
- mocked UPI payout simulation

This helps us demonstrate **instant lost-income payout processing** without requiring live production payments.

#### Why These Integrations Matter Together
These integrations are not treated as isolated APIs.  
They are combined inside our **Signal Fusion Fabric** to answer one core question:

**“Did this worker, in this zone, during this earning window, face a real external disruption that actually interrupted income?”**

That disruption may come from:
- weather
- pollution
- traffic collapse
- strike activity
- curfew restrictions
- political mass gatherings
- restaurant shutdowns
- platform/server outages

By combining all of these signals, the system can make smarter decisions for:
- weekly premium pricing
- trigger monitoring
- claim initiation
- fraud validation
- payout processing

---

## 5. Adversarial Defense & Anti-Spoofing Strategy
Our platform does not rely on simple GPS verification alone. We use a multi-layer **Proof-of-Work Fraud Shield** to detect spoofed activity and reduce false payouts.

### 1. Trajectory DNA
Each worker has a compact movement signature based on:
- route curvature
- stop frequency
- average speed range
- micro-zone transitions
- peak-hour motion pattern

When a claim is filed, current movement is compared against this **trajectory DNA**. Spoofed GPS may fake location, but it often fails to mimic natural delivery movement patterns.

### 2. Disruption-to-Earnings Causality Check
We do not only check whether a disruption happened. We also verify:
- was the worker active shortly before the event?
- did movement/order activity drop after the disruption?
- was there a realistic interruption pattern?

This creates a causal chain: **working → disruption begins → activity collapses**. If this sequence is missing, claim confidence is reduced.

### 3. Micro-Zone Consensus Engine
A single claim is weak evidence. Multiple independent workers in the same micro-zone showing similar disruption effects is much stronger.

We verify claims using anonymous zone-level consensus:
- similar disruption timing
- similar movement slowdown
- similar work interruption pattern

This helps identify fake solo claims from unaffected areas.

### 4. Claim Embedding Similarity Search
Each claim is converted into a vector using:
- time
- zone
- event type
- movement features
- worker profile
- activity trace
- payout metadata

New claims are compared with past fraudulent claims or suspicious clusters using nearest-neighbor similarity search. This helps flag repeated fraud patterns at scale.

### 5. Fraud Honeypot Zones
We introduce controlled edge-case zones in testing/demo environments. If repeated claims emerge from areas where the external trigger was intentionally mild or inconsistent, the system learns a fraud pattern.

This acts as an experimental defense layer to study spoofing behavior and strengthen future fraud detection.

---

## 6. Additional Innovation Engines
Beyond the required hackathon features, GigShield introduces a set of innovation layers that improve trust, fairness, and operational intelligence.

### 1. Trigger Simulation Engine
An admin-facing control panel that simulates disruptions such as rainstorms, AQI spikes, zone closures, strikes, app outages, and restaurant shutdown clusters. This helps visually demonstrate end-to-end trigger detection, claim initiation, fraud validation, and payout processing during the product demo.

### 2. Explainable Payout Engine
Every auto-claim and payout is accompanied by an explanation packet showing:
- why the event was triggered
- how the worker was matched to the disruption
- why fraud risk was acceptable
- how lost income was estimated
- how payout amount was calculated

This improves transparency and trust for both workers and insurers.

### 3. Micro-Zone Resilience Engine
A geospatial intelligence layer that estimates how quickly a delivery micro-zone recovers from disruptions. It helps distinguish between areas that merely experience bad weather and areas that truly become unworkable, improving both premium fairness and payout accuracy.

---

## System Architecture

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
                                                                                     | Admin / insurer view             |
                                                                                     | Claims, triggers, payouts        |
                                                                                     | Risk, fraud, zone analytics      |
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

### Step 3: Weekly Policy Creation
The worker receives a simple weekly protection plan containing:

- active coverage week
- covered disruption types
- payout logic
- premium amount
- insured earning band

This keeps the policy aligned with gig workers’ weekly earning cycle.

### Step 4: Real-Time Trigger Monitoring
The platform continuously monitors:

- weather severity
- traffic / mobility degradation
- pollution spikes
- zone closure / strike signals
- platform activity patterns

This creates a live **Zone Health Score** and worker-specific disruption exposure.

### Step 5: Automatic Claim Initiation
When a composite parametric threshold is crossed:

- the affected worker is matched to the disruption zone
- the earning window overlap is verified
- the claim is auto-initiated
- an evidence packet is generated

The worker does not need to fill a long manual claim form.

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

### Step 7: Instant Lost-Income Payout
If approved:

- expected lost income is estimated
- payout amount is computed
- the payout is sent through a sandbox / mock payment rail
- transaction and status are logged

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

## Demo Scenarios

- **Heavy Rain Trigger:** heavy rain in a flood-prone dinner-shift zone triggers automatic claim initiation and payout processing
- **Platform Outage Trigger:** Swiggy/Zomato-like server downtime causes order collapse and activates loss-of-income protection
- **Civic Disruption Trigger:** curfew, strike, or political rally blocks pickup-drop mobility and triggers a real-time claim workflow
- **Fraud Detection Scenario:** a spoofed or duplicate claim is detected by the fraud engine and held for review
- **Explainable Payout Scenario:** the dashboard shows exactly why a claim was triggered, how risk was validated, and how payout amount was calculated

---

## Tech Stack

### Frontend
- **React.js** – responsive web interface for worker onboarding, policy view, claim status, and dashboards
- **Tailwind CSS** – fast and clean UI styling
- **Recharts / Chart.js** – analytics dashboard visualizations
- **Leaflet** – micro-zone and disruption map visualization

### Backend
- **FastAPI (Python)** – core backend APIs for onboarding, pricing, claims, fraud scoring, and trigger orchestration
- **REST APIs** – communication between frontend, backend, and external integrations

### Database & Storage
- **PostgreSQL** – primary relational database for workers, policies, claims, payouts, and disruption events
- **Redis** – caching live trigger states and fast event lookups
- **MongoDB / JSON event store** – storing raw event streams and evidence packets

### AI / ML Stack
- **Python**
- **scikit-learn** – risk scoring and anomaly detection models
- **Pandas / NumPy** – data preprocessing and feature engineering
- **Isolation Forest** – fraudulent claim anomaly detection
- **XGBoost / LightGBM** – predictive weekly risk modeling
- **Rule Engine + ML hybrid scoring** – trigger confidence, fraud confidence, and payout decisioning

### Geospatial / Risk Modeling
- **Geohash-based zone mapping** – mapping workers to micro-zones
- **GeoPandas / Shapely** – geospatial reasoning for disruption overlap
- **Custom Zone Health Score** – combines weather, traffic, pollution, and closure signals into one live disruption score

### Integrations
- **OpenWeather / WeatherAPI / mock weather feed**
- **mock congestion API / route slowdown simulator**
- **simulated Swiggy/Zomato-style platform APIs**
- **Razorpay Test Mode / Stripe Sandbox / mock UPI payout simulator**

### DevOps / Deployment
- **GitHub** – version control and collaboration
- **Render / Railway / Vercel / Netlify** – deployment options for demo
- **Docker** – containerized backend and services
- **Postman** – testing API endpoints
- **GitHub Actions** – CI/CD for automated testing and deployment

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

## Why This Stands Out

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
