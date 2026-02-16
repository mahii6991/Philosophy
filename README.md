# Convergent Wisdom: Cross-Tradition Philosophical Alignment Analysis

A computational analysis exploring whether Eastern and Western philosophical traditions converge on the same answers to life's fundamental questions. Uses semantic embeddings to measure alignment between 12,902 Bhagavad Gita Q&A pairs and 333,131 sentences from 13 Western philosophical schools.

## Key Findings

| Rank | Western School | Alignment Score |
|------|---------------|-----------------|
| 1 | German Idealism | 0.5846 |
| 2 | Rationalism | 0.5821 |
| 3 | Empiricism | 0.5746 |
| 4 | Phenomenology | 0.5687 |
| 5 | Plato | 0.5674 |
| 6 | Nietzsche | 0.5667 |
| ... | ... | ... |
| 12 | Capitalism | 0.4758 |
| 13 | Communism | 0.4736 |

**Top aligned authors:** Plato (0.567), Hegel (0.567), Nietzsche (0.567), Hume (0.564), Malebranche (0.561)

All differences are statistically significant (p < 0.001, Welch's t-test).

## Method

1. Embed 12,902 Gita answers and 333K Western philosophy sentences using `all-MiniLM-L6-v2` (384-dim sentence embeddings)
2. Cluster Gita questions into 12 life themes via K-Means (duty, suffering, purpose, relationships, etc.)
3. For each Gita answer, compute max cosine similarity against each Western school
4. Aggregate by theme and school to produce a convergence heatmap
5. Statistical validation with Welch's t-test and Cohen's d effect sizes

## Directory Structure

```
├── data/
│   ├── raw/
│   │   ├── gita_qa/                  # 18 chapters of Bhagavad Gita Q&A (~12,902 pairs)
│   │   ├── philosophy_corpus/        # Western philosophy sentences (36 authors, 13 schools)
│   │   └── political_thought/        # Political philosophy corpus
│   └── processed/
│       ├── train.jsonl               # Training data (for fine-tuning)
│       └── valid.jsonl               # Validation data
│
├── notebooks/
│   └── cross_tradition_alignment.ipynb   # Full analysis pipeline (reproducible)
│
├── research/
│   └── cross_tradition/
│       ├── convergence_heatmap.png       # Themes × Schools heatmap
│       ├── radar_alignment.png           # Radar chart of top 6 schools
│       ├── embedding_space.png           # UMAP projection of embedding space
│       ├── author_alignment.png          # Top 15 authors bar chart
│       ├── school_alignment_ranking.csv  # School rankings
│       ├── author_alignment_ranking.csv  # Author rankings
│       ├── convergent_pairs.csv          # Top East-West convergent quote pairs
│       ├── significance_tests.csv        # Statistical significance results
│       ├── embeddings/                   # Cached embedding vectors (.npy)
│       └── research_summary.json         # Machine-readable summary of findings
│
└── README.md
```

## Reproducing the Analysis

### Requirements

- Python 3.10+
- Apple Silicon Mac recommended (MLX acceleration) but not required

### Setup

```bash
pip install sentence-transformers scikit-learn matplotlib seaborn pandas numpy tqdm umap-learn scipy
```

### Run

Open and run the notebook end-to-end:

```bash
jupyter notebook notebooks/cross_tradition_alignment.ipynb
```

Embedding generation (~5 min on first run) is cached to `research/cross_tradition/embeddings/`. Subsequent runs load from cache.

## Data Sources

- **Bhagavad Gita Q&A**: 18 chapters of wisdom applied to modern life questions (12,902 pairs)
- **Western Philosophy Corpus**: 333,131 sentences from 36 authors across 13 schools — Plato, Aristotle, Kant, Hegel, Nietzsche, Hume, Spinoza, Marx, Beauvoir, Foucault, Wittgenstein, and others
- **Political Thought**: Additional political philosophy corpus

## Research Outputs

| Output | Description |
|--------|-------------|
| `convergence_heatmap.png` | 12 life themes × 13 Western schools alignment matrix |
| `radar_alignment.png` | Radar chart comparing top 6 schools across all themes |
| `embedding_space.png` | UMAP visualization of Gita + Western philosophy embedding space |
| `author_alignment.png` | Top 15 individual philosophers ranked by alignment |
| `convergent_pairs.csv` | Highest-similarity East-West quote pairs with full context |
| `significance_tests.csv` | Welch's t-test results with Cohen's d effect sizes |

## License

This project is for research and educational purposes.
