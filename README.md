# ICS/OT Anomaly Detection — Replay Attack Blind Spot Analysis

**Research finding:** Standard anomaly detection — both network flow classifiers
and physical process monitors — fails against ICS replay attacks. The replayed
Modbus packets are structurally legitimate traffic, so the network layer looks
normal. The physical process continues operating normally because the replayed
commands are the right commands. Both detection layers see nothing wrong. The
attack is not sophisticated; it simply operates inside the bounds both systems
were trained to recognize as normal.

---

## Dataset

**ICSSim v2** — simulated industrial control system with five injected attack
types across the IT network layer and OT physical process layer.

- Source: [Kaggle — alirezadehlaghi/icssim](https://www.kaggle.com/datasets/alirezadehlaghi/icssim)
- `Dataset.csv` — 45,718 network flows, 53 features, 6 classes (Normal + 5 attacks)
- `snapshots_PLC1.csv` — 39,302 PLC register snapshots (tank process)
- `snapshots_PLC2.csv` — 40,633 PLC register snapshots (conveyor/bottle process)
- `traffic.pcap` — raw Modbus/TCP packet capture (~2 GB)

The two sources use independent clocks. PLC data is aligned to network attack
windows using relative elapsed-time offsets, not raw epoch timestamps.

---

## The Replay Attack Mechanism

```
Attacker captures legitimate Modbus/TCP traffic
        ↓
Re-sends captured packets on the network
        ↓
Network layer:   Traffic is structurally valid (real commands, real headers)
                 → network flow classifiers see nothing anomalous
Physical layer:  Process continues operating normally (valid commands = normal output)
                 → physical anomaly detectors see nothing anomalous
        ↓
Standard ML detection fails at both layers simultaneously.
Detection requires protocol-aware analysis:
  Modbus transaction ID reuse, exact sequence repetition, timing regularity.
```

---

## Key Results

### HDBSCAN — Structural Blind Spot (Physical Layer)

| Metric | Value |
|---|---|
| Replay window rows | 13,293 |
| Flagged as anomaly | 1,023 (7.7%) |
| Missed | 12,270 (92.3%) |

HDBSCAN correctly describes the data. Normal-looking registers form a tight
dense cluster, and the replay window data belongs to that same cluster. The
algorithm is not under-tuned — the data genuinely is not anomalous.

### K-Means — Macro-State Partitioning (Physical Layer)

| Metric | Value |
|---|---|
| Adjusted Rand Index | −0.0006 |
| Recall on replay class | 0.00 |

K-Means finds two clusters but they do not align with the attack window at all.
The physical process does not transition to a new macro-state during replay —
it stays in the same operating regime with nearly identical variance.

**Physical sensor variance ratio (replay / normal) across all sensors: 0.95 – 1.19**
The registers are statistically indistinguishable during the attack.

![Replay detection comparison](outputs/replay_detection_comparison.png)

### Why Both Detectors Fail

The reason is the same in both cases and it is structural, not a tuning
problem:

- **HDBSCAN:** Replay data is dense, structured, and within normal operational
  bounds. Calling it anomalous would require the algorithm to contradict its
  own density criterion.
- **K-Means:** The replay window does not correspond to a distinct physical
  macro-state. The process is operating normally throughout.

The attack evades both detectors not by being clever but by being legitimate.

---

## EDA — Feature Behaviour by Attack Class

Seven chart families generated across network flows, PLC1, and PLC2 in
`outputs/charts/`:

| Chart | Key finding |
|---|---|
| Histograms | `sLoad`/`rLoad` and byte-count features shift sharply during DDoS; replay window distributions are indistinguishable from normal in both network and physical features |
| Correlation heatmap | Send/receive byte features are strongly inter-correlated (r > 0.9); physical registers show near-zero cross-correlation change across attack windows |
| Mann-Whitney U | `duration`, `sBytesSum`, `sLoad` have the largest effect sizes separating attack traffic from normal — but these are large-volume attack signatures, not replay |
| Chi-square | `protocol` is strongly associated with attack class (Cramér's V > 0.3); replay and mitm skew toward specific source addresses |
| Regression | `sLoad → rLoad` slope diverges sharply by attack label (moderation); PLC sensor relationships are stable across replay |
| PCA | Network attack classes show partial separation in 2-D; PLC physical space shows no separation between normal and replay |
| Cronbach α | Send-side and receive-side byte feature groups have α > 0.9 — they behave as a unit under attack, useful for dimensionality reduction |

---

## Scripts

Run in order:

```bash
python 01_eda_analysis.py       # Full EDA suite → outputs/charts/
python 02_replay_detection.py   # Core finding: HDBSCAN + K-Means both fail → outputs/
python 03_pcap_inspection.py    # Raw Modbus/TCP packet inspection (exploratory, no output files)
```

---

## Setup

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

The dataset downloads automatically on first run via `kagglehub`. A Kaggle
account and API token (`~/.kaggle/kaggle.json`) are required.

---

## Connection to Adversarial ML Work

This project and the companion
[netadv / adversarial-lab](https://github.com/sassom2112) repositories hit
the same structural failure mode from two directions:

- **IT (netadv):** Adversarial network flows constrained to respect domain
  bounds (valid TTL, realistic packet counts, legal flow durations) evade
  classifiers because they are geometrically indistinguishable from legitimate
  traffic.
- **OT (this repo):** Replayed Modbus traffic evades both network classifiers
  and physical anomaly detectors because it IS legitimate traffic producing
  legitimate physical outcomes.

The failure mode is the same across both domains: **detection fails when an
adversary operates inside the bounds the model was trained to recognize as
normal.** The response is not a better anomaly detector. It is detection at the
right layer — for replay, that means protocol-level analysis: Modbus transaction
ID reuse, exact sequence fingerprinting, timing regularity — not statistical
anomaly scoring of register values or flow features.
