# HYPERION
### Intelligent Scientific Experimentation & Optimisation Engine

*Learning what to experiment with next, under uncertainty and limited resources.*

![Phase](https://img.shields.io/badge/phase-0%20of%209-blue)
![Compute](https://img.shields.io/badge/compute-CPU%20only-green)
![Status](https://img.shields.io/badge/status-research%20foundation-orange)

> Research in progress. Novelty, performance and publication readiness remain unverified.

## Vision and goals

HYPERION is a research-first AI/ML engine for sequential selection of expensive scientific experiments under resource constraints.

- Produce a credible research paper supported by controlled experiments and statistical evidence.
- Investigate an original, lightweight acquisition algorithm.
- Build a recruiter-worthy flagship project demonstrating mathematical ML, research engineering and full-stack development.
- Maintain CPU-only feasibility and intermediate undergraduate difficulty.
- Ensure reproducibility, scientific integrity and transparent reporting of negative results.

## Research scope

Bayesian optimisation, Gaussian processes, active learning, cost-aware acquisition functions, uncertainty quantification and sequential experimental design.

The provisional method, **HYPERION-CA (Calibrated, Cost-Aware Acquisition)**, combines calibrated expected improvement, risk-adjusted cost estimates, budget-dependent cost weighting and estimated affordability. These components have prior art; novelty must be established before implementation.

| ID | Research question |
|---|---|
| RQ1 | Does calibrated cost-aware acquisition reduce regret under matched budgets? |
| RQ2 | Does cost calibration reduce budget violations? |
| RQ3 | How does objective–cost correlation affect performance? |
| RQ4 | Can lightweight acquisition compete with multi-step methods at lower CPU cost? |
| RQ5 | Under which conditions does HYPERION fail? |

## Master roadmap

| Phase | Milestone | Deliverables | Acceptance gate |
|---|---|---|---|
| 0 | Research Foundation | Literature matrix, novelty audit, hypotheses, dataset audit, experimental protocol | Defensible research scope and approved protocol |
| 1 | Mathematical Foundation | GP regression, kernels, posterior inference, acquisition and calibration | Numerical and mathematical correctness |
| 2 | Experimental Environment | Synthetic benchmarks, dataset adapters, cost scenarios, budget simulator | Reproducible, leakage-free environments |
| 3 | Baseline Algorithms | Random, Sobol, EI, UCB, EI per cost, cost cooling, advanced comparator | Fair baseline validation |
| 4 | HYPERION Intelligence Engine | Candidate acquisition, calibration, affordability and ablations | Numerical stability and pilot validation |
| 5 | Research Experimentation | Repeated trials, sensitivity analysis, ablations, statistics, figures | Frozen protocol executed and results audited |
| 6 | Backend Architecture | FastAPI, orchestration, persistence and API contracts | Integration and reproducibility tests |
| 7 | Interactive Scientific Workspace | Guided workflow, premium UI, interactive 3D mathematical surfaces, uncertainty and comparison views | Usability, accessibility and visual validation |
| 8 | Validation & Deployment | Security, performance, CI, deployment and documentation | Release acceptance tests |
| 9 | Research Publication | Manuscript, references, supplementary material and reproducibility package | Evidence-backed submission-ready draft |

**Current phase: 0.** Provisional schedule: 12 weeks, subject to findings and CPU profiling. Do not implement the optimisation engine before research validation.

## Experimental methodology

### Candidate benchmarks

- Synthetic: Forrester, Branin, Goldstein–Price, Hartmann, Rosenbrock, Ackley, Rastrigin.
- ML: selected HPOBench and YAHPO Gym tasks.
- Scientific: CIBO reaction datasets and selected materials datasets, subject to licensing, schema and cost-provenance audits.

Evaluate uniform, positively correlated, negatively correlated and independent cost landscapes, observation noise and model misspecification. Clearly distinguish synthetic costs from recorded or estimated real-world costs.

### Baselines

Random search, Sobol sampling, GP-EI, GP-UCB, EI per unit cost, cost cooling, calibrated EI per cost and a budgeted multi-step comparator on a predefined feasible subset.

### Evaluation and hypotheses

Test whether the candidate reduces final simple regret, cost to target and budget violations, improves predictive calibration and reduces decision latency relative to multi-step methods. These are hypotheses, not established results.

- Primary metric: final simple regret under matched budgets.
- Secondary: cost to target, budget violations, convergence versus expenditure, predictive coverage, CRPS, interval width, CPU latency and peak memory.
- Pilot: 5–10 seeds; final target: at least 30 paired seeds per configuration, subject to pilot analysis.
- Matched initial designs, frozen configurations, 95% confidence intervals, paired tests, effect sizes and Holm correction.
- Separate development and final evaluation tasks; report negative results and prevent unfair gains from over-budget evaluations.
- Ablate calibration, risk-adjusted costs, affordability and cost cooling independently.

## Proposed architecture

```mermaid
flowchart TD
 A[Experiment environment] --> B[Objective GP]
 A --> C[Cost GP]
 B --> D[Sequential uncertainty calibration]
 C --> D
 D --> E[Budget-aware acquisition]
 E --> F[Select experiment]
 F --> G[Observe outcome and cost]
 G --> A
```

The research engine remains independent of the API and frontend, with a reproducible CLI.

## Technology stack

| Layer | Proposed technologies |
|---|---|
| Research | Python, NumPy, SciPy, scikit-learn |
| Reference methods | BoTorch, GPyTorch |
| Analysis | Pandas, Statsmodels, Matplotlib, Plotly |
| Testing | Pytest, GitHub Actions |
| Backend | FastAPI |
| Frontend | Next.js, TypeScript, React Three Fiber, Three.js, Motion |

Initial targets: CPU only, 8 GB RAM, 1–10 dimensions, up to 200 observations per run, subject to profiling.

## Planned repository structure

```text
research/       Literature, novelty audit, mathematics and protocol
paper/          Manuscript, references and supplementary material
src/hyperion/   Independent research engine
datasets/       Dataset metadata and adapters
experiments/    Experiment runners
configs/        Versioned configurations
results/        Research outputs
notebooks/      Exploratory analysis
tests/          Numerical and integration tests
backend/        API and orchestration
frontend/       Scientific workspace
docs/           Architecture and reproducibility guides
```

Directories are planned, not yet implemented.

## Scientific workspace vision

A premium professional computational laboratory with guided experiment design, interactive 3D objective and acquisition surfaces, uncertainty visualisation, algorithm comparison, reproducibility exports and cinematic transitions supporting scientific comprehension. Accessible navigation, reduced-motion support and mobile responsiveness are required. Frontend work is deferred until Phase 7.

## Foundational reading

- Jones et al. (1998), Efficient Global Optimization of Expensive Black-Box Functions.
- Rasmussen and Williams (2006), [Gaussian Processes for Machine Learning](https://gaussianprocess.org/gpml/).
- Frazier (2018), [A Tutorial on Bayesian Optimization](https://arxiv.org/abs/1807.02811).
- Lee et al. (2021), [A Nonmyopic Approach to Cost-Constrained Bayesian Optimization](https://proceedings.mlr.press/v161/lee21a.html).
- Deshpande et al. (2024), [Online Calibrated and Conformal Prediction Improves Bayesian Optimization](https://proceedings.mlr.press/v238/deshpande24a.html).

Starter bibliography only; comprehensive source and novelty audit pending.

## Research status

- [x] Preliminary research direction and roadmap
- [ ] Comprehensive literature and novelty audit
- [ ] Dataset licensing and cost-provenance audit
- [ ] Final mathematical formulation and experimental protocol
- [ ] Baseline and proposed algorithm implementation
- [ ] Experimental results and statistical validation
- [ ] Application development and deployment
- [ ] Manuscript and reproducibility package

No experimental performance claims are made. Publication acceptance is not guaranteed.

## Author

[@axel4u](https://github.com/axel4u)

License and publication policy pending selection.
