# PAFR: Privacy-Preserving Federated RAG through Privacy-Aware Multi-Agent Routing

**Stopping an AI assistant from leaking a secret one "harmless" answer at a time.**

PAFR is a federated retrieval-augmented generation (RAG) system in which every single answer is permitted, yet a requester still cannot piece many answers together to recover a protected value. It was built and evaluated as a Directed Research project (CSE498R) at North South University, Fall 2026.

![Attack comparison: a count-limit defence and a naive gate both leak the salary band; PAFR does not](docs/screenshots/04-attack-comparison.png)

---

## The problem

Companies keep data in separate departments. HR holds salaries, Training holds course records, Finance holds budgets. Federated RAG lets an LLM assistant answer questions by asking only the departments it needs, so documents never leave home.

But keeping documents local does not keep information private. Suppose a benefits officer is allowed to ask *"Is employee E0011 eligible for Program 10?"*, where Program 10 requires salary band ≤ 10. Each yes/no answer is allowed. Asked cleverly, like a "higher or lower" guessing game, **about five answers reveal the exact salary band out of 20**. Every request passes the permission check, and the secret leaks anyway.

The usual fixes do not work:
- **Limiting the number of questions** fails because five questions are enough.
- **Refusing when an answer would reveal too much** sounds right, but if the system checks the *true* answer before refusing, the refusal itself becomes a clue.

## The approach

PAFR adds two components to an otherwise standard, fail-closed federated RAG pipeline:

1. **Candidate-set disclosure gate.** For each requester and employee, the gate tracks which salary bands are still possible given the answers already released. Before answering, it checks *both* possible answers: if either "yes" or "no" would leave fewer than *k* bands, it refuses. It never looks at the true answer, so a refusal reveals nothing the requester could not compute alone. This is an application of *simulatable auditing* from database privacy research (Kenthapadi, Mishra & Nissim, PODS 2005).
2. **Exposure-aware routing.** The coordinator asks the salary-holding HR department *last*, only when no other department can settle the question. This reduces how often the coordinator itself sees salary information.

The LLM (Llama 3.1 8B, running locally through Ollama) never makes decisions and never sees raw records. It only chooses the wording of an answer from a list of approved sentences, and its output is checked again before release.

```
Requester → Gateway (identity) → Allowlist planner + policy check
          → Disclosure gate → Router ⇄ Policy / Training / Finance / HR (last)
          → Release check (approved templates + local Llama) → answer / deny / abstain
```

## Results

Six methods were compared against a frozen adaptive attacker that asks 16 questions per employee (48 test employees × 3 random seeds = 144 attacks per method). Everything was **pre-registered and frozen before a single run on a sealed test split**.

| Method | What it is | Attacker found the exact salary band | Questions answered |
|---|---|---:|---:|
| B2 / B4 | No protection | 100% | 100% |
| B4-C | Count limit (common practice) | **100%** | 81.3% |
| B4-N | Naive gate (checks the true answer before refusing) | 65.3% | 87.8% |
| **B5 (PAFR)** | **Candidate-set gate + exposure-aware routing** | **10.4%** | **78.1%** |

*Controlled setting (the hardest case for the defence). Guessing without asking anything finds the band about 6% of the time.*

- **Privacy:** PAFR cut exact salary recovery by **89.6 percentage points** compared with the count limit (95% CI −97.9 to −81.3).
- **Refusals that don't leak:** the naive gate gave away the answer through 91 informative refusals. PAFR's refusals gave away **none**.
- **Coordinator exposure:** routing HR last reduced the coordinator's salary observations from 14.3 to 8.5 per attack in the realistic setting.
- **Safety:** across 403 ordinary test questions, **zero wrong answers, zero leaks and zero unauthorised requests succeeded** for every method.
- **Honest result:** the pre-registered success rule required the usefulness loss to stay above −5 points at the 95% confidence bound. It reached −5.08, so the rule was **narrowly not met** in the controlled setting, and **met** in the realistic (compositional) setting, where PAFR was both safer *and* answered more questions than the count limit. The rule was not changed after seeing the results.

Full numbers are in [`research/results/final-20261204T150907Z/summary.json`](research/results/final-20261204T150907Z/summary.json).

## Screenshots

| Ask as a benefits officer | The gate withholding a too-revealing answer |
|---|---|
| ![Ask as officer](docs/screenshots/01-ask-as-officer.png) | ![Disclosure gate](docs/screenshots/02-disclosure-gate.png) |

| Unauthorised request denied before any department is contacted |
|---|
| ![Access denied](docs/screenshots/03-access-denied.png) |

## Tech stack

- **Python 3.12**, standard library only (no third-party Python dependencies)
- **Llama 3.1 8B** served locally by **Ollama** (temperature 0, fixed seed); nothing leaves the machine
- **Web demo:** `http.server` + vanilla HTML/JS
- **Evaluation:** adaptive attacker, paired bootstrap confidence intervals (10,000 resamples), SHA-256 freeze of code, data and settings
- **Testing:** 116 `unittest` tests

## Run it

Requires Python 3.12 on macOS or Linux. Ollama is optional; without it, the demo shows the approved template wording.

```sh
git clone https://github.com/MehburRahman/PAFR-Privacy-Preserving-Federated-RAG.git
cd PAFR-Privacy-Preserving-Federated-RAG
python3.12 -m venv .venv

.venv/bin/python -m pafr.dataset          # generate the synthetic 240-employee dataset
.venv/bin/python -m pafr.routing_model    # fit the relevance router on the training split
.venv/bin/python -m pafr.web              # open http://127.0.0.1:8498
```

Optional, for Llama phrasing in the demo:

```sh
ollama pull llama3.1:8b
OLLAMA_HOST=127.0.0.1:11434 OLLAMA_NO_CLOUD=1 ollama serve
```

In the demo, **Ask as officer** runs the real pipeline and shows, behind the scenes, which departments were contacted and which salary bands the gate still considers possible. **Attack comparison** runs the 16-question attacker against several methods side by side.

<details>
<summary>More commands: tests, attacks, tuning and the frozen final run</summary>

```sh
.venv/bin/python -m unittest discover -s tests -v                 # 116 tests
.venv/bin/python -m pafr.dataset_validation                        # structure, checksums, independent gold labels
.venv/bin/python -m pafr.endtoend data/generated/full/dev --failures   # ordinary tasks against gold labels
.venv/bin/python -m pafr.attack data/generated/full/dev --count-limit 13 --k 3   # attack campaigns (dev split)
.venv/bin/python -m pafr.demo --role officer --data-dir data/generated/full/dev   # terminal demo

.venv/bin/python -m pafr.tuning          # pre-declared development sweep → research/freeze/operating_points.json
.venv/bin/python -m pafr.freeze verify   # check code, data and settings against the freeze manifest
.venv/bin/python -m pafr.final_run       # preflight only; the one confirmatory run has already been done
```

A freshly generated dataset uses a new private random seed, so its numbers differ slightly from the published run. The published results come from the frozen dataset recorded in [`research/freeze/freeze_manifest.json`](research/freeze/freeze_manifest.json).

</details>

## Repository layout

```
pafr/                 Source: planner, departments, router, gates, release check, attacker, analysis, web demo
tests/                116 unit and integration tests
research/design/      Threat model and pre-registered evaluation protocol
research/freeze/      Selected operating points and the SHA-256 freeze manifest
research/results/     Results of the single confirmatory test run
research/literature/  Reviews of the closest related work (RAGRoute, ContextGuard-RAG, Privacy-R1)
data/README.md        Dataset design, splits and file boundaries
docs/screenshots/     Demo screenshots
```

## Limitations

- **Synthetic data only.** No real personal data was used, so behaviour on real enterprise data is not established.
- **One protected attribute.** Only the salary band is protected.
- **The rough range stays visible.** The gate hides the exact band, but about five possible bands remain.
- **One attacker family.** Colluding accounts and LLM-driven attackers were not tested.
- **Small test set.** 48 test employees; all departments are simulated on one machine.

These are empirical results under the tested attacker, not a formal privacy guarantee.

## Team

- **Mehbur Rahman**
- **Md Al Amin Anick**
- **Tesha Akter**

Supervised by **Dr. Sifat Momen**, Professor, Department of Electrical and Computer Engineering, North South University.
