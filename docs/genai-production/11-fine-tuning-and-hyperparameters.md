# Advanced Fine-Tuning & Hyperparameters

[← GenAI Production index](README.md)

## 50. How do you choose the loss function based on the problem type during fine-tuning?

| Goal | Method | Loss |
|---|---|---|
| Teach format/behavior from examples | **SFT** (supervised fine-tuning) | **Cross-entropy** (next-token), usually masked to the response tokens only |
| Align to preferences (chosen vs rejected) | **DPO** | **Preference loss**: log-sigmoid of the margin between policy and reference log-prob ratios |
| RLHF with a reward model | **PPO** | Clipped policy objective + **KL penalty** to the reference model (prevents drifting / reward hacking) |
| Embeddings / retrieval | Contrastive training | **Contrastive / InfoNCE / Multiple Negatives Ranking** loss, triplet loss |
| Classification head | Classifier fine-tune | Cross-entropy (weighted or focal for imbalance) |

## 51. How do you choose LoRA rank (r), alpha (α), and learning rate?

- **Rank r**: capacity of the adapter. Simple style/format tasks need **r = 8–16**; complex domain or new-skill tasks need **32–64+**. Higher rank means more parameters and more overfitting risk.
- **Alpha α**: scaling factor (effective scale = α / r). A common heuristic is **α ≈ 2 × r** (e.g. r=16, α=32).
- **Learning rate**: LoRA tolerates a higher LR than full fine-tuning, typically **1e-4 to 2e-4**, with **warmup** (~3–5% of steps) and a **cosine decay** schedule.
- Target modules: attention projections (q, k, v, o), and often MLP layers too for better results.
- Few epochs (1–3); watch validation loss for overfitting. Tune on a small sweep and evaluate on held-out task metrics, not just loss.

## 52. How do you identify and prevent Catastrophic Forgetting during fine-tuning?

**Identify:** evaluate on **general benchmarks** (MMLU, instruction following, safety) and your own capability tests **before and after** fine-tuning; a drop means forgetting.

**Prevent:**
- **Parameter-efficient methods** (LoRA/QLoRA) that keep the base weights frozen.
- **Lower learning rate**, fewer epochs, early stopping.
- **Mix in general/replay data** (e.g. 10–30% general instruction data) with the domain data.
- KL regularization toward the base model (in RL setups).
- Keep separate adapters per task instead of one model for everything.
- Ask first whether you need fine-tuning at all: RAG or prompting may be enough.
