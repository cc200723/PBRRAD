# Planning Budget Release in Recursive Agent Delegation

Supplementary material for the paper by Chi Cheng, Findings of AAMAS 2027.

`camera_ready_supplement.zip` unpacks to `supplement/`:

| Path | Content |
|---|---|
| `technical_appendix.pdf` | protocols, additional results and studies E6–E8 |
| `monitor.py`, `hybrid_monitor.py`, `tool_gateway.py` | reference monitor and gateway |
| `experiments/`, `revision_studies/` | study code |
| `results/`, `revision_studies/results/` | raw outputs |
| `figures/` | figures; `cr_fig*` are the published ones |
| `tests/` | unit tests |
| `AI_ASSISTANCE.md` | record of AI tool use, as AAMAS requires |
| `vendor/bounded-agents/` | third-party code under Apache-2.0 |

## Quick start

```sh
unzip camera_ready_supplement.zip
cd supplement
pip install -r requirements.txt
python -m unittest discover -s tests
```

`supplement/README.md` describes how to reproduce each study.
