# Diagonal Ramsey Numbers | 对角拉姆齐数（对角拉姆塞数）

## Latest research update: candidate upper bound 3.093152

For the two-colour diagonal Ramsey number $R(k,k)$, the candidate argument gives $R(k,k) \le \lfloor 3.093152^k\rfloor$ for sufficiently large $k$.

**[Read the 3.093152 update](updates/3.093152/README.md) · [Download the proof and exact-arithmetic certificates](updates/3.093152/Ramsey3093152-Public.zip)**

**Status:** The finite certificates passed two independent internal replays. The full proof has not undergone external peer review or complete Lean formalization.

**中文：** 3.093152 是本仓库最新的对角拉姆齐数候选上界。上方链接可查看推导说明、下载证明和精确复算材料。下方保留原 3.177 稿及其复算材料。

---

## Original 3.177 manuscript: Coupled Overlap Inequalities for Diagonal Ramsey Numbers

**A candidate 3.177 bound: manuscript and computational materials**\
**Manuscript version:** 15 December 2026

**Keywords:** diagonal Ramsey numbers, diagonal Ramsey upper bounds, graph Ramsey theory, double book method, coupled moments, exact rational certificates.

## Research statement

For the ordinary two-colour diagonal Ramsey number $R(k,k)$, the manuscript proposes the eventual bound $R(k,k) \le 3.177^k$ for all sufficiently large integers $k$. Here $R(k,k)$ is the least $n$ such that every red/blue edge colouring of the complete graph on $n$ vertices contains a monochromatic clique of size $k$.

**Scope and current status.** This is a candidate argument, not a claim to the best known upper bound. A stronger eventual bound, $R(k,k) \le \lfloor 3.115^k\rfloor$, is available in [Toru Tanaka's Lean 4 formalization](https://github.com/truth-mines/diagonal-ramsey-bound) ([verification receipt](https://isitsolved.com/lean/receipts/c696b7fe686c)). This repository documents reciprocal row-margin correction and coupling the two orientations of a vertex pair before applying Gram positivity. It does not claim priority for the broader two-reserve framework.

**Start here:** [manuscript PDF](Ramsey3177_Preprint.pdf) · [LaTeX source](Ramsey3177_Preprint.tex) · [exact-arithmetic certificate archive](Ramsey3177_certificate.zip).

The argument defines a two-reserve score, uses maximality and perturbation to obtain uniformity and a common pivot distribution, corrects row margins reciprocally, and couples the two directions of a vertex pair. Gram-matrix positivity gives a coupled moment inequality. The proof combines the two-colour step, stopping-time estimates, and support profiles obtained by induction on host order. Exact rational certificates check the finite scalar and support-profile inequalities.

## Repository contents

- [Manuscript PDF](Ramsey3177_Preprint.pdf) and [LaTeX source](Ramsey3177_Preprint.tex).
- [Certificate archive](Ramsey3177_certificate.zip), including data, verification scripts, checksums, original logs and the latest packaging-run status.
- [arXiv source package](Ramsey3177_arXiv_source.zip) for a possible future submission, with main.tex and the anc directory. Its presence is not evidence of an arXiv submission.

## Reproducing the numerical checks

Download and extract the certificate archive. Use Python 3.10 or newer (standard library only). In the extracted directory run:

    sha256sum -c SHA256SUMS
    python3 separate.py
    python3 bernstein.py
    python3 verify.py
    python3 replay.py
    python3 floor_check.py

The expected SHA-256 of finer.dat is 725327f1df4a68f6903f72a3874b887344e278db50eeddb57151cdab4102f622. Do not run Python with -O or PYTHONOPTIMIZE: the scripts use assertions.

- separate.py: exact separation example for the earlier and coupled moment families.
- bernstein.py: rational Bernstein-coefficient certificates.
- verify.py: main finite support-profile and branch checks.
- replay.py: separate implementation checking support-profile paths and local path knots.
- floor_check.py: limitation of the fixed formula in Section 8.
- support.py and finer.dat: shared routines and fixed support-profile data.

See the reproduction notes for expected output and counts.

## Verification status

The latest packaging run passed separate.py, floor_check.py and bernstein.py. verify.py printed the SHA-256 digest, all 512 ratio cells, 10,950 conditional entries, 854,966 path segments, and positive strict margins; a 15-second limit interrupted it before final bin checks finished. replay.py was not rerun during that pass. The included original logs record successful complete runs of verify.py and replay.py. The original and packaging-run logs are labelled separately. These scripts verify specified finite inequalities, not the entire analytic proof.

## Research status and scope

The full analytic argument has not undergone external peer review or been formalized here. The current LaTeX source contains an author placeholder and requires confirmed authorship details before any formal submission. The value $3.1751$ in Section 8 is a limit of the particular formula studied there, not a lower bound on $R(k,k)$.

## AI assistance

AI systems substantially assisted the mathematical argument, numerical certificates and manuscript. The manuscript records this contribution in its verification and provenance section.

## References

1. M. Campos, S. Griffiths, R. Morris, and J. Sahasrabudhe, “An exponential improvement for diagonal Ramsey,” *Annals of Mathematics* **203** (2026), 869–932. [DOI](https://doi.org/10.4007/annals.2026.203.3.4).
2. P. Balister et al., “Upper bounds for multicolour Ramsey numbers,” [arXiv:2410.17197](https://arxiv.org/abs/2410.17197).
3. G. Chen, Q. Fan, and C. Wang, “A new upper bound for diagonal Ramsey numbers $R(n,n)$,” [arXiv:2612.04894](https://arxiv.org/abs/2612.04894).
4. Z. Zhao, W. Booth-Clibborn, and C. Schwahn, “A $(3.49\ldots)^k$ bound for diagonal Ramsey numbers,” 2026. [Associated Lean repository](https://github.com/w2ll2am/diagonal-ramsey).
5. T. Tanaka, [*Eventual Upper Bound for Diagonal Ramsey Numbers* (Lean 4 source)](https://github.com/truth-mines/diagonal-ramsey-bound).

## License

No license is currently included. Please contact the author before reusing or redistributing the manuscript, source, or certificate materials.
