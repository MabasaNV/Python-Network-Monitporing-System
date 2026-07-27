<<<<<<< HEAD
# Python-Network-Monitporing-System
An ML-driven network anomaly detectors that maps live traffic to MITRE ATT&amp;CK techniques and auto-generates response actions.
=======
# Sentinel — ML-Driven Network Anomaly Detection Mapped to MITRE ATT&CK

Sentinel captures live network traffic, extracts flow-level features, detects
anomalies with unsupervised machine learning, and maps detected anomalies to
MITRE ATT&CK techniques in real time — with a live dashboard and simulated
automated response.

## Why this project exists

Most student network-monitoring tools stop at "print packets to console."
Sentinel goes further by combining three skills security teams actually hire
for:

- **Networking** — raw packet capture and flow reconstruction
- **Machine learning** — unsupervised anomaly detection on traffic baselines
- **Security operations** — mapping anomalies to a real threat framework
  (MITRE ATT&CK) instead of generic "alert" labels

## Architecture

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the full design,
data flow diagram, and phase-by-phase build plan.

## Project status

🚧 Phase 0 — project scaffolding and design (in progress)

| Phase | Description | Status |
|-------|-------------|--------|
| 0 | Setup & design | ✅ |
| 1 | Packet capture engine | ⬜ |
| 2 | Feature engineering & baseline | ⬜ |
| 3 | ML anomaly detection | ⬜ |
| 4 | ATT&CK mapping | ⬜ |
| 5 | Live dashboard | ⬜ |
| 6 | Automated response + polish | ⬜ |

## Tech stack

- **Capture:** Scapy / PyShark
- **Data:** pandas, SQLite
- **ML:** scikit-learn / PyOD (Isolation Forest, Autoencoder)
- **Backend:** FastAPI + WebSockets
- **Dashboard:** Streamlit (or React, TBD in Phase 5)
- **Infra:** Docker, GitHub Actions (CI)

## Getting started (local dev)

```bash
python3 -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

> ⚠️ Packet capture requires elevated privileges (root/sudo or
> `CAP_NET_RAW` on Linux, Npcap on Windows). Never run capture against
> networks you don't own or have explicit permission to monitor.

## Legal & ethical note

This tool is built and tested exclusively against an isolated lab
environment the author owns and controls. It is not intended for use on
networks without explicit authorization.

## License

MIT — see [LICENSE](LICENSE)
>>>>>>> fe3f0ca (Phase 0: Project scaffolding and architecture doc)
