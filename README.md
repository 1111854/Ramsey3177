# Coupled Overlap Inequalities and a Candidate Improved Upper Bound for Diagonal Ramsey Numbers

**Research manuscript and computational materials**\
**Version:** 15 December 2026

This repository contains a research manuscript proposing a two-reserve
method for diagonal Ramsey numbers, together with LaTeX source files and
computational materials for checking the finite numerical inequalities
used in the argument.

## Research statement

The manuscript proposes the following bound:

\[ R(k,k) `\leq 3.177`{=tex}\^k \]

for all sufficiently large integers (k).

The argument is based on a two-reserve score, a common pivot law, and
coupled overlap inequalities. Its main steps are:

1.  Define a score that grows two monochromatic cliques from a common
    vertex set while maintaining separate reserves for the two colours.
2.  Use maximality and perturbation to obtain uniformity estimates and a
    common pivot distribution.
3.  Correct the two row margins reciprocally and couple the two
    directions of a vertex pair.
4.  Apply a Gram-matrix positivity argument to derive a coupled moment
    inequality.
5.  Combine the two-colour step, stopping-time estimates, and support
    profiles obtained by induction on host order.
6.  Verify the finite scalar and support-profile inequalities using
    rational computational certificates.

The manuscript gives the definitions and analytic arguments. The
accompanying scripts check specified finite inequalities for fixed input
data.

## Repository contents

  -----------------------------------------------------------------------
  File                                Description
  ----------------------------------- -----------------------------------
  `Ramsey3177_Preprint.pdf`           Current PDF manuscript.

  `Ramsey3177_Preprint.tex`           LaTeX source for the manuscript.

  `Ramsey3177_arXiv_source.zip`       Source package prepared for a
                                      possible future arXiv submission.
                                      It contains `main.tex` and an
                                      `anc/` directory with the numerical
                                      data, verification scripts,
                                      checksums, and reproduction notes.
                                      It is a source package, not
                                      evidence that the paper has been
                                      submitted to arXiv.

  `Ramsey3177_certificate.zip`        Reproduction package containing the
                                      numerical data, verification
                                      scripts, checksums, original logs,
                                      and the latest packaging-run
                                      status.
  -----------------------------------------------------------------------

## Reproducing the numerical checks

The certificate scripts require **Python 3.10 or newer** and use only
the Python standard library.

1.  Download and extract `Ramsey3177_certificate.zip`.

2.  Open a terminal in the extracted directory.

3.  Check the data file:

    ``` bash
    sha256sum -c SHA256SUMS
    ```

    The expected SHA-256 digest of `finer.dat` is:

    ``` text
    725327f1df4a68f6903f72a3874b887344e278db50eeddb57151cdab4102f622
    ```

4.  Run the checks with assertions enabled:

    ``` bash
    python3 separate.py
    python3 bernstein.py
    python3 verify.py
    python3 replay.py
    python3 floor_check.py
    ```

    Do not run Python with `-O` and do not set `PYTHONOPTIMIZE`, because
    the verification scripts use assertions.

### What the scripts check

-   `separate.py`: an exact separation example between the earlier and
    coupled moment families.
-   `bernstein.py`: rational Bernstein-coefficient certificates for the
    scalar inequalities in the manuscript.
-   `verify.py`: the main finite support-profile and branch checks.
-   `replay.py`: a separate implementation that checks support-profile
    paths, including local path knots.
-   `floor_check.py`: the lower bound (3.1751) for the fixed formula
    studied in Section 8. This is a limitation of that particular
    formula, **not** a lower bound for Ramsey numbers.
-   `support.py`: shared exact-arithmetic and support-profile routines.
-   `finer.dat`: the fixed support-profile data used by the checks.

The companion reproduction notes list the expected counts and outputs
for each script.

## Verification status

This repository preserves both the supplied original logs and the latest
checks performed while preparing the package. They should not be
conflated.

In the latest packaging run:

-   `separate.py` passed.
-   `floor_check.py` passed.
-   `bernstein.py` passed.
-   `verify.py` printed the SHA-256 digest, all 512 ratio cells, 10,950
    conditional entries, 854,966 path segments, and positive strict
    margins. That run was interrupted by a 15-second execution limit
    before the final bin checks completed.
-   `replay.py` was not rerun during that packaging pass.

The included original logs record successful completions of `verify.py`
and `replay.py`. The latest partial run and the original logs are both
retained in the certificate archive with their separate labels.

The scripts verify the stated finite inequalities for the supplied data.
They do not formally verify the entire analytic proof.

## Research status and scope

The manuscript presents (R(k,k)`\leq 3.177`{=tex}\^k) as a **proposed
bound** in a working research draft. It has not undergone external peer
review or formal verification of the complete proof. The author
information in the current LaTeX source is still a placeholder and must
be replaced with confirmed authorship details before any formal
submission.

The numerical value (3.1751) concerns the fixed formula analysed in
Section 8; it is not a lower bound on (R(k,k)).

## AI assistance

AI systems substantially assisted the development of the mathematical
argument, numerical certificates, and manuscript. The current manuscript
records this contribution in its verification and provenance section.

## References

1.  M. Campos, S. Griffiths, R. Morris, and J. Sahasrabudhe, "An
    exponential improvement for diagonal Ramsey," *Annals of
    Mathematics* **203** (2026), 869--932.
    [doi:10.4007/annals.2026.203.3.4](https://doi.org/10.4007/annals.2026.203.3.4).
2.  P. Balister et al., "Upper bounds for multicolour Ramsey numbers,"
    [arXiv:2410.17197](https://arxiv.org/abs/2410.17197).
3.  G. Chen, Q. Fan, and C. Wang, "A new upper bound for diagonal Ramsey
    numbers (R(n,n)),"
    [arXiv:2612.04894](https://arxiv.org/abs/2612.04894).
4.  Z. Zhao, W. Booth-Clibborn, and C. Schwahn, "A
    ((3.49`\ldots`{=tex})\^k) bound for diagonal Ramsey numbers," 2026.
    The manuscript cites the associated [Lean
    repository](https://github.com/w2ll2am/diagonal-ramsey).

## License

No license is currently included in this repository. Please contact the
author before reusing or redistributing the manuscript, source, or
certificate materials.
