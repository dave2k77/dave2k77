# Davian R. Chin, FIMA

**PhD Researcher, Biomedical Engineering — University of Reading · Brain Embodiment Lab**

Scientific machine learning researcher studying benchmark validity, fractional dynamical systems, and trustworthy statistical inference under contamination, nonstationarity, and heavy tails—paired with open-source, reproducible software and technical curricula.

[Website](https://davianrchin.com/) · [Research Org (`@drc-sciml-research-lab`)](https://github.com/drc-sciml-research-lab) · [ORCID](https://orcid.org/0009-0003-9434-3919) · [LinkedIn](https://www.linkedin.com/in/davianc) · [Email](mailto:d.r.chin@pgr.reading.ac.uk)

---

## Research Focus

1. **Benchmark Validity & Calibration** — Auditing when classical long-range dependence estimators and uncertainty intervals break down under drift, contamination, and heavy tails (*The Variance Trap*, [`lrdbench`](https://github.com/drc-sciml-research-lab/lrdbench)).
2. **Fractional Dynamical Systems & Probabilistic Inference** — Differentiable Caputo/Volterra–Lévy FSDEs, sum-of-exponentials resolvents, and Bayesian inference in JAX and BlackJAX ([`hpfracc`](https://github.com/drc-sciml-research-lab/hpfracc)).
3. **Trustworthy Scientific ML & Neural Evaluation** — Null-relative dependence diagnostics, independent neural-mass out-of-distribution validation, and reproducible research software.

---

## Research Software (`@drc-sciml-research-lab`)

| Repository | Role | Stack | Links |
| :--- | :--- | :--- | :--- |
| [`lrdbench`](https://github.com/drc-sciml-research-lab/lrdbench) | Reproducible benchmarking framework for long-range dependence estimators across synthetic, contaminated, and observational time series | Python | [Website](https://drc-sciml-research-lab.github.io/lrdbench/) · [Docs](https://lrdbench.readthedocs.io) · [DOI](https://doi.org/10.5281/zenodo.20937726) |
| [`hpfracc`](https://github.com/drc-sciml-research-lab/hpfracc) | Differentiable fractional calculus and fractional dynamical systems library for scientific computing | Python / JAX | [Docs](https://drc-sciml-research-lab.github.io/hpfracc/) · [DOI](https://doi.org/10.5281/zenodo.25028960) |
| [`fourier_pino_model`](https://github.com/drc-sciml-research-lab/fourier_pino_model) | Fourier Physics-Informed Neural Operator for 2D heat diffusion | Python / PyTorch | [Repository](https://github.com/drc-sciml-research-lab/fourier_pino_model) |

*(Earlier prototype [`fracres`](https://github.com/drc-sciml-research-lab/fracres) is retained as a historical reference; active fractional dynamics work lives in `hpfracc`.)*

---

## Technical Teaching, Curricula & SciML Tutorials (`@drc-sciml-research-lab`)

- **[`differentiable-probabilistic-programming-curriculum`](https://github.com/drc-sciml-research-lab/differentiable-probabilistic-programming-curriculum)** — Structured JAX & NumPyro curriculum spine, executable notebook laboratories, JSON-schema-validated syllabus metadata, and assessment rubrics.
- **In staging (`sciml-biomedical-workbook`)** — Comprehensive workbook of 8 JAX / BlackJAX / `hpfracc` / `lrdbench` tutorials and 10 biomedical SciML capstone projects (v0.1.0 public release in preparation).

---

## Selected Publications, Talks & Manuscripts in Preparation

### Peer-Reviewed
- D. Batic, D. Chin & M. Nowakowski (2011). *The repulsive nature of naked singularities from the point of view of Quantum Mechanics*. European Physical Journal C, 71, 1624. [doi:10.1140/epjc/s10052-011-1624-3](https://doi.org/10.1140/epjc/s10052-011-1624-3)

### Talks & Posters
- *Trustworthy methods for scientific discovery in critical brain research* — School of Biological Sciences ECR Symposium, University of Reading (July 2026).
- *Fat-tail phenomena and long-memory processes in biological systems* — School of Biological Sciences & Biomedical Engineering Research Conference, University of Reading (2025).

### Manuscripts in Preparation
- *Benchmarking classical memory and scaling estimators under model mismatch and contamination*
- *The Variance Trap: Conservation Laws, Horizon Limits, and Calibration Collapse in Long-Range Dependence Inference*
- *`lrdbench`: A reproducible, mode-aware Python framework for benchmarking long-range dependence estimators*

---

## Technical Stack

- **Scientific ML & Probabilistic Computing:** `Python`, `JAX`, `BlackJAX`, `NumPyro`, `Optax`, `PyTorch`
- **Systems & Engineering:** `C / C++`, `Rust`, `Git`, `CI/CD`
- **Research & Writing:** `LaTeX`, `Markdown`, reproducible experiment manifests, automated verification suites

---

> Independent technical consulting & verification-first engineering: [davianrchin.com/#consulting](https://davianrchin.com/#consulting) · [@neuryte-engineering-lab](https://github.com/neuryte-engineering-lab)

*Research software notice: All biomedical, EEG, and neural-mass software and models maintained here are strictly non-clinical research and training tools, not medical or diagnostic devices.*
