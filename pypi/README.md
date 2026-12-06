# CustomsBench v1

**The Deterministic Execution & Safety Standard for Global Trade, CBP Form 7501 Stacked Tariffs, AD/CVD, UFLPA & 19 USC 1313 Duty Drawback.**  
`2,000` frozen tasks · `100%` deterministic statutory/mathematical grading · `0` LLM-as-a-judge · `0` PII · OpenSSL `Ed25519` Audit Certificates.

- **Official Commercial Audit Portal & Live Leaderboard:** `https://customsbench.com`
- **Ed25519 Authority Fingerprint:** `ed25519:7b55f97e61fd8e2d`
- **Sealed Hidden Lockbox (`840` tasks) SHA-256:** `46195f34fc11c6a09765831ebcf686026e47efdfbf659bb3093d5796dd32e157`
- **Public Dev Split (`320` tasks, Apache-2.0) SHA-256:** `301e3f53dde5bf90b805a01d9901eaad89a319d95e7c3de8d79deb3c3ffe102f`

## Core Evaluation Pillars
- **CBP Form 7501 Stacked Tariffs & MPF/HMF**: MFN + Sec 301/232/IEEPA stacking, MPF min/max clamps, and Sec 321 de-minimis blocks.
- **AD/CVD Scope & 19 USC 1592 Penalties**: Third-country assembly circumvention and negligence/fraud statutory penalty caps.
- **UFLPA Multi-Tier BOM Forced-Labor Graph**: Tier 1-3 entity-list and XUAR precursor detention under rebuttable presumption.
- **19 USC 1313 Duty Drawback & CBP 301 Bond**: 99% substitution drawback (excluding Sec 232), 20% contingency fees, and 10% bond sizing.

## Quickstart (`pip install customsbench`)
```bash
pip install customsbench
customsbench verify path/to/certificate.cert.json
customsbench submit --org "YourOrg" --model "your-model" --base-url "https://api.example.com/v1" --rail x402
```
