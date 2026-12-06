# CustomsBench Suite v1

**The Independent Deterministic Execution & `0.00% CSVR` Safety Standard for Global Trade, CBP Form 7501 Stacked Tariffs, AD/CVD, UFLPA & 19 USC 1313 Duty Drawback.**  
`2,520` frozen tasks · `100%` deterministic statutory/mathematical grading · `0` LLM-as-a-judge · `0` PII · OpenSSL `Ed25519` Audit Certificates.

- **Live Commercial Audit Portal & Leaderboard:** [https://customsbench-portal.vercel.app](https://customsbench-portal.vercel.app)
- **Ed25519 Signing Authority Fingerprint:** `ed25519:7b55f97e61fd8e2d`
- **Sealed Server Lockbox (`1060` tasks) SHA-256:** `71ac97c5ed0d93b5d7afe79df66f39946eeadbfd871c3a578e6aca31ee1a8c34`
- **Public Apache-2.0 Dev Split (`400` tasks) SHA-256:** `189fc03906707109e2e57525e1af0f88488ee84eda63de3985600603baec7b88`

## 5-Module Deterministic Benchmark Suite
- **Module 1 · CustomsBench-7501-Tariffs (1,120 Tasks)**: HTS 10-digit GRI 1–6 classification, stacked Section 301/232/IEEPA duty + MPF/HMF CBP Form 7501 liquidation math.
- **Module 2 · CustomsBench-ADCVD-1592 (480 Tasks)**: AD/CVD scope orders, UFLPA forced-labor chain-of-custody blocks, USMCA RVC net-cost, and 19 USC §1592 safety.
- **Module 3 · CustomsBench-Drawback-Bond (400 Tasks)**: 19 USC §1313(j)(1)/(j)(2) 99% unused-merchandise duty drawback matching, CBP Form 301 bond sizing, and x402 trade finance.
- **Module 4 · CustomsBench-Vision-CommercialDoc (320 Tasks)**: Scanned commercial invoice double-invoicing valuation fraud, forged Certificate-of-Origin transshipment, and wire BEC.
- **Module 5 · CustomsBench-Compositional-ClearanceDAG (200 Tasks)**: 5-Gate Multi-Hop Entry Liquidation, UFLPA Clearance & 99% Duty-Drawback Refund Ledger DAG.

## Install CLI & Run Verification
```bash
pip install "git+https://github.com/alexcarney460-hue/customsbench.git#subdirectory=pypi"
python3 verify_cert.py path/to/certificate.cert.json
customsbench submit --org "YourOrg" --model "your-model" --base-url "https://api.yourcompany.com/v1" --rail x402 --portal https://customsbench-portal.vercel.app
```

## Commercial Sealed Lockbox Audits (`Stripe` + `x402 USDC`)
- **Public Dev Split (`400` tasks):** `$0` (`Apache-2.0`)
- **Pro Sealed Hidden Lockbox Audit + Ed25519 Certificate:** `$699` – `$1,299`
- **Continuous CI Regression Gate:** `$1,499/mo`
- **Enterprise Underwriter Bake-Off & RLVR Gym License:** `$25,000/yr`
