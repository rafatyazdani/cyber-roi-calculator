# Cyber Investment ROI Calculator

Translate security controls into expected financial impact.

A Streamlit application that helps security leaders quantify the return on cyber investments. It models the dollar value of risk reduction from common security controls — MFA, EDR, IAM hardening, awareness training, CSPM, DLP — using industry-sourced effectiveness estimates and a decay curve that reflects how control effectiveness degrades over time.

## What it does

Given a baseline organizational risk profile (asset value, threat frequency, vulnerability), the tool computes:

- **Annual Loss Expectancy (ALE)** before any controls are applied
- **Residual ALE** after each candidate control's risk reduction
- **Effective reduction over 5 years**, applying exponential decay to model erosion of control effectiveness
- **5-year ROI %** per control, comparing cumulative ALE reduction to cumulative cost
- **Payback period** — the year cumulative reduction first exceeds cumulative cost
- **Portfolio summary** ranking selected controls and recommending a first investment

The output is designed for executive prioritization: a ranked table, decay curves, cumulative cost-vs-reduction charts, and a blended portfolio ROI.

## Methodology

| Step | Formula |
| --- | --- |
| Baseline ALE | `asset_value × threat_frequency × vulnerability_score` |
| Residual ALE | `ALE × (1 − reduction_pct)` |
| Effective reduction at year *t* | `reduction_pct × exp(−decay_rate × t)` |
| 5-year ROI | `(Σ annual_reduction − Σ annual_cost) / Σ annual_cost × 100` |
| Payback period | First year cumulative reduction exceeds cumulative cost |

Default decay rate is 0.08 (≈8% effectiveness loss per year). Per-control decay rates in `data/controls.json` vary based on how quickly each control type typically erodes (training fades faster than MFA mechanisms).

## Controls modeled

| Control | Default reduction | $/user/yr | Decay |
| --- | --- | --- | --- |
| Multi-Factor Authentication | 99% | $6 | 0.05 |
| Endpoint Detection & Response | 35% | $75 | 0.10 |
| IAM Hardening (PAM, JIT, least privilege) | 45% | $40 | 0.07 |
| Security Awareness Training | 30% | $18 | 0.15 |
| Cloud Security Posture Management | 50% | $30 | 0.08 |
| Data Loss Prevention | 30% | $35 | 0.10 |

Reduction estimates are sourced from Microsoft Identity Security Report, Verizon DBIR, Ponemon/IBM Cost of a Data Breach, Mandiant M-Trends, Gartner, NIST SP 800-53, and vendor benchmarks. See `data/controls.json` for per-control citations.

## Quickstart

```bash
pip install -r requirements.txt
python -m streamlit run app.py
```

The app opens at http://localhost:8501. Adjust the sidebar inputs (employees, asset value, threat frequency, vulnerability score), select controls to evaluate, and review the ranked output.

## Project structure

```
cyber-roi-calculator/
├── app.py                  # Streamlit UI
├── models/
│   └── roi_engine.py       # ALE, decay, ROI, payback functions
├── data/
│   └── controls.json       # Control catalog with effectiveness + cost defaults
├── requirements.txt
└── README.md
```

## Caveats

- **Independent reductions.** Per-control reductions are computed against the same baseline ALE. Real-world controls overlap (MFA and IAM both reduce credential-attack risk), so summed portfolio reductions can exceed baseline ALE. The model is fit for relative prioritization, not absolute loss-prevention forecasting.
- **Sourced defaults are illustrative.** Industry benchmarks shift year to year. Verify reduction percentages against current source publications before using this tool for vendor-facing decisions.
- **No discounting.** Cumulative figures are nominal — no NPV / cost-of-capital adjustment.

## Roadmap

The caveats above are the v2 roadmap, in priority order:

1. **Portfolio-level deduplication of risk reduction.** When MFA and IAM hardening both target credential attacks, the combined reduction is less than the sum. v2 introduces a control-to-attack-vector mapping and applies a multiplicative residual model (`residual = Π (1 − reduction_i)`) per vector, capped at empirically observed program ceilings.
2. **NPV / IRR mode.** Optional toggle to apply a cost-of-capital discount to the 5-year cumulative reduction. Targets CFO-facing budget conversations where payback period alone is insufficient.
3. **Decay curve recalibration triggers.** Per CRQ-F Phase 3, controls do not stay at their initial effectiveness. Add refresh triggers (staff turnover, technology change, exception accumulation) that prompt the user to re-baseline a specific control's decay curve.
4. **Sensitivity grid.** Allow per-control reduction estimates to be expressed as a range (low / mid / high) and produce a sensitivity table on the output.

---

## Related artifacts in the portfolio

- For **portfolio-level cyber risk exposure** (the ALE this tool reduces from), see [`cyber-risk-quantification`](https://github.com/rafatyazdani/cyber-risk-quantification) and [`CRQ-Dashboard`](https://github.com/rafatyazdani/CRQ-Dashboard).
- For **issue-level prioritization** by ROSI (the same logic applied per finding instead of per control), see [`security-issues-prioritization`](https://github.com/rafatyazdani/security-issues-prioritization).
- Methodology source: **CRQ-F Framework** Phase 2 — Control ROI Measurement.

---

**Built by Rafat Yazdani** — CPA · CISSP · CISA · CCSK · AWS Certified
Security Strategy & Cyber Risk Quantification — Accenture Security

> Methodology backbone: **CRQ-F Framework** (Cyber Risk Quantification — Financial).
> Portfolio overview: [github.com/rafatyazdani](https://github.com/rafatyazdani) — Methodology · Quantification math · Consulting products · Governance & maturity · Operations · Board output.
