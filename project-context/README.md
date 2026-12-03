# Project Context: IAsLab ORCHID (PDG)

This directory contains the foundational specifications, institutional documentation, system requirements, and technical stack details for the **Degree Project (PDG / Proyecto de Grado)** at Universidad Icesi:
> *"IAsLab ORCHID: Plataforma de Orquestación y Gobernanza de Cargas de IA/ML en la Infraestructura de la Universidad Icesi"*

(Title propagado de ADR-001, 2026-09-12. Former working title: *"Extension of the IAsLab web system: distributed deployment of artificial intelligence models, governance, and infrastructure monitoring."* The project builds the platform; it does not extend a prior system.)

---

## Authors:

This project and thesis is developed by the following students of the **Universidad Icesi**. The degree each author is graduating in matters for the thesis cover page — Juan Jose De La Pava graduates in **two** programmes:

| Author | Degree(s) awarded |
| :--- | :--- |
| Juan Jose De La Pava | Ingeniería Telemática **and** Ingeniería de Sistemas |
| Juan David Pacheco Vargas | Ingeniería Telemática |
| Juan Camilo Melo | Ingeniería Telemática |

> [!NOTE]
> The programme is **Telemática**, not Sistemas, for all three authors (with De La Pava holding both). Earlier drafts of the cover page said "Ingeniero(a) de Sistemas"; that was wrong and has been corrected in `thesis/main.tex`.

## Working Model & Budget

- **Team organisation (confirmed 2026-09-06):** responsibility is **shared, not divided by module**. All three authors take part in implementing the subsystems, running the tests, and writing the document — there is no per-person module ownership. Do not invent a role split.
- **Tutor cadence:** one meeting per week with the tutor, used to review the current iteration's progress and adjust the next one's scope.
- **Scrum roles and backlog (stated by Melo088 2026-11-16):** Scrum is not applied formally, so the Product Owner, Scrum Master and Developer roles are **not assigned** to specific members. The three authors build and prioritize the backlog **jointly**; in the weekly meeting the tutor reviews it, helps delimit the scope of each iteration and gives feedback, which the team implements in the next sprint. The cycle repeats every iteration.
- **Requirements elicitation (stated by the authors 2026-11-15):** requirements were elicited through **meetings**, not interviews or workshops: four sessions between August and September 2026, all attended by the authors. Two with laboratory staff: **2 September 2026** with Prof. Juan Carlos Muñoz Fernández, macro-project director (the Wednesday before the next one; agreed that the hardware limits allow one model per workstation), and **4 September 2026** with Prof. Alejandro Muñoz Bravo (current use of room 104M, inference engine and benchmarking harness; see `documentation.md`). Two with the tutor: **26 August** and **9 September 2026** (scope delimitation; requirements are ordered by priority before proposing the scope cut).
- **Course requirement for PDG I (stated by the authors 2026-09-13; sprint content from `meetings/2026-08-26-tutor-arquitectura.md` [52:07]):** Proyecto de Grado I requires, **at minimum, the anteproyecto and two sprints**. Sprint 1 covers the proposed architecture, data modelling and mockups; sprint 2 delivers the first features of the system.
- **Academic calendar (stated by the authors 2026-09-13):** the project spans two courses. **Proyecto de Grado I** runs from the project start on 10 August 2026 (ADR-008) until **the first days of December 2026**. **Proyecto de Grado II**, in the following semester, runs **from February to May 2027**. The period between the two courses is not part of either.
- **Budget (confirmed 2026-09-06):** the project has **no budget**. It deploys and runs the cluster on hardware already installed in the lab — no new hardware is purchased — and the whole software stack is open source. No money is involved.

## File Overview

| File | Description |
| :--- | :--- |
| [`documentation.md`](./documentation.md) | Official institutional project charter: Problem statement, general and specific objectives, macro-project context, scope boundaries, deliverables, and benefits. |
| [`requirements.md`](./requirements.md) | Detailed functional and non-functional requirements: model deployment and orchestration, reservation-based quotas with role priority, overbooking buffers, SAAMFI RBAC, hardware and workload telemetry, and automated benchmarking. Section 2 groups the requirements under the objective they serve (these may be written into `thesis/`); section 3 holds the `Sin compromiso` requirements, which are built but never written into the document. |
| [`technologies.md`](./technologies.md) | Architectural layers and technology stack: Kubernetes, KubeRay, NVIDIA GPU Operator, the AI Gateway (LiteLLM **not** part of the thesis, see ADR-024; the implementation uses it since 2026-11-14 only for external consumption, a *Sin compromiso* requirement), vLLM, Ollama, llama.cpp, Prometheus, Grafana, Loki, and DCGM exporter. |
| [`formato-anteproyecto.md`](./formato-anteproyecto.md) | The faculty's official *anteproyecto* format: required sections, what each must contain, and maximum lengths. The thesis document's chapter layout derives from this file. |
> `alcance-moscow.md` (the MoSCoW scope ladder) was **deleted on 2026-09-20**; its capabilities were folded into `requirements.md`, which is now the only requirements document.
| [`infraestructura/`](./infraestructura/README.md) | **Proposed infrastructure (v3.1, 2026-10-04).** Every component with its technology, pinned version, purpose, relations and reason, checked against the written thesis (section 6.2) and against official sources, plus the exported diagram pages in `imagenes/`. Editable diagram in Lucidchart. It is the reference for reviewing the code repository (`orchid/backend`); a point becomes a decision when it is recorded there as an ADR. |
| [`ADR.md`](./ADR.md) | **Open-questions register.** Every gap an agent cannot fill without a human decision (missing thresholds, dates, team roles, unverifiable figures) is recorded here with the exact file and marker where it is used, so applying the answer costs a `grep`, not a re-read of the thesis. Entries are **deleted** once resolved — see the usage rules at the top of the file. |
| [`meetings/`](./meetings/README.md) | **Proposed, not established, evidence.** One record per meeting, produced by the `skills/meeting-insights/` skill. A claim here becomes project fact only once a human writes it into `documentation.md`/`requirements.md`/`technologies.md` — see rule 9 of `../CLAUDE.md`. |
