# Hi, I'm Sam 👋

By day I work in operations in wholesale distribution: auditing invoices, chasing down billing discrepancies and making sure things are right before customers are billed. Outside work, I've become hooked on theoretical physics.

I'll be honest about the math: it isn't my strength. What draws me in is the ideas, the questions and what the equations are actually saying about the world. When a concept is explained in plain language, I can usually follow the reasoning, ask the next question and see where I want to go with it. AI gives me a way to explore subjects I couldn't pursue on my own.

So I direct research projects built with AI. AI systems do substantial technical work: the calculations, the formal mathematics and all of the code. My part is the curiosity and the questions, steering the exploration, asking for explanations I can follow, questioning results, insisting on checks, and deciding when something is ready to go further or be published. My day job is about catching errors before they go out, and I hold my research to the same standard: a result isn't done until it has been checked by a system other than the one that produced it.

How a project usually develops:

- **Explore.** I start with an idea or a question and ask Claude to analyze it, then take what comes back to ChatGPT to study it further. I go back and forth between the two, asking questions and working to understand the concepts, until the idea takes shape.
- **Stress-test.** When I feel it has developed enough, I take it to Perplexity for another perspective and a deeper look.
- **Build and check.** If it survives that, it becomes a structured project with fixed roles: Claude builds the code, proofs, papers and release packages; ChatGPT and Perplexity review the work adversarially and can stop a release; and I direct the project, weigh the feedback and decide whether each stage can go ahead. I re-run the main checks on my own PC, and I publish inconclusive results and limitations alongside everything else.

I'm a learner, not an academic or a professional developer, and I'm learning Python so I can follow more of the implementation myself.

![AI-Collaborative](https://img.shields.io/badge/Method-AI--Collaborative_Development-blueviolet?style=for-the-badge)
![Learning Python](https://img.shields.io/badge/Currently_Learning-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Builds Hardware](https://img.shields.io/badge/Also-Builds_His_Own_Hardware-orange?style=for-the-badge)

---

## 🔬 Research: charged spin-3/2 fields

![Papers](https://img.shields.io/badge/papers-3_on_rxiVerse-informational?style=flat-square)
![Status](https://img.shields.io/badge/status-not_peer_reviewed-orange?style=flat-square)
![Review](https://img.shields.io/badge/review-AI_systems_only-lightgrey?style=flat-square)

**The question.** Are the equations for a **charged, massive spin-3/2 (Rarita–Schwinger) field** well-behaved? Physicists have worked on this since the Velo–Zwanziger problem of the 1960s.

### Paper 1: the obstruction ([rarita-schwinger-well-posedness](https://github.com/samderenzis/rarita-schwinger-well-posedness))

[![rxiVerse](https://img.shields.io/badge/rxiVerse-2611.0051-informational?style=flat-square)](https://rxiverse.org/abs/2611.0051)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24413647-blue?style=flat-square)](https://doi.org/10.5281/zenodo.24413647)
![Validator](https://img.shields.io/badge/validator_%2836_checks%29-COMPLETE__PASS-brightgreen?style=flat-square)

It gives a theorem, with a written proof, for one explicit setting: a curved background with a steady magnetic field, at one exact parameter point. In that setting, the equations **cannot have existence, uniqueness and a loss-free energy bound all at once**. The obstruction is an exact, checkable algebraic structure: a Jordan block.

### Paper 2: does it persist? ([paper folder](https://github.com/samderenzis/rarita-schwinger-off-slice-certificates/tree/main/paper_persistence_note_v1_0))

[![rxiVerse](https://img.shields.io/badge/rxiVerse-2612.0001-informational?style=flat-square)](https://rxiverse.org/abs/2612.0001)
[![DOI](https://img.shields.io/badge/certificates_DOI-10.5281%2Fzenodo.24645483-blue?style=flat-square)](https://doi.org/10.5281/zenodo.24645483)

A short follow-up note. It asks what happens away from paper 1's single point, when the charge is varied on its own (off the "Pauli slice"). At four such points, it shows that two of the theorem's hypotheses hold exactly, and keep holding nearby: on small open ranges of the charge, and on a small open region of two parameters with the others fixed. **Whether the theorem itself extends there is stated as an open question, not proved.** Every claim in the note carries a label saying how it was established (exact, numerical or assumed).

### Paper 3: certified Jordan classification at 46 points ([folder](https://github.com/samderenzis/rarita-schwinger-off-slice-certificates/tree/main/P3_paper))

[![rxiVerse](https://img.shields.io/badge/rxiVerse-2612.0022-informational?style=flat-square)](https://rxiverse.org/abs/2612.0022)
[![DOI](https://img.shields.io/badge/release_P3_DOI-10.5281%2Fzenodo.25140919-blue?style=flat-square)](https://doi.org/10.5281/zenodo.25140919)

*Certified Jordan classification at sampled light-cone crossings in a fixed-background, Pauli-coupled charged Rarita–Schwinger model.* Pre-registered, exact arithmetic, the computational stages re-run on my own PC, reviewed by AI systems only.

- **Main result:** at each of 46 fixed parameter points, on both branches (+r and −r), within the admissible domain d₀ ≠ 0, −1 < τ < 1, every admissible simple light-cone crossing has the Jordan structure J₂ ⊕ 3J₁; none is semisimple. This includes b₂ = 1, which the earlier stage S2 left inconclusive.
- **The formulation result C7** (+r at 45 points and −r at 41 only): there, at every admissible covector where the crossing eigenvalue is non-semisimple, no reduction of the eliminated system of the form P₀ + B(k)L(k) is strongly hyperbolic at the frozen base point. It covers only that class of reductions.
- **Not claimed:** anything between the 46 points, at the chart edge τ = ±1, or at higher-multiplicity crossings (reported as observations only).
- **Earlier stages** (2026-12-01 to 12-03), released separately: C26 and the S1 sweep ([P3-S1](https://doi.org/10.5281/zenodo.24732872)), S3 ([P3-S3](https://doi.org/10.5281/zenodo.24766372)), S2 and a note on why the structure appears ([P3-S2](https://doi.org/10.5281/zenodo.24771166)).

### How it was checked

- **Paper 1** grew out of the explore loop above, with overlapping roles; for specific steps one system audited the other. Key lemmas were tested by statement-only blind derivations, with hash-frozen records.
- **Since then the roles are fixed:** Claude builds, ChatGPT and Perplexity review, and I decide. A reviewer's NO-GO stops a release until the problem is fixed and reviewed again (paper 2 and the Paper 3 releases went through this). The reviewers have caught real problems, and they have also been wrong: a review is evidence to weigh, not a verdict.
- Planned checks are written down before they are run (pre-registration), so results can't be chosen after the fact.
- The algebra is checked in exact arithmetic; the certificates are re-checked by an independent verifier.
- Planted-bug and mutation tests confirm that the checks catch faults introduced on purpose.
- I reproduce the main runs on my own machine. Releases are pinned by SHA-256 checksums, and the main ones are archived on Zenodo. Published versions are frozen; corrections go into new versions.
- `COMPLETE_PASS` is the validation suite's own reported status for its 36 checks. It is not a certification of the theorem. Passing tests show the code does what it says; they do not prove the mathematics. AI systems agreeing with each other is not the same as expert review.

### Check it yourself

- Paper 1's exact witness can be checked with Python, with no third-party packages required. The full validator needs a few packages; it took about 3 minutes on my 12-core desktop ([guide](https://github.com/samderenzis/rarita-schwinger-well-posedness/blob/main/RUNNING_THE_VALIDATOR.md)).
- The certificates have their own tests and verifier: [rarita-schwinger-off-slice-certificates](https://github.com/samderenzis/rarita-schwinger-off-slice-certificates) (every release from B0 on archived on [Zenodo](https://doi.org/10.5281/zenodo.24645483); the first release, B6.6.1, predates the archive).
- Earlier exploratory work along the same direction: [rarita-schwinger-off-slice](https://github.com/samderenzis/rarita-schwinger-off-slice).

### Status

- Reviewed by AI systems only.
- **Not reviewed by a human expert, not independently replicated, and not formally machine-verified.**
- Narrow scope: specific settings and parameter points.
- Paper 1 does not say which of the three properties fails, and no broader physical conclusion should be drawn from either paper.
- Feedback from specialists in hyperbolic PDE or higher-spin fields is very welcome.

## 🧠 Exploratory study: physics and the origin of consciousness

[![Repo](https://img.shields.io/badge/repo-physics--of--consciousness-informational?style=flat-square)](https://github.com/samderenzis/physics-of-consciousness)
![Version](https://img.shields.io/badge/working_draft-v1.0.0-lightgrey?style=flat-square)
![Status](https://img.shields.io/badge/status-not_peer_reviewed-orange?style=flat-square)

A separate, exploratory project written with AI ([physics-of-consciousness](https://github.com/samderenzis/physics-of-consciousness)): a workbench that takes one idea about consciousness per page (39 sections, from Orch OR and IIT to near-death reports and hauntings), gives it its strongest version, then says what stands against it and what measurement would settle it. Every claim is labelled as textbook physics, unsettled, or worked out there and untested, and each section has five small Python programs that show both sides.

It is a working draft, not research in the sense of the papers above: not peer reviewed, not a result, and some of its ideas have no evidence either way.

## 🔨 What I build (with AI)

| Area | What that looks like |
|---|---|
| 🔬 **Research verification** | Validation suites, exact-arithmetic checks, hash-pinned archives, mutation tests that confirm the checks catch introduced faults ([rarita-schwinger-well-posedness](https://github.com/samderenzis/rarita-schwinger-well-posedness), [rarita-schwinger-off-slice-certificates](https://github.com/samderenzis/rarita-schwinger-off-slice-certificates)) |
| 🗂️ **Archive tooling** | A checksum-verified sorter for my research archive: every file hashed, downloads checked against a manifest before unpacking, nothing deleted without confirmation |
| 📄 **Data extraction** | Pulling tables out of PDFs into clean, checked datasets (Python) |
| 🧠 **Exploratory study** | One idea per page, every claim labelled and sourced, with small Python models of each side ([physics-of-consciousness](https://github.com/samderenzis/physics-of-consciousness)) |

The code in these projects is written by AI, under my direction and checked the same way.

## 🧭 How I work

- 🔎 For tasks I know firsthand, I use that experience to judge whether an automated result makes sense. In unfamiliar technical work, I ask for explanations and rely on tests and independent cross-checks, not a convincing answer.
- 🧑‍⚖️ Separate roles: the system that builds something doesn't get to approve it
- 📋 Write the plan and the pass/fail checks down first; approving a plan is not the same as approving the work
- ✅ Tests over hope, including deliberately broken inputs that the tests must catch
- 🏷️ Honest labels: every claim says how it was established, and "checked by AI" is never presented as "checked by an expert"
- 🔒 Everything checksummed; published work is frozen and fixed only by new versions
- 📓 Negative results and failed attempts stay on the record

## 📚 Learning

![Python](https://img.shields.io/badge/Python-fundamentals-3776AB?style=flat-square&logo=python&logoColor=white)
![College Coursework](https://img.shields.io/badge/College-transferable_coursework-green?style=flat-square)
![Google Tech Support](https://img.shields.io/badge/Google-Technical_Support_Fundamentals_(completed)-4285F4?style=flat-square&logo=google&logoColor=white)

## 🖥️ Hardware & systems toolbox

![Windows](https://img.shields.io/badge/Windows_11-diagnostics_%26_admin-0078D6?style=flat-square&logo=windows&logoColor=white)
![BIOS](https://img.shields.io/badge/BIOS%2FUEFI-flashing_%26_tuning-critical?style=flat-square)
![Sysinternals](https://img.shields.io/badge/Sysinternals-Process_Explorer-lightgrey?style=flat-square)
![Rufus](https://img.shields.io/badge/Rufus-boot_media-blue?style=flat-square)
![Ubuntu](https://img.shields.io/badge/Ubuntu-past_daily_driver-E95420?style=flat-square&logo=ubuntu&logoColor=white)

Hands-on: two custom AM5 builds (one runs my research validation on a Ryzen 9 9900X), BIOS-level recovery, Event Viewer root-cause diagnosis, manual driver/firmware management, disk sanitization.

## 🌱 Off the clock

Photography · Sci-fi · K-dramas · Music · Cats 🐈

## 📫 Connect

[![Email](https://img.shields.io/badge/Email-waitandhope123%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:waitandhope123@gmail.com)
[![Credly](https://img.shields.io/badge/Credly-verified_credentials-FF6B00?style=flat-square)](https://www.credly.com/users/sam-derenzis)

📍 Chicago area
