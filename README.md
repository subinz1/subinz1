# Hey, I'm Subin George Malana

<p>
  <a href="https://subinz1.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-subinz1.github.io-2dd4bf?style=flat-square&logo=safari&logoColor=white" alt="Portfolio" /></a>
  <a href="https://github.com/pytorch"><img src="https://img.shields.io/badge/PyTorch-Core_Contributor-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" /></a>
  <a href="https://hud.pytorch.org/crcr"><img src="https://img.shields.io/badge/PyTorch_HUD-CRCR_Architect-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch HUD" /></a>
  <a href="https://www.linkedin.com/in/subingeorgemalana"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

**AI Engineer & ML Infrastructure | PyTorch Core Contributor | Red Hat | India**

I build mission-critical infrastructure, developer tooling, and distributed systems for deep learning frameworks. Currently architecting the **Cross-Repository CI Relay (CRCR)** for PyTorch — a fully automated pipeline connecting upstream `pytorch/pytorch` with downstream hardware accelerators, streaming verified operational results back to the [PyTorch CI HUD](https://hud.pytorch.org/crcr).

Explore my personal [Portfolio](https://subinz1.github.io/portfolio/) · read my [Field Notes](https://subinz1.github.io/field-notes/) · inspect [Current Work](now.md) · or view my [Talks](talks.md).

---

### 🚀 Key Engineering Focus

- **[Cross-Repository CI Relay (CRCR)](https://github.com/pytorch/test-infra)** — Designed and built the relay system that connects upstream PyTorch change events to downstream CI across hardware partners (ROCm, RHEL, Intel, Arm). Built the OIDC Callback Lambda, state machine, ClickHouse analytics, and the [PyTorch CI HUD CRCR views](https://hud.pytorch.org/crcr). Co-authored [RFC-0050](https://github.com/pytorch/rfcs/blob/master/RFC-0050-Cross-Repository-CI-Relay-for-PyTorch-Out-of-Tree-Backends.md), [RFC-0054](https://github.com/pytorch/rfcs/blob/master/RFC-0054-HUD-Integration-for-Out-of-Tree-CI-Results.md), and [RFC-0056](https://github.com/pytorch/rfcs/pull/98). **261+ PRs** in `pytorch/test-infra`.
- **PyTorch Core Contributions** — Core compiler, distributed, and operator improvements across `torch.nn`, `torch.distributed`, and test infrastructure. Fixed softplus numerical instability, convolution overflow checks, and out-of-tree backend registration. **129+ PRs** in `pytorch/pytorch`.
- **[RHEL CI & Hermetic Builds](https://github.com/TorchedHat/pytorch-redhat-ci)** — Downstream pipeline building and testing PyTorch nightly in RHEL 9 containers for CPU and CUDA with delta-based test determination (AST call-graph analysis) and zero-network reproducible Linux wheel compilation.
- **[vLLM & Inference Serving](https://github.com/subinz1/vllm-reference-guide)** — Research and production guides on high-throughput LLM serving, PagedAttention, continuous iteration batching, and KV cache memory economics.

---

### 🛠️ Open-Source AI Agent Skills (`SKILL.md`)

Open-standard capabilities for Claude Code, Cursor, Codex CLI, and Cline:

| Skill | Repository | Purpose | Quick Install |
|---|---|---|---|
| 🔒 **TokenLock** | [subinz1/tokenlock-skill](https://github.com/subinz1/tokenlock-skill) | Stops AI agents from hallucinating arbitrary Tailwind brackets (`p-[13px]`) and hardcoded hex colors by enforcing design tokens. Includes `--fix` auto-healing. | `npx skills add subinz1/tokenlock-skill` |
| 🩺 **DiffDoctor** | [subinz1/diffdoctor-skill](https://github.com/subinz1/diffdoctor-skill) | Triage physician for git diffs auditing for the 6 AI review traps: Test Theater, swallowed errors, leaked secrets, and scope creep. | `npx skills add subinz1/diffdoctor-skill` |
| 🔭 **CodeScout** | [subinz1/codescout-skill](https://github.com/subinz1/codescout-skill) | Semantic codebase utility indexer enforcing "Scout First, Code Second" to eliminate code duplication across repositories. | `npx skills add subinz1/codescout-skill` |

---

### 📝 Writing & Talks

- [Inference Serving is an Operational Contract (vLLM & KV Cache)](https://subinz1.github.io/field-notes/vllm-production-serving/) — Technical Field Note
- [Introducing Cross-Repository CI Relay: Scalable CI for PyTorch's Out-of-Tree Backends](https://pytorch.org/blog/introducing-cross-repository-ci-relay-scalable-ci-for-pytorchs-out-of-tree-backends/) — Official PyTorch Blog
- [Scaling PyTorch's Compatibility Promise](talks.md#pytorch-conference-north-america-2026) — PyTorch Conference North America 2026
- [Hermetic PyTorch Builds on RHEL](https://subinz1.github.io/field-notes/hermetic-pytorch-builds/) — Technical Field Note
- [CI Chain of Custody & SLSA Provenance](https://subinz1.github.io/field-notes/ci-chain-of-custody/) — Technical Field Note
- [Browse all 9 Technical Field Notes →](https://subinz1.github.io/field-notes/)

---

### ⚡ Tech Stack

`Python` `C++` `PyTorch` `vLLM` `CUDA / ROCm` `TypeScript` `React/Next.js` `ClickHouse` `AWS Lambda` `DynamoDB` `Docker / Podman` `GitHub Actions` `Terraform`

---

<sub>Open to collaborating on PyTorch, ML infra, GPU serving, and open-source systems. Visit my portfolio at [subinz1.github.io](https://subinz1.github.io/portfolio/).</sub>

