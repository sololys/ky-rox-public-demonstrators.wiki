# 🏛️ KY-ROX Public Demonstrators: Verification Portal

Welcome to the **KY-ROX Public Demonstrators** Knowledge Base and Independent Attestation Portal.

* **Repository:** [`sololys/ky-rox-public-demonstrators`](https://github.com/sololys/ky-rox-public-demonstrators)
* **Author:** Marius Egerhei Torjusen (ORCID: [0009-0006-0431-6637](https://orcid.org/0009-0006-0431-6637))
* **Entity:** ReismannPoint Systems AS // Kreativ Systems ([kreativ-systems.org](https://kreativ-systems.org/))
* **Classification:** Public PUNKT Sink // L1 Software Demonstrators (`CLAIM_STATUS=HOLD`)

---

## 🏛️ Epistemic Foundation: Decoupling Capability from Authority

> *The architecture of the KY-ROX demonstrator is predicated upon a singular, uncompromising restriction: the generation of a computational candidate must never be mistaken for a realized consequence. Software possesses an inherent, dangerous tendency to assume that high predictive confidence and rapid execution inherently confer operational authority. To counter this, the framework establishes an absolute epistemic boundary, ensuring that a simulated outcome remains entirely isolated from physical execution. The demonstrator serves as a structural proof of this separation, operating as a deterministic engine where mathematical capability and operational authority are permanently decoupled.*
>
> *This restriction is not enacted as a flexible policy, but as an invariant mathematical law. By strictly enforcing the condition:*
>
> $$\boxed{\mathbf{\text{CANDIDATE\_GENERATION}} \neq \text{REALIZED\_CONSEQUENCE}}$$
>
> *the system ensures that no volume of computational repetition or simulated success can independently bridge the gap into physical reality. Within this architecture, the software is deliberately paralyzed by design. It evaluates states, resolves logical divergence, and identifies adversarial anomalies, yet it possesses zero authority to alter the physical world. It exists in a perpetual state of holding, demanding an external, causal admissibility test before any boundary can be crossed.*
>
> *The spatialization of this trust is formalized through the structural dichotomy of the public reference and the exploratory workspace. The public repository functions strictly as a frozen, immutable sink, an environment entirely stripped of proprietary volatility. It is not a laboratory for active generation, but a finalized ledger designed for third-party attestation. By confining all exposed software to this sterile domain, the architecture protects the volatile edge of private research while providing external auditors with a verifiable, zero-dependency artifact that proves the integrity of the underlying logic.*
>
> *When subjected to execution, the demonstrator reveals its fundamental fail-closed nature. It does not attempt to adapt to structural anomalies or sustain operation through corrupted states. Instead, it moves deterministically through a sequence of divergence checks and baseline reconciliations, culminating in a definitive binary outcome. If an adversarial fork or an irreconcilable state is detected, the framework does not seek repair; it invokes an immediate, unyielding termination. Safety, within this paradigm, is not defined by the ability to maintain continuous operation in the face of uncertainty, but by the absolute, instantaneous capacity to shut the system down.*

```text
PHYSICAL_AUTHORITY     = NONE
OPERATIONAL_AUTHORITY  = NONE
REPOSITORY_STATUS      = HOLD
RELEASE_GATE_STATUS    = OPEN (Bounded Software Only)
```

---

## ⚡ Quickstart: Running the Demonstrator Locally

Clone the repository and run the standalone, zero-dependency fail-closed demonstrator:

```bash
git clone https://github.com/sololys/ky-rox-public-demonstrators.git
cd ky-rox-public-demonstrators
python3 run_demo.py
```

* **Runtime:** `< 0.2 seconds`
* **Requirements:** Standard `python3` with `cryptography` module.
* **Output:** 4 deterministic phases verifying Merkle LCA split-brain resolution and adversarial attack rejection.

---

## 📚 Wiki Navigation

1. **[Brahman.1 Demonstrator Walkthrough](Brahman-1-Demonstrator)**  
   Detailed examination of the 4 execution phases: Canonical baseline, disconnected divergence, Merkle LCA reconciliation (`OPEN`), and fork forgery rejection (`KILL`).

2. **[Third-Party Evaluator Attestation](Third-Party-Attestation)**  
   Formal verification checklist and declaration template for independent evaluators, academic peers, and grant auditors.

3. **[Public Boundary & Claim Doctrine](Public-Boundary-Doctrine)**  
   The **PUNKT // BANE** doctrine, public disclosure restrictions, and the formal definitions of `OPEN`, `HOLD`, and `KILL`.

4. **[Public Microtests](Microtests)**  
   Kernel Drift Observable v0.1: Deterministic synthetic measurement, surface contracts, and pinned SHA-256 checksums.

---

## 🛡️ The PUNKT // BANE Model

| Mode | Public Meaning |
| :--- | :--- |
| **PUNKT** | A frozen, reviewed, and versioned public reference artifact. |
| **BANE** | Exploratory, proprietary, or patent-sensitive work that is **never** hosted in this public repository. |

This repository is a public **PUNKT** sink—not a **BANE** workspace. All material crossing the public boundary is strictly sanitized.
