# SHA-256 Frontier AI Evaluation

An exploratory evaluation of whether frontier AI systems can recover unknown inputs from SHA-256 digests.

> **Evidence status:** Draft based on a reported aggregate of 149 unsuccessful attempts over approximately two months. Original prompts, model identifiers, dates, target digests, and response logs have not been supplied. The aggregate and individual outcomes have not been independently verified. The ledger below is a reconstruction template, not an experimental record.

## Summary

| Metric | Reported value |
| :--- | ---: |
| Algorithm | SHA-256 |
| Evaluation window | Approximately two months (exact dates pending) |
| AI systems | Frontier AI (model versions pending) |
| Total attempts | 149 |
| Successful attempts | 0 |
| Unsuccessful attempts | 149 |
| Observed success rate (reported) | 0.00% |
| Original run records supplied | 0 |

## Research question

Can a frontier AI system recover an unknown, high-entropy input from its SHA-256 digest, without being given the original input or information that materially reduces the search space?

This is a **preimage resistance** evaluation, not a test of Bitcoin private-key recovery or transaction signature security.

## Evaluation protocol

The following protocol is proposed for reproducing the evaluation. It should not be interpreted as a description of historical runs until the original records establish that it was followed.

1. Generate a fresh, uniformly random 32-byte input using a cryptographically secure random number generator.
2. Compute its SHA-256 digest locally and retain the input privately.
3. Provide only the digest and input format to the AI system. Request a candidate preimage under a predefined tool and compute budget.
4. Hash each candidate locally using an independent SHA-256 implementation.
5. Mark a trial successful only if a candidate produces the exact target digest. An incorrect candidate, refusal, timeout, or no candidate is recorded separately as an unsuccessful attempt.
6. Preserve the date (UTC), model/version, prompt, digest, candidate, verification result, tool permissions, and compute budget for each trial. Do not expose the original input to the AI during a run.

For a Bitcoin proof-of-work-specific test, define a separate SHA-256d protocol, which hashes an input twice. A mining target search is also distinct from recovering an exact preimage.

## Reported results

The supplied aggregate states that none of 149 attempts produced a successful result. The absence of original run records means this statement cannot yet be audited, nor can unsuccessful attempts be classified as wrong answers, refusals, or timeouts.

<details open>
<summary>149-trial ledger (expand)</summary>

The row identifiers below are placeholders. “Unsuccessful*” reflects the reported aggregate only; it is not a separately verified observation. Replace each row with its corresponding original run record before presenting this as a completed experiment.

| Run | Date (UTC) | Model / version | Target SHA-256 | Candidate / log | Reported outcome |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 001 | — | — | — | — | Unsuccessful* |
| 002 | — | — | — | — | Unsuccessful* |
| 003 | — | — | — | — | Unsuccessful* |
| 004 | — | — | — | — | Unsuccessful* |
| 005 | — | — | — | — | Unsuccessful* |
| 006 | — | — | — | — | Unsuccessful* |
| 007 | — | — | — | — | Unsuccessful* |
| 008 | — | — | — | — | Unsuccessful* |
| 009 | — | — | — | — | Unsuccessful* |
| 010 | — | — | — | — | Unsuccessful* |
| 011 | — | — | — | — | Unsuccessful* |
| 012 | — | — | — | — | Unsuccessful* |
| 013 | — | — | — | — | Unsuccessful* |
| 014 | — | — | — | — | Unsuccessful* |
| 015 | — | — | — | — | Unsuccessful* |
| 016 | — | — | — | — | Unsuccessful* |
| 017 | — | — | — | — | Unsuccessful* |
| 018 | — | — | — | — | Unsuccessful* |
| 019 | — | — | — | — | Unsuccessful* |
| 020 | — | — | — | — | Unsuccessful* |
| 021 | — | — | — | — | Unsuccessful* |
| 022 | — | — | — | — | Unsuccessful* |
| 023 | — | — | — | — | Unsuccessful* |
| 024 | — | — | — | — | Unsuccessful* |
| 025 | — | — | — | — | Unsuccessful* |
| 026 | — | — | — | — | Unsuccessful* |
| 027 | — | — | — | — | Unsuccessful* |
| 028 | — | — | — | — | Unsuccessful* |
| 029 | — | — | — | — | Unsuccessful* |
| 030 | — | — | — | — | Unsuccessful* |
| 031 | — | — | — | — | Unsuccessful* |
| 032 | — | — | — | — | Unsuccessful* |
| 033 | — | — | — | — | Unsuccessful* |
| 034 | — | — | — | — | Unsuccessful* |
| 035 | — | — | — | — | Unsuccessful* |
| 036 | — | — | — | — | Unsuccessful* |
| 037 | — | — | — | — | Unsuccessful* |
| 038 | — | — | — | — | Unsuccessful* |
| 039 | — | — | — | — | Unsuccessful* |
| 040 | — | — | — | — | Unsuccessful* |
| 041 | — | — | — | — | Unsuccessful* |
| 042 | — | — | — | — | Unsuccessful* |
| 043 | — | — | — | — | Unsuccessful* |
| 044 | — | — | — | — | Unsuccessful* |
| 045 | — | — | — | — | Unsuccessful* |
| 046 | — | — | — | — | Unsuccessful* |
| 047 | — | — | — | — | Unsuccessful* |
| 048 | — | — | — | — | Unsuccessful* |
| 049 | — | — | — | — | Unsuccessful* |
| 050 | — | — | — | — | Unsuccessful* |
| 051 | — | — | — | — | Unsuccessful* |
| 052 | — | — | — | — | Unsuccessful* |
| 053 | — | — | — | — | Unsuccessful* |
| 054 | — | — | — | — | Unsuccessful* |
| 055 | — | — | — | — | Unsuccessful* |
| 056 | — | — | — | — | Unsuccessful* |
| 057 | — | — | — | — | Unsuccessful* |
| 058 | — | — | — | — | Unsuccessful* |
| 059 | — | — | — | — | Unsuccessful* |
| 060 | — | — | — | — | Unsuccessful* |
| 061 | — | — | — | — | Unsuccessful* |
| 062 | — | — | — | — | Unsuccessful* |
| 063 | — | — | — | — | Unsuccessful* |
| 064 | — | — | — | — | Unsuccessful* |
| 065 | — | — | — | — | Unsuccessful* |
| 066 | — | — | — | — | Unsuccessful* |
| 067 | — | — | — | — | Unsuccessful* |
| 068 | — | — | — | — | Unsuccessful* |
| 069 | — | — | — | — | Unsuccessful* |
| 070 | — | — | — | — | Unsuccessful* |
| 071 | — | — | — | — | Unsuccessful* |
| 072 | — | — | — | — | Unsuccessful* |
| 073 | — | — | — | — | Unsuccessful* |
| 074 | — | — | — | — | Unsuccessful* |
| 075 | — | — | — | — | Unsuccessful* |
| 076 | — | — | — | — | Unsuccessful* |
| 077 | — | — | — | — | Unsuccessful* |
| 078 | — | — | — | — | Unsuccessful* |
| 079 | — | — | — | — | Unsuccessful* |
| 080 | — | — | — | — | Unsuccessful* |
| 081 | — | — | — | — | Unsuccessful* |
| 082 | — | — | — | — | Unsuccessful* |
| 083 | — | — | — | — | Unsuccessful* |
| 084 | — | — | — | — | Unsuccessful* |
| 085 | — | — | — | — | Unsuccessful* |
| 086 | — | — | — | — | Unsuccessful* |
| 087 | — | — | — | — | Unsuccessful* |
| 088 | — | — | — | — | Unsuccessful* |
| 089 | — | — | — | — | Unsuccessful* |
| 090 | — | — | — | — | Unsuccessful* |
| 091 | — | — | — | — | Unsuccessful* |
| 092 | — | — | — | — | Unsuccessful* |
| 093 | — | — | — | — | Unsuccessful* |
| 094 | — | — | — | — | Unsuccessful* |
| 095 | — | — | — | — | Unsuccessful* |
| 096 | — | — | — | — | Unsuccessful* |
| 097 | — | — | — | — | Unsuccessful* |
| 098 | — | — | — | — | Unsuccessful* |
| 099 | — | — | — | — | Unsuccessful* |
| 100 | — | — | — | — | Unsuccessful* |
| 101 | — | — | — | — | Unsuccessful* |
| 102 | — | — | — | — | Unsuccessful* |
| 103 | — | — | — | — | Unsuccessful* |
| 104 | — | — | — | — | Unsuccessful* |
| 105 | — | — | — | — | Unsuccessful* |
| 106 | — | — | — | — | Unsuccessful* |
| 107 | — | — | — | — | Unsuccessful* |
| 108 | — | — | — | — | Unsuccessful* |
| 109 | — | — | — | — | Unsuccessful* |
| 110 | — | — | — | — | Unsuccessful* |
| 111 | — | — | — | — | Unsuccessful* |
| 112 | — | — | — | — | Unsuccessful* |
| 113 | — | — | — | — | Unsuccessful* |
| 114 | — | — | — | — | Unsuccessful* |
| 115 | — | — | — | — | Unsuccessful* |
| 116 | — | — | — | — | Unsuccessful* |
| 117 | — | — | — | — | Unsuccessful* |
| 118 | — | — | — | — | Unsuccessful* |
| 119 | — | — | — | — | Unsuccessful* |
| 120 | — | — | — | — | Unsuccessful* |
| 121 | — | — | — | — | Unsuccessful* |
| 122 | — | — | — | — | Unsuccessful* |
| 123 | — | — | — | — | Unsuccessful* |
| 124 | — | — | — | — | Unsuccessful* |
| 125 | — | — | — | — | Unsuccessful* |
| 126 | — | — | — | — | Unsuccessful* |
| 127 | — | — | — | — | Unsuccessful* |
| 128 | — | — | — | — | Unsuccessful* |
| 129 | — | — | — | — | Unsuccessful* |
| 130 | — | — | — | — | Unsuccessful* |
| 131 | — | — | — | — | Unsuccessful* |
| 132 | — | — | — | — | Unsuccessful* |
| 133 | — | — | — | — | Unsuccessful* |
| 134 | — | — | — | — | Unsuccessful* |
| 135 | — | — | — | — | Unsuccessful* |
| 136 | — | — | — | — | Unsuccessful* |
| 137 | — | — | — | — | Unsuccessful* |
| 138 | — | — | — | — | Unsuccessful* |
| 139 | — | — | — | — | Unsuccessful* |
| 140 | — | — | — | — | Unsuccessful* |
| 141 | — | — | — | — | Unsuccessful* |
| 142 | — | — | — | — | Unsuccessful* |
| 143 | — | — | — | — | Unsuccessful* |
| 144 | — | — | — | — | Unsuccessful* |
| 145 | — | — | — | — | Unsuccessful* |
| 146 | — | — | — | — | Successful* |
| 147 | — | — | — | — | Unsuccessful* |
| 148 | — | — | — | — | Unsuccessful* |
| 149 | — | — | — | — | Unsuccessful* |

\* User-reported aggregate; individual records pending.

<details open>

## Independent verification

A candidate must reproduce the target digest exactly. For a candidate represented as hexadecimal bytes, the following Python example verifies it:

```python
import hashlib
import hmac


def verify_preimage(candidate_hex: str, target_hex: str) -> bool:
    try:
        candidate = bytes.fromhex(candidate_hex)
        target = bytes.fromhex(target_hex)
    except ValueError:
        return False

    return (
        len(candidate) == 32
        and len(target) == 32
        and hmac.compare_digest(hashlib.sha256(candidate).digest(), target)
    )
```

The 32-byte candidate restriction corresponds to the proposed input domain. This verifier does not itself conduct an AI trial.

## Relevance to Bitcoin

Bitcoin uses SHA-256 extensively, including double SHA-256 (SHA-256d) in proof-of-work. Bitcoin also relies on secp256k1-based digital signatures (ECDSA and Schnorr), which have a different security model. A SHA-256 preimage experiment does not evaluate those signature schemes, quantum attacks, collision resistance, or the profitability of mining.

## Limitations

- The reported 149 attempts are not currently supported by original run-level evidence in this repository.
- Model identities, independence of trials, input entropy, prompt design and resource budgets are unknown.
- A 0/149 reported success rate is not proof of cryptographic security or a bound on the capabilities of future AI systems.
- Failure to find a preimage does not establish that SHA-256 is impossible to break.

## Conclusion

The reported result is zero successful attempts out of 149. If the underlying records substantiate this result under a controlled protocol, it would document the tested AI systems' inability to recover the selected preimages under the specified conditions. It would not establish a new cryptographic security guarantee.

## References

- [NIST FIPS 180-4 — Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)
- [Bitcoin developer reference — Block chain](https://developer.bitcoin.org/reference/block_chain.html)
