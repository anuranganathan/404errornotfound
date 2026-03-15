# GigShield AI  
### AI-Powered Parametric Income Protection for Food Delivery Workers

GigShield AI is an **AI-enabled parametric insurance platform** designed to protect **food delivery partners (Zomato, Swiggy)** from income loss caused by external disruptions such as extreme weather, pollution, or civic restrictions.

Unlike traditional insurance, GigShield AI uses **automated parametric triggers and AI risk models** to detect disruptions and **instantly compensate workers for lost earnings**.

---

# Problem Statement

Platform-based delivery workers form the backbone of India's digital economy. However, disruptions like heavy rain, pollution spikes, floods, or curfews can significantly reduce their working hours and income.

Currently, gig workers **bear the full financial loss** during such disruptions.

GigShield AI addresses this gap by providing **weekly micro-insurance coverage** that automatically compensates workers when verified disruption events occur.

---

# Persona Focus

Our solution focuses on **Food Delivery Partners** working with platforms such as:

- Zomato
- Swiggy

Food delivery workers are particularly vulnerable to **real-time environmental disruptions** that directly affect their ability to complete orders.

---

# Core Idea

GigShield AI combines:

- **AI-based risk scoring**
- **Weekly micro-pricing**
- **Real-time disruption monitoring**
- **Parametric trigger detection**
- **Automated claims**
- **Fraud detection**
- **Instant payout simulation**

to create a **smart income protection system for gig workers**.

---

# Step-by-Step Workflow

### 1. Worker Registration
The delivery partner signs up and provides:
- Delivery platform
- Primary working location
- Average weekly earnings

This information initializes the worker’s insurance profile.

---

### 2. AI Risk Profiling
The system calculates a **zone risk score** using historical and real-time data such as:
- rainfall frequency
- flood-prone zones
- pollution trends
- traffic congestion
- seasonal disruption patterns

The risk score helps determine the worker's **weekly premium**.

---

### 3. Weekly Policy Creation
GigShield AI generates a **weekly insurance policy** including:

- weekly premium
- maximum payout coverage
- valid disruption triggers

This aligns with the **weekly earning cycle of gig workers**.

---

### 4. Real-Time Trigger Monitoring
The platform continuously monitors external signals such as:

- weather data
- AQI levels
- traffic congestion
- government alerts
- delivery activity drop signals

---

### 5. Parametric Event Detection
If disruption thresholds are crossed, the system identifies a **parametric trigger event**.

Example triggers include:

| Trigger | Threshold |
|-------|-----------|
Heavy Rain | Rainfall > 40 mm |
Extreme Heat | Temperature > 42°C |
Severe Pollution | AQI > 350 |
Curfew / Strike | Government restriction issued |
Traffic Gridlock | Average speed < 8 km/h |
Platform Outage | Order drop > 60% |

---

### 6. Automatic Claim Generation
When a valid trigger occurs:

- the system verifies the worker’s zone
- checks active policy coverage
- estimates potential income loss

A **claim is automatically generated** without worker intervention.

---

### 7. Fraud Detection
Claims pass through a fraud detection layer that validates:

- worker location
- trigger authenticity
- duplicate claims
- anomaly patterns

Suspicious claims are flagged.

---

### 8. Instant Payout
Approved claims trigger a **simulated instant payout** via:

- UPI simulation
- Razorpay sandbox

The payout is reflected in the worker dashboard.

---

# Weekly Premium Model

GigShield AI follows a **weekly micro-pricing model** aligned with gig workers’ earning cycles.

### Premium Formula

Weekly Premium = Base Premium + Risk Adjustment + Coverage Adjustment

Example:

Base Premium = ₹8  
Risk Adjustment = ₹5  
Coverage Adjustment = ₹2  

Final Premium = **₹15 per week**

### Example Pricing

| Risk Tier | Weekly Premium | Coverage |
|----------|---------------|---------|
Low Risk | ₹9 | ₹300 |
Medium Risk | ₹15 | ₹500 |
High Risk | ₹22 | ₹700 |

---

# AI / ML Integration

AI models power multiple components of the platform.

### Risk Scoring Model
Predicts disruption probability for delivery zones.

Inputs:
- historical weather
- pollution trends
- traffic congestion
- seasonal disruptions

Output:
- zone risk score
- premium recommendation

---

### Income Loss Estimation
Predicts lost earnings using:
- historical trip volume
- average delivery earnings
- disruption duration

---

### Fraud Detection
Detects suspicious claims using:
- location mismatch
- duplicate claims
- abnormal claim frequency
- impossible mobility patterns

---

### Predictive Risk Alerts
The system can recommend coverage when **high disruption risk is predicted**.

Example:

High rain probability in your delivery zone today.
Recommended weekly coverage: ₹15

---

# Tech Stack

### Frontend
- Next.js
- TypeScript
- Tailwind CSS

### Backend
- FastAPI
- Python

### Database
- PostgreSQL

### AI / ML
- scikit-learn
- XGBoost
- Pandas

### Async Processing
- Redis
- Celery / background tasks

### External Integrations
- OpenWeather API
- AQI APIs
- Traffic APIs (mock)
- Delivery activity simulation

### Payments
- Razorpay Test Mode
- Mock UPI payout simulation

### Deployment
- Docker
- Render / Railway / GCP Cloud Run

---

## System Architecture

```
                 Worker / Admin Interface
                          │
                          ▼
                  Next.js Frontend
                          │
                          ▼
                   FastAPI Backend
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
   PostgreSQL         AI/ML Engine     Trigger Engine
        │                 │                 │
        └──────────────┬──┴──┬──────────────┘
                       │     │
                  Fraud Engine
                       │
                       ▼
                 Payout Service
                       │
                       ▼
             UPI / Razorpay (Mock)
```




---

# Dashboard Overview

### Worker Dashboard
Shows:
- active weekly policy
- coverage limit
- disruption alerts
- claims history
- payout history
- protected earnings

### Admin Dashboard
Shows:
- total workers covered
- triggered claims
- fraud alerts
- disruption heatmaps
- risk analytics

---

# Development Plan

### Phase 1 — Ideation & Foundation
- define persona and problem
- design weekly premium model
- identify parametric triggers
- finalize system architecture
- plan AI integration

### Phase 2 — Automation & Protection
- worker onboarding
- policy management
- premium calculator
- trigger monitoring
- automatic claim initiation

### Phase 3 — Scale & Optimise
- advanced fraud detection
- instant payout simulation
- worker analytics dashboard
- insurer dashboard
- predictive disruption insights

---

# Innovation Highlights

GigShield AI introduces several improvements over traditional gig insurance:

- **AI-based dynamic premium pricing**
- **Hyper-local disruption monitoring**
- **Zero-touch automated claims**
- **Delivery-specific fraud detection**
- **Predictive disruption alerts**

---

# Challenge Alignment

GigShield AI directly fulfills the DEVTrails challenge requirements:

- Optimized onboarding for delivery workers  
- AI-driven risk profiling  
- Weekly premium model  
- Parametric event-based claim triggering  
- Loss-of-income payouts only  
- Fraud detection mechanisms  
- Worker and insurer dashboards  

---

# Future Scope

Potential extensions include:

- mobile-first worker app
- multilingual onboarding
- voice-based interaction
- predictive disruption alerts
- embedded insurance partnerships with delivery platforms

---

# Vision

GigShield AI aims to provide **affordable, intelligent income protection** for the gig workforce.

By combining **AI risk analysis, parametric insurance triggers, automated claims, and instant payouts**, the platform ensures that delivery workers are protected from income loss caused by factors beyond their control.
