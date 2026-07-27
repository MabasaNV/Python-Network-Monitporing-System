# Sentinel — Architecture & Design Doc

## 1. Goal

Detect anomalous network behavior in near-real-time, without relying on
static signatures, and explain *what kind of threat* an anomaly likely
represents by mapping it to MITRE ATT&CK.

## 2. High-level data flow

```
 [Network Interface]
        |
        v
 ┌─────────────────┐
 │  Capture Engine   │  Scapy/PyShark sniffs raw packets
 └────────┬─────────┘
          v
 ┌─────────────────┐
 │  Flow Aggregator  │  Groups packets into 5-tuple flows
 └────────┬─────────┘
          v
 ┌─────────────────┐
 │  Feature Extractor│  byte/pkt counts, duration, port entropy, etc.
 └────────┬─────────┘
          v
 ┌─────────────────┐        ┌──────────────────┐
 │  SQLite Flow Store │◄────►│  Baseline Trainer  │ (offline, Phase 3)
 └────────┬─────────┘        └──────────────────┘
          v
 ┌─────────────────┐
 │  Anomaly Detector │  Isolation Forest / Autoencoder inference
 └────────┬─────────┘
          v
 ┌─────────────────┐
 │  ATT&CK Mapper     │  Rule-based tagging of anomaly → technique
 └────────┬─────────┘
          v
 ┌─────────────────┐        ┌──────────────────┐
 │  FastAPI + WS      │◄────►│  Dashboard (UI)    │
 │  Backend           │      └──────────────────┘
 └────────┬─────────┘
          v
 ┌─────────────────┐
 │  Response Simulator│  Alert / mock firewall rule / Slack webhook
 └─────────────────┘
```

## 3. Module breakdown

- `src/sentinel/capture/` — packet sniffing, protocol parsing
- `src/sentinel/flows/` — flow aggregation & feature extraction
- `src/sentinel/ml/` — training pipeline, model persistence, inference
- `src/sentinel/attck/` — anomaly-to-technique mapping rules
- `src/sentinel/api/` — FastAPI app, WebSocket event stream
- `src/sentinel/dashboard/` — front-end (Streamlit first, React optional later)
- `src/sentinel/response/` — simulated response actions
- `lab/` — scripts to generate lab traffic (safe scans, brute force, exfil sim)
- `tests/` — unit tests per module

## 4. Data model (flow record)

| field | type | notes |
|---|---|---|
| src_ip, dst_ip | str | |
| src_port, dst_port | int | |
| protocol | str | TCP/UDP/ICMP |
| start_time, end_time | datetime | |
| packet_count, byte_count | int | |
| duration | float | seconds |
| unique_dst_ports | int | signal for scanning |
| flags_seen | str | TCP flags observed |
| label | str \| null | set only in lab/training data |

## 5. Phase plan (reference)

0. Setup & design (this doc)
1. Packet capture engine → CLI tool writing flows to SQLite
2. Feature engineering & 1-week baseline capture
3. ML anomaly detection, validated against simulated lab attacks
4. ATT&CK mapping layer
5. Live dashboard (FastAPI + WebSockets)
6. Simulated automated response + final polish/demo

## 6. Ethics & safety boundaries

- All attack simulation happens inside an isolated lab (VM/Docker network
  the author owns).
- No destructive or real firewall/system changes — response actions are
  simulated/logged, not executed against live infrastructure.
