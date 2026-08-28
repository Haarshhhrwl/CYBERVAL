# CYBERVAL — P4 AI Decision Support Layer

**CYBERVAL** is a quantitative cyber risk management and decision support platform.
**P4** is the AI Decision Support Layer that provides explainable, mathematically sound cyber risk insights, ROI-prioritized remediation recommendations, and what-if simulation modeling for CISOs and security executives.

---

## Architecture Overview

```
P1 (Telemetry/IAM/SIEM/EDR/CSPM) ──┐
P2 (FAIR/Monte Carlo EAL & VaR)  ──┼──> P4 AI Decision Support Layer ──> CISO REST API
P3 (Attack Paths & Graph Engine) ──┘
```

- **P1 Telemetry**: Real-time assets, CVEs, EPSS, IAM privileged accounts, SIEM alerts, EDR telemetry, CSPM findings, CISA KEV.
- **P2 Risk Engine**: Loss Event Frequency, Single Loss Expectancy, Expected Annual Loss (EAL), 95%/99% VaR, Control Effectiveness, and Scenario Risk Recalculations.
- **P3 Graph Engine**: Multi-hop attack paths, graph relationships, choke points, and critical business services.
- **P4 AI Decision Layer**:
  - `POST /api/ai/query`: Natural language CISO risk inquiries with 7-factor evidence citations.
  - `POST /api/ai/recommend`: ROI-ranked security remediation actions ($ risk reduction vs. cost).
  - `POST /api/simulation/run`: What-if simulation engine (MFA rollout, CVE patching, 30-day delay modeling, network segmentation).
  - `GET /health`: Upstream connectivity and system health.
  - `GET /api/docs`: Interactive endpoint documentation.

---

## Quick Start

### 1. Run All Tests
```powershell
python -m unittest discover -s tests -p "test_*.py" -v
```

### 2. Start the P4 API Server
```powershell
python -m p4_ai_decision.server 8080
```
Server will start on `http://localhost:8080`.

### 3. Example Inquiries

#### AI Query:
```bash
curl -X POST http://localhost:8080/api/ai/query \
  -H "Content-Type: application/json" \
  -d '{"question": "What is our highest financial cyber risk?"}'
```

#### Recommendation Engine:
```bash
curl -X POST http://localhost:8080/api/ai/recommend \
  -H "Content-Type: application/json" \
  -d '{"limit": 3}'
```

#### What-If Simulation (MFA Scenario):
```bash
curl -X POST http://localhost:8080/api/simulation/run \
  -H "Content-Type: application/json" \
  -d '{"scenario": "mfa_all_privileged"}'
```

#### What-If Simulation (30-Day Delay):
```bash
curl -X POST http://localhost:8080/api/simulation/run \
  -H "Content-Type: application/json" \
  -d '{"scenario": "delay_remediation_30_days"}'
```

---

## Documentation
Detailed architecture, guardrail guarantees, simulation mathematics, and API specifications are available in [`docs/ai-decision-support.md`](docs/ai-decision-support.md).
