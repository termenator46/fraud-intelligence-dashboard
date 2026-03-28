# Fraud Intelligence Dashboard

A browser-based tool for fingerprint-based multi-account fraud detection. Built for real-time alert triage across high-traffic online platforms.

## Live Demo

> Open `index.html` in any browser — no server required.

## How it works

The dashboard evaluates **three signal types** and produces a weighted confidence score:

| Signal | Weight | Description |
|---|---|---|
| Browser fingerprint | **50%** | Canvas/audio/webGL-based device fingerprint match across accounts |
| IP address | **30%** | Direct IP match between accounts |
| Subnet | **20%** | Same /24 subnet match (broader catch for VPN/proxy clusters) |

**Score formula:**
```
confidence = FP_score × 0.50 + IP_score × 0.30 + SUB_score × 0.20
```

**Severity levels:**
- `HIGH` — score ≥ 75 → immediate review
- `MEDIUM` — score 40–74 → queue for investigation
- `LOW` — score < 40 → monitor only

## Features

- Real-time alert table with sortable confidence scores
- Signal tag breakdown per alert (FP / IP / SUB)
- Detail panel with score bar visualization and formula breakdown
- Filters: min score slider, signal type, status
- Tab navigation: All / HIGH / MEDIUM / LOW
- Demo mode with synthetic data — connect your own webhook for production use

## Production integration

To connect real data, POST alert payloads to the webhook endpoint:

```json
{
  "userId": "usr_abc123",
  "fingerprint": "A1B2C3D4E5F6",
  "ip": "192.168.1.100",
  "subnet": "192.168.1.0/24",
  "fpScore": 85,
  "ipScore": 70,
  "subScore": 40,
  "detectedAccounts": 3
}
```

## Stack

- Vanilla HTML/CSS/JS — zero dependencies
- No build step required
- Works fully offline in demo mode

## Background

Built as part of anti-fraud and telemetry analysis work for high-traffic online platforms. The scoring model was validated against live fraud cases with confirmed multi-account abuse.
