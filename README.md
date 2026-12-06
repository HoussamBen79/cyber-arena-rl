# Cyber-Arena · Reinforcement-Learning Agents

**Autonomous Red-vs-Blue reinforcement learning on a GNS3 network digital twin.**

Two Deep Q-Network agents compete in a two-player, zero-sum game on an emulated
enterprise network: a **Red** agent that learns to attack (reconnaissance →
intrusion → lateral movement → impact, following the cyber kill chain) and a
**Blue** agent that learns to detect and recover. Live network state is read from
a GNS3 + InfluxDB telemetry pipeline, or generated synthetically for dry-run
training with no external services.

> **Attribution.** This repository holds my reinforcement-learning contribution
> to **Cyber-Arena**, a team project. I built the RL layer — the Red/Blue DQN
> agents, the training loop, the reward and action-execution pipeline, and the
> anomaly-detection features the Blue agent consumes. The GNS3 network
> environment and telemetry layer (`gns3_connector.py`, `state_collector.py`,
> `environment.py`) were built by my teammate **Sarah Brahmi** and are included
> here so the system runs end-to-end. The full team project, including the
> network infrastructure, monitoring stack and topology, lives at
> **[sarahbrahmi06/cyber-arena](https://github.com/sarahbrahmi06/cyber-arena)**.

---

## The RL design

| Component | Detail |
|---|---|
| Algorithm | Deep Q-Network (DQN) with a frozen target network |
| State | 80-dim observation (interface counters, CPU, error rates, anomaly scores) |
| Actions | 18 discrete actions per agent |
| Exploration | ε-greedy with exponential decay |
| Red memory | Uniform experience replay |
| Blue memory | **Prioritised experience replay** — transitions with high anomaly scores are sampled more often, biasing the defender toward learning under active attack |
| Stability | Kaiming init, gradient clipping, Bellman target updates |
| Anomaly features | Isolation Forest scores folded into the Blue state vector |

The agents are in [`red_agent.py`](red_agent.py) and [`blue_agent.py`](blue_agent.py);
the training loop is in [`train.py`](train.py). The full offensive/defensive
action space is documented in [`docs/action-space.md`](docs/action-space.md).

## Results

A trained snapshot (`models/`) and ten TensorBoard training runs (`logs/`) are
included. From the 81-episode run `tb_20260522_215921`:

| Metric | Value |
|---|---:|
| Episodes | 81 |
| Cumulative Blue wins | 52 |
| Cumulative Red wins | 26 |
| Draws | 3 |
| Mean episode reward (Red / Blue) | 5.74 / 9.59 |

These are exploratory run metrics on a simulated network, not a benchmark or a
claim about real-world effectiveness.

### Training curves

| | |
|---|---|
| ![Episode rewards](plots/rewards.png) | ![Exploration rate](plots/epsilon.png) |
| ![Red training loss](plots/red-loss.png) | ![Blue training loss](plots/blue-loss.png) |

Browse the full scalar history for all ten runs with TensorBoard:

```bash
pip install tensorboard && tensorboard --logdir logs
```

## Quickstart (synthetic mode — no infrastructure needed)

```bash
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env          # defaults to TELEMETRY_MODE=synthetic
python train.py
```

To run against a live GNS3 + InfluxDB setup, set the connection values in `.env`
(see [`.env.example`](.env.example)) and `TELEMETRY_MODE=influx`.

## Repository layout

```
red_agent.py          DQN attacker
blue_agent.py         DQN defender with prioritised replay
train.py              Self-play training loop
evaluate.py           Evaluation / rollout
attack_executor.py    Executes Red actions against the environment
defense_executor.py   Executes Blue actions
anomaly_detection.py  Isolation Forest anomaly scoring
predictive_model.py   Forecasting / predictive component
config.py             Hyperparameters + env-based connection config
environment.py        RL environment            (teammate: Sarah Brahmi)
state_collector.py    Builds the 80-dim state   (teammate: Sarah Brahmi)
gns3_connector.py     GNS3 REST API client      (teammate: Sarah Brahmi)
docs/                 Action space, topology, technical write-ups
logs/  models/        Training runs and trained weights
```

## Security note

No credentials are stored in this repository. All server URLs and API tokens are
read from environment variables (`.env`, git-ignored). See
[`.env.example`](.env.example).

## License

See [LICENSE](LICENSE).
