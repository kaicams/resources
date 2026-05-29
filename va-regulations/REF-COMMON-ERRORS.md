# REF-COMMON-ERRORS.md — High-frequency compliance defect cheat sheet

*Records the most common defects found in review, for quick comparison by the compliance-review / gap-analysis / quick-check / design-review skills. Hong Kong regime. English only.*

---

## ⚠️ Rule 0: Citation-verification rule (top priority, overrides the whole table)

**Before citing any provision number (paragraph / section / Article / CRA / FAQ number), first search the corresponding `resources/` file by keyword to confirm the number genuinely exists and matches. If you cannot locate it → describe the requirement and mark `[citation to be verified]`. Never fabricate or extrapolate numbering.**

### Known high-frequency hallucinations (must avoid)

| ❌ Wrong citation (hallucination) | ✅ Correct citation |
|---|---|
| AML Guideline §12.11.25 / 12.11.26 / **12.11.27** | The §12.11 series **only goes up to 12.11.24**; 12.11.25 onward **do not exist** |
| "Unhosted wallet is at §12.11.20–12.11.27" | **Unhosted wallet = AML Guideline §12.14** (definition §12.1.9) + SFC VATP Guidelines |
| Treating Travel Rule provisions as unhosted-wallet provisions | **§12.11.5–12.11.24 = Travel Rule (virtual-asset transfers)**, a different section from unhosted wallets (§12.14) |

> HK AML Guideline chapter map: §12.11.5–12.11.24 = Travel Rule | §12.12 / §12.13 = transfer supplements | **§12.14 = transfers to/from unhosted wallets** | §12.1.9 = unhosted-wallet definition | §12.16 + Appendix B = suspicious-transaction indicators.

---

## 🔴 HIGH RISK — must fix (commonly causes licence refusal)

*Hong Kong VASP/VATP. Cite in HK paragraph/section format; verify before citing.*

| # | Defect | Correct requirement | Basis (HK, verify before citing) |
|---|--------|---------------------|----------------------------------|
| H1 | Travel Rule threshold set to USD 1,000 | **HK$8,000** | AMLO Sch.2 s.13A; AML Guideline §12.11.5–12.11.24 |
| H2 | EDD does not cover unhosted wallets | Unhosted-wallet customers require **enhanced monitoring / EDD** | AML Guideline **§12.14** (definition §12.1.9) + SFC VATP Guidelines (**not §12.11.20–27**) |
| H3 | Sanctions screening only on customer name, not blockchain addresses | Must screen **wallet addresses** for sanctions | SFC VATP Guidelines + FATF |
| H4 | No VASP counterparty CDD policy | Must perform **CDD** on VASP counterparties (not mere commercial DD) | SFC VATP Guidelines |
| H5 | UBO not identified or verified | Natural persons holding **25% or more** must be identified and verified | AMLO Sch.2 para.4 |
| H6 | EWRA lacks VA-specific risk factors | Must cover: anonymity, mixers, unhosted wallets, DeFi risk | SFC VATP Guidelines |
| H7 | No client-asset segregation policy | Client assets must be **fully segregated** from company assets | SFC VATP Guidelines |
| H8 | Cold-wallet ratio below standard | At least **98%** of client VA in cold storage | SFC VATP Guidelines |

---

## 🟡 MEDIUM RISK — recommended fixes (may draw regulatory attention)

| # | Defect | Correct requirement | Basis |
|---|--------|---------------------|-------|
| M1 | Transaction-record retention written as "5 years" | Transaction records must be kept **6 years** | AMLO s.20 |
| M2 | CDD record retention counted from account opening | Counted from **end of business relationship**, 5 years | AMLO s.20 |
| M3 | EDD triggers too vague ("high-risk customers need EDD") | Must define an explicit high-risk indicator list | AMLO Sch.2 para.11 |
| M4 | STR deadline unclear (just "as soon as practicable") | Practical expectation: within **5 business days** of identification | SFC practical expectation |
| M5 | No tipping-off prohibition clause | Must explicitly prohibit disclosing a filed STR to the customer | AMLO s.25A / OSCO s.25A(5) [verify] |
| M6 | TM lacks VA-specific scenarios | Must include: mixers, structuring, unhosted-wallet anomalies | SFC VATP Guidelines |
| M7 | On-chain analytics tool not required | SFC **expects** VATPs to use on-chain analytics | SFC VATP Guidelines |
| M8 | PEP covers foreign PEPs only, ignores domestic | Must cover domestic, foreign and international-organisation PEPs | AMLO Sch.2 para.11 |
| M9 | SDD policy missing, or SDD scope too broad | SDD only for specific low-risk categories, documented | AMLO Sch.2 para.13 |
| M10 | No periodic KYC refresh | Must periodically update CDD (more frequently for high-risk) | AMLO Sch.2 para.7 |

---

## 🔵 LOW RISK — best-practice gaps

| # | Defect | Suggested direction |
|---|--------|---------------------|
| L1 | Training frequency unclear (just "periodic") | Define: annual, on-joining, and after regulatory updates |
| L2 | No VA-specific AML training content | Add: mixer detection, on-chain analytics use, Travel Rule operation |
| L3 | MLRO qualification not stated | Define MLRO education, experience and CPD requirements |
| L4 | Policy review cycle undefined | Define: at least annual; update within 30 days of regulatory change |
| L5 | Sanctions re-screening frequency undefined | High-risk quarterly, others semi-annual, immediate on major events |
| L6 | No VASP counterparty grading / periodic re-review | Establish VASP tiers (Tier 1/2/3) and a re-review cycle |

---

## Stablecoin issuers (HKMA guideline) — common checkpoints

- Reserve assets fully back par value, segregated, high-quality and liquid; redemption at par within a stated timeframe.
- Issuer-level AML/CFT, governance, risk management and disclosure.
- Cite the HKMA "Guideline on Supervision of Licensed Stablecoin Issuers (Aug 2025)"; verify paragraph numbers in the resource before citing.

## OTC derivatives (SF Rules) — common checkpoints

- Reporting and record-keeping obligations (verify against the Reporting FAQ v3, eff. 29 Sep 2025).
- Mandatory clearing obligations and designated CCPs (verify against the Clearing Rules FAQ, Oct 2025).
- Cite by FAQ question number only after confirming it exists in the resource.

---

## Common structural problems

### Systemic issue 1: CDD defects undermine EDD effectiveness
If CDD itself is incomplete (e.g. UBO not identified), the EDD has no reliable basis even if an EDD policy exists. → Treat CDD and EDD defects together as a **systemic** issue.

### Systemic issue 2: insufficient TM scenarios → poor STR quality
If the TM system lacks VA-specific scenarios, many suspicious transactions go undetected, severely under-reporting STRs. → Always assess TM coverage and the STR process together.

### Systemic issue 3: incomplete sanctions screening → highest violation risk
If sanctions screening covers only the customer name and not addresses, the VATP may already have processed transfers to/from a sanctioned address unknowingly. → Address-level sanctions screening is the **highest-priority** compliance requirement for a VATP.

---

*This file is iterated over time. Add new high-frequency defects as they are found.*
