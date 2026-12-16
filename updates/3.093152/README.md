# Diagonal Ramsey upper bound: 3.093152 research candidate

**Research update (2026-12-16).** This is a separate version. The repository's original 3.177 manuscript and accompanying files are unchanged.

The proposed argument gives, for ordinary two-colour diagonal Ramsey numbers and sufficiently large integers k,

```
log R(k,k) <= 1.1291905 k + O(1),
R(k,k) <= floor(3.093152^k).
```

The finite certificate uses exact rational inequalities. Two independently implemented internal checkers covered 40 new whole-plane inequalities and 2,324 final price inequalities; the archive contains both checkers, their logs, and the inherited analytic arguments and certificates. It also records three counterexamples to an initial certificate and their repairs, so the initial version should not be used.

**Verification scope.** This is an AI-assisted research candidate with internal cross-checks. The analytic proof has not undergone external peer review or a complete Lean formalization. The finite checkers do not by themselves prove the analytic argument. There is no claim of a world record or of priority.

## Files and replay

- [Proof and reproducibility package](Ramsey3093152-Public.zip)
- [Upstream MIT notice](THIRD_PARTY_TANAKA_MIT.txt), also included in the ZIP

SHA-256 of the public ZIP: `52f8723b2d0a706705fe6edf94b48923f1d6ac98cbe5d8cf5b0f9d945edcdaaa`.

Extract it and start with `README.md` inside the ZIP. Run with Python 3.10+ and assertions enabled. After checking the inherited parts as described in the nested READMEs:

```sh
sha256sum -c SHA256SUMS
python -BI CheckMenu.py
python -BI CheckMenuJoint.py Ramsey3093158-Secant.zip CheckMenu.py
python -BI CheckRepair.py CheckMenu.py
python -BI AuditMenu.py CheckMenu.py
python -BI AuditMenuJoint.py Ramsey3093158-Secant.zip CheckMenu.py CheckMenuJoint.py
```

The public package omits exploratory notes unrelated to the proof of this bound. The affected archives were repacked and their fingerprints updated; the final support, price and coverage checks were rerun on this public package.

## Attribution

The argument builds on the two-reserve method and initial non-diagonal support data from [Toru Tanaka's Lean project](https://github.com/truth-mines/diagonal-ramsey-bound/tree/d4c86f1d9d70b650e6f0175f1dd542f06734247d); its MIT copyright and license notice are preserved. That project does not formally verify this 3.093152 argument.

## 中文摘要

这次单独公开 **3.093152 候选上界**的推导、精确复算脚本和日志。修正版通过两套内部复算；未经过外部同行评审或全文 Lean 验证。这里没有宣称已证明底数极限，也不改动原 3.177 稿。
