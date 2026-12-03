# Hi, I'm Sam 👋

**I direct research and software projects built with AI, and I check everything before it goes public.** My background is in operations and business systems, where checking records, investigating discrepancies and working through exceptions are part of the job. I bring that habit to AI work: a result isn't done until it has been checked by someone other than the one who produced it.

I'm not a mathematician. I set the questions and goals, decide what is in scope, and approve each stage. One AI system (Claude) builds: code, proofs, papers and release packages. Others (ChatGPT, Perplexity) review that work adversarially and can stop a release. I re-run every check on my own PC, ask for explanations I can follow, and publish only what has passed. I'm learning Python so I can take on more of the implementation myself.

![AI-Collaborative](https://img.shields.io/badge/Method-AI--Collaborative_Development-blueviolet?style=for-the-badge)
![Learning Python](https://img.shields.io/badge/Currently_Learning-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Builds Hardware](https://img.shields.io/badge/Also-Builds_His_Own_Hardware-orange?style=for-the-badge)

---

## 🔬 Research: charged spin-3/2 fields

![Papers](https://img.shields.io/badge/papers-2_on_rxiVerse-informational?style=flat-square)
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

### In progress: Paper 3, Phase 1 ([folder](https://github.com/samderenzis/rarita-schwinger-off-slice-certificates/tree/main/P3_phase1))

Two pre-registered computations extend paper 2: an exact classification along the whole real crossing curve at one setting (within the region studied), and a sweep at 37 sampled parameter settings. Every classified simple crossing has the Jordan structure J₂ ⊕ 3J₁. The multiple-root crossings are also classified, including the J₃ ⊕ 3J₁ off-slice triple crossings. Both use exact arithmetic and were reproduced on my own PC; they have been reviewed by AI systems only. **Nothing is claimed between the sampled settings, and there is no paper yet.** A third step (S3) varied one fixed coefficient of the coupling: among the 9 values tested, the method's required constant-matrix divergence identity existed only at the value used in the paper. As a result, the Jordan-structure question could not be evaluated at the other 8 values ([release P3-S3](https://doi.org/10.5281/zenodo.24766372)). A fourth step (S2) repeated the classification for the +r branch at 9 pre-registered points in the background parameter b₂ and the mass: at 8 of them every simple crossing on the whole real crossing curve within the region studied (d₀ ≠ 0, |τ| < 1) again has the structure J₂ ⊕ 3J₁, and one setting could not be settled by the method ([release P3-S2](https://doi.org/10.5281/zenodo.24771166)). A short note explains why this structure appears: at a simple crossing, it is equivalent to one coupling term being non-zero.

### How it was checked

- **Paper 1** grew out of back-and-forth work between me, Claude and ChatGPT, with overlapping roles; for specific steps one system audited the other. Key lemmas were tested by statement-only blind derivations, with hash-frozen records.
- **Since then the roles are fixed:** Claude builds, ChatGPT and Perplexity review, and I decide. A reviewer's NO-GO stops a release until the problem is fixed and reviewed again (paper 2 itself went through this).
- Planned checks are written down before they are run (pre-registration), so results can't be chosen after the fact.
- The algebra is checked in exact arithmetic; the certificates are re-checked by an independent verifier.
- Planted-bug and mutation tests confirm that the checks catch faults introduced on purpose.
- I reproduce the main runs on my own machine. Releases are pinned by SHA-256 checksums, and the main ones are archived on Zenodo. Published versions are frozen; corrections go into new versions.
- `COMPLETE_PASS` is the validation suite's own reported status for its 36 checks. It is not a certification of the theorem. Passing tests show the code does what it says; they do not prove the mathematics. AI systems agreeing with each other is not the same as expert review.

### Check it yourself

- Paper 1's exact witness can be checked with Python, with no third-party packages required. The full validator needs a few packages; it took about 3 minutes on my 12-core desktop ([guide](https://github.com/samderenzis/rarita-schwinger-well-posedness/blob/main/RUNNING_THE_VALIDATOR.md)).
- The certificates have their own tests and verifier: [rarita-schwinger-off-slice-certificates](https://github.com/samderenzis/rarita-schwinger-off-slice-certificates) (releases B0 and B1 archived on [Zenodo](https://doi.org/10.5281/zenodo.24645483)).
- Earlier exploratory work along the same direction: [rarita-schwinger-off-slice](https://github.com/samderenzis/rarita-schwinger-off-slice).

### Status

- Reviewed by AI systems only.
- **Not reviewed by a human expert, not independently replicated, and not formally machine-verified.**
- Narrow scope: specific settings and parameter points.
- Paper 1 does not say which of the three properties fails, and no broader physical conclusion should be drawn from either paper.
- Feedback from specialists in hyperbolic PDE or higher-spin fields is very welcome.

## 🔨 What I build (with AI)

| Area | What that looks like |
|---|---|
| 🔬 **Research verification** | Validation suites, exact-arithmetic checks, hash-pinned archives, mutation tests that confirm the checks catch introduced faults ([rarita-schwinger-well-posedness](https://github.com/samderenzis/rarita-schwinger-well-posedness), [rarita-schwinger-off-slice-certificates](https://github.com/samderenzis/rarita-schwinger-off-slice-certificates)) |
| 🗂️ **Archive tooling** | A checksum-verified sorter for my research archive: every file hashed, downloads checked against a manifest before unpacking, nothing deleted without confirmation |
| 📄 **Data extraction** | Pulling tables out of PDFs into clean, checked datasets (Python) |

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
