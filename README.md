<h1 align="center">Kiril Klein</h1>
<h3 align="center">ML Engineer · NLP & LLMs · Causal Inference · PhD</h3>

<p align="center">
  <strong><a href="https://kirilklein.github.io/">kirilklein.github.io →</a></strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kiril-klein-phd-574809211" title="LinkedIn Profile"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://scholar.google.com/citations?user=8k9TwncAAAAJ&hl=en&oi=ao" title="Google Scholar Profile"><img src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white" alt="Google Scholar"></a>
  <a href="mailto:kiril.vadimovic.klein@gmail.com" title="Email"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I build ML systems from research to production. At Aiomic, I designed and built the ML system for clinical document analysis from scratch. During my PhD at the University of Copenhagen, I developed transformer-based methods for causal inference using health records from more than 2 million patients.

---

## Selected projects

### BONSAI & BONSAI Causal

I’m the main developer of BONSAI, a framework for training and evaluating transformers on electronic health records, and BONSAI Causal, its extension for estimating treatment effects. Together they cover the workflow from preparing longitudinal patient records to training models for clinical prediction and using their predictions to estimate treatment effects.

[BONSAI source](https://github.com/FGA-DIKU/BONSAI) · [BONSAI Causal source](https://github.com/kirilklein/bonsai-causal)

### CausalEstimate

I built CausalEstimate so researchers can estimate treatment effects using propensity scores and outcome predictions from models they’ve already fitted. The Python library takes those predictions as columns in a pandas DataFrame and supports doubly robust estimation, matching and bootstrap confidence intervals.

[Documentation](https://kirilklein.github.io/CausalEstimate/) · [Source](https://github.com/kirilklein/CausalEstimate)

### Causal Sandbox

I built Causal Sandbox to teach causal inference through experiments you can run in your browser. Change how treatment is assigned in a simulated population, then compare six estimators against the known treatment effect.

[Try it](https://kirilklein.github.io/causal-sandbox/) · [Source](https://github.com/kirilklein/causal-sandbox)

## Upstream contributions

**statsmodels** merged four of my contributions to treatment-effect estimation, covering diagnostics, additional estimands and numerical correctness. [View merged pull requests](https://github.com/statsmodels/statsmodels/pulls?q=is%3Apr+author%3Akirilklein+is%3Amerged)

## Work

- **Machine Learning Engineer, [Aiomic](https://www.aiomic.com/)** (Copenhagen, started 2025). I brought a clinical NLP workflow into production that combines gradient boosting, fine-tuned encoder transformers and LLMs. Specialists can review the document excerpts that support each prediction.
- **PhD, University of Copenhagen** (2022–2026). I developed methods for drug-safety screening in PHAIR, a project involving the Danish Medicines Agency. [Read the PhD thesis](https://kirilklein.github.io/assets/Kiril_Klein_PhD_Thesis.pdf).

## Selected publications

- **[CORE-BEHRT: A Carefully Optimized and Rigorously Evaluated BEHRT](https://proceedings.mlr.press/v252/odgaard24a.html)**. MLHC 2024 (PMLR vol. 252), joint first author. Outperformed the baseline on 24 of 25 clinical prediction tasks.
- **[MEDS — An Emerging Data Standard and Ecosystem for Health AI Research](https://doi.org/10.1056/AIra2501253)**. NEJM AI, 2026, co-author.
- **[BONSAI: A framework for processing and analysing Electronic Health Records (EHR) data using transformer-based models](https://doi.org/10.21105/joss.08869)**. Journal of Open Source Software, 2025, co-author.

Full list on [Google Scholar](https://scholar.google.com/citations?user=8k9TwncAAAAJ&hl=en&oi=ao).

---

<p align="center">
  <sub>Python · PyTorch / Lightning · Hugging Face Transformers · scikit-learn · Hydra · Dask · Docker · Azure ML · GitHub Actions</sub>
</p>

<p align="center">
  <sub>Some professional work lives under my work account, <a href="https://github.com/kvk-cmd">@kvk-cmd</a>.</sub>
</p>
