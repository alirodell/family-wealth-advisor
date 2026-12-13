# Family Wealth Advisor — Reference Material

Cross-cutting reference material that applies regardless of income tier. See `references/tier-1-foundational.md` through `references/tier-5-legacy-planning.md` for tier-specific playbooks.

**Figures last verified: November 2026 (tax years 2026 and 2027, post-OBBBA; 2027 figures from Rev. Proc. 2026-35, Notice 2026-66 and Rev. Proc. 2026-24). Source links last checked: November 2026.** All figures below are subject to annual IRS inflation adjustment and occasional legislative change — confirm current-year numbers before using them in any calculation that matters, per the skill's Tax Guidance Standard.

## Table of Contents
1. [Current-Year Key Thresholds](#current-year-key-thresholds)
2. [Backdoor Roth IRA Strategy & the Pro-Rata Rule](#backdoor-roth-ira-strategy--the-pro-rata-rule)
3. [Mega-Backdoor Roth: Mechanics and Limits](#mega-backdoor-roth-mechanics-and-limits)
4. [Whole Life Insurance Mechanics: 7-Pay Test, MEC Status, and PUA Riders](#whole-life-insurance-mechanics-7-pay-test-mec-status-and-pua-riders)
5. [Estate Tax Exemptions: Federal and State Landscape](#estate-tax-exemptions-federal-and-state-landscape)
6. [529 Plans: Contribution Mechanics, State Availability, and Tax Parity](#529-plans-contribution-mechanics-state-availability-and-tax-parity)
7. [Trump Accounts (IRC §530A): Custodial Accounts for Minors](#trump-accounts-irc-530a-custodial-accounts-for-minors)
8. [Retirement Income: Social Security, Medicare, and the Healthcare Bridge](#retirement-income-social-security-medicare-and-the-healthcare-bridge)
9. [Equity Compensation and Investment Protections](#equity-compensation-and-investment-protections)
10. [Retirement Decumulation: Bridge Funding, Withdrawal Taxes, Roth Conversions and Cash Buffers](#retirement-decumulation-bridge-funding-withdrawal-taxes-roth-conversions-and-cash-buffers)
11. [Sizing Life Insurance: The Year-by-Year Survivor Gap](#sizing-life-insurance-the-year-by-year-survivor-gap)

---

## Current-Year Key Thresholds

The single consolidated source for the numbers referenced across SKILL.md and the tier files. Update this table annually rather than hunting through every file that mentions a threshold.

Both years are shown during the changeover: 2026 figures still govern 2026 returns and IRA/HSA contributions made for 2026 through April 15, 2027, while 2027 figures apply to planning for the coming year. Drop the 2026 column after the 2026 filing season.

| Threshold | 2026 figure | 2027 figure | Per person or per household? | Why it matters |
|---|---|---|---|---|
| Roth IRA MAGI phase-out (single/HoH) | $153,000–$168,000 | $158,000–$173,000 | Household | Full contribution below the lower figure; none above the upper — the Tier 1→3 boundary for single filers |
| Roth IRA MAGI phase-out (MFJ) | $242,000–$252,000 | $250,000–$260,000 | Household — this *is* the joint figure; do not double it | Same mechanism for married filing jointly — the Tier 2→3 boundary used throughout this skill |
| IRA contribution limit | $7,500 ($8,600 with 50+ catch-up of $1,100) | $7,500 ($8,600 with 50+ catch-up of $1,100) — unchanged | **Per person** — each spouse has their own, including catch-up, even if one has no earned income (spousal IRA) | Direct or backdoor Roth/traditional IRA annual cap |
| 401(k)/403(b) employee deferral limit | $24,500 (+$8,000 catch-up at 50+; +$11,250 at ages 60–63) | $25,500 (+$8,500 catch-up at 50+; +$11,750 at ages 60–63) | **Per person** (aggregated across all of that person's plans) | Standard employee elective deferral. Catch-ups must be Roth for anyone whose prior-year wages from that employer exceeded the threshold ($155,000 for 2027 catch-ups; $150,000 for 2026) |
| Section 415(c) overall defined-contribution limit | $72,000 | $75,000 | **Per person, per unrelated employer plan** | Combined employee + employer + after-tax contributions to a single employer plan — the ceiling that makes mega-backdoor Roth and SEP-IRA/Solo 401(k) contribution room possible (see [Mega-Backdoor Roth](#mega-backdoor-roth-mechanics-and-limits)) |
| HSA contribution limit (self-only / family) | $4,400 / $8,750 (+$1,000 catch-up at 55+) | $4,500 / $9,000 (+$1,000 catch-up at 55+) | Household for the family limit; the catch-up is **per person** and requires each spouse to have their own HSA to use it | Available if enrolled in a qualifying HDHP, regardless of tier |
| NIIT threshold (single/HoH, MFJ, MFS) | $200,000 / $250,000 / $125,000 | $200,000 / $250,000 / $125,000 — unchanged | Household | Fixed by statute since 2013, **not** inflation-indexed — the Tier 2→3 boundary alongside the Roth phase-out; triggers an additional 3.8% tax on net investment income above the threshold |
| Top federal bracket (37%) threshold (single, MFJ) | $640,600 / $768,700 | $661,375 / $793,650 | Household | The Tier 3→4 boundary — "peak accumulator" territory |
| QBI/Section 199A SSTB phase-out | MFJ begins ~$403,500, fully phased out ~$553,500 | MFJ $416,600–$566,600; single and other filers $208,300–$283,300 | Household | Relevant to self-employed SSTB business owners (consulting, law, medicine, financial services, etc.) — the 20% deduction shrinks across this range and disappears above it. 2027 figures are from Rev. Proc. 2026-35; the 2026 figures are approximate |
| Saver's Credit (2026) → Saver's Match (2027) | Saver's Credit AGI limits (single/MFS, HoH, MFJ): $40,250 / $60,375 / $80,500 | **Saver's Match**: a federal deposit of 50% of up to $2,000 of each person's retirement contributions (max $1,000 per person). Full match up to MAGI $20,500 / $30,750 / $41,000 (single, HoH, MFJ), phasing out completely at $35,500 / $53,250 / $71,000 | Income test on the household's MAGI; the match is **per person** | Relevant at Tier 1. From 2027 the benefit is paid into the saver's retirement account rather than as a tax credit, and the income limits are lower. The Saver's Credit survives only for ABLE-account contributions (2027 limits $41,500 / $62,250 / $83,000) |
| Standard deduction (single / MFJ) | $16,100 / $32,200 | $16,600 / $33,200 | Household (MFJ figure shown) | Determines whether itemizing is worthwhile — the gate on charitable bunching strategies |
| Long-term capital gains bands (single / MFJ), by taxable income | 0% up to $49,450 / $98,900; 15% up to $545,500 / $613,700; 20% above | 0% up to $51,050 / $102,100; 15% up to $563,200 / $633,600; 20% above | Household — the MFJ figures are the joint numbers; do not double them | Gains stack on top of ordinary income, so ordinary income (including Roth conversions) fills the 0% band first. Central to bridge-year withdrawal taxes and conversion costs; see [Retirement Decumulation](#retirement-decumulation-bridge-funding-withdrawal-taxes-roth-conversions-and-cash-buffers) |
| Required minimum distribution (RMD) starting age | 73 if born 1951–1958; 75 if born 1960 or later; 1959 births are ambiguous in the statute (proposed regulations say 73 — confirm against the final rule) | Same — set by birth year, not indexed | **Per person**, by that person's birth year | Sets when the conversion window closes and forced taxable income begins. The often-quoted "70½" is the pre-2020 age and is obsolete |
| Medicare Part B standard premium; IRMAA starts above (single / MFJ) | $202.90 a month; MAGI $109,000 / $218,000 | $209.40 a month; MAGI $112,000 / $224,000 | **Per person** for the premium (each spouse on Medicare pays it); the IRMAA test uses the household's MAGI from two years earlier | A permanent cost from 65 that belongs in the retirement need, not only the bridge. Part D adds a plan premium (base beneficiary premium $41.33 in 2027) and its own IRMAA. Full bracket tables in [Retirement Income](#retirement-income-social-security-medicare-and-the-healthcare-bridge) |
| Trump Account (IRC §530A) annual contribution limit | $5,000 per child, aggregate | $5,000 per child — unchanged | **Per child** — combines individual, employer, and cafeteria-plan contributions from all sources into one shared cap | Inflation indexing begins for years after 2027; see [Trump Accounts](#trump-accounts-irc-530a-custodial-accounts-for-minors) |
| Trump Account federal seed contribution | $1,000 per eligible child, one-time | $1,000 — unchanged | Per child — does **not** count against the $5,000 annual limit above | Only for U.S.-citizen children born 1/1/2025–12/31/2028; requires an affirmative election on Form 4547 |
| Federal estate tax exemption | $15,000,000 per individual | $15,480,000 per individual | **Per person** — portable to a surviving spouse with a timely filed election, giving $30,000,000 (2026) / $30,960,000 (2027) per couple | Made permanent and indexed by the One Big Beautiful Bill Act (OBBBA), signed July 2025 — a large increase from the pre-OBBBA 2025 figure of $13.99M; see [Estate Tax Exemptions](#estate-tax-exemptions-federal-and-state-landscape) for why state exemptions matter far more than this federal number for most Tier 5 conversations |
| Annual federal gift tax exclusion | $19,000 per recipient | $20,000 per recipient | **Per donor, per recipient** — a married couple can give $38,000 (2026) / $40,000 (2027) to the *same* recipient | Relevant to lifetime gifting strategies at Tier 5, and the governing constraint on annual 529 funding (see [529 Plans](#529-plans-contribution-mechanics-state-availability-and-tax-parity)) |
| State income tax deduction for 529 contributions | Varies by state | Varies by state | **Almost always household** — a state's "MFJ" cap is already the joint figure and does *not* double | The most commonly misapplied figure in this table; see the 529 section |

**Before applying any threshold to a married household, read the middle column.** Roughly half of these figures double for a couple and half do not, and which is which is not predictable from the nature of the threshold. The pattern is that limits attached to *a person* (contribution limits, exclusions, exemptions) generally double, while limits attached to *a tax return* (income phase-outs, bracket thresholds, deduction caps) generally do not. State deduction caps are the most frequent source of error: they are attached to the return, are usually quoted as an MFJ figure already, and do not double.

### Sources
- [Rev. Proc. 2026-35 — 2027 inflation adjustments: brackets, standard deduction, capital gains bands, §199A, estate exclusion, gift exclusion (IRS)](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf)
- [IRS releases tax inflation adjustments for tax year 2027 (IRS, IR-2026-133)](https://www.irs.gov/newsroom/irs-releases-tax-inflation-adjustments-for-tax-year-2027-taxpayers-continue-to-benefit-from-the-working-families-tax-cuts)
- [401(k) limit increases to $25,500 for 2027, IRA limit remains $7,500 (IRS, IR-2026-136)](https://www.irs.gov/newsroom/401k-limit-increases-to-25500-for-2027-ira-limit-remains-7500)
- [Notice 2026-66 — 2027 retirement plan and IRA limits, Roth phase-outs, Saver's Credit (IRS)](https://www.irs.gov/pub/irs-drop/n-26-66.pdf)
- [Rev. Proc. 2026-24 — 2027 HSA and HDHP limits (IRS)](https://www.irs.gov/pub/irs-drop/rp-26-24.pdf)
- [Treasury and IRS request comments on Saver's Match contributions (IRS)](https://www.irs.gov/node/138326) — Saver's Match amounts and phase-outs
- [26 U.S.C. §6433 — Saver's Match contributions (Cornell LII)](https://www.law.cornell.edu/uscode/text/26/6433) — full-match income levels and phase-out ranges by filing status
- [401(k) limit increases to $24,500 for 2026, IRA limit increases to $7,500 (IRS)](https://www.irs.gov/newsroom/401k-limit-increases-to-24500-for-2026-ira-limit-increases-to-7500)
- [IRS releases tax inflation adjustments for tax year 2026, including OBBBA amendments (IRS)](https://www.irs.gov/newsroom/irs-releases-tax-inflation-adjustments-for-tax-year-2026-including-amendments-from-the-one-big-beautiful-bill)
- [Net Investment Income Tax (Topic 559, IRS)](https://www.irs.gov/taxtopics/tc559)
- [IRS Notice 2026-05 — HSA and HDHP limits](https://www.irs.gov/pub/irs-drop/n-26-05.pdf)
- [Roth IRA income limits for 2026 (CNBC, summarizing IRS guidance)](https://www.cnbc.com/2025/11/13/roth-ira-income-limits-2026.html)
- [2026 Tax Brackets and Federal Income Tax Rates (Tax Foundation)](https://taxfoundation.org/data/all/federal/2026-tax-brackets/)
- [The Estate Tax Exemption Amount for 2026 (Kiplinger)](https://www.kiplinger.com/taxes/new-estate-tax-exemption-amount)
- [Saver's Credit: How to claim it in 2025 and 2026 (Fidelity)](https://www.fidelity.com/learning-center/smart-money/savers-credit)
- [Retirement Savings Contributions Credit (Saver's Credit) (IRS)](https://www.irs.gov/retirement-plans/plan-participant-employee/retirement-savings-contributions-savers-credit)
- [Retirement topics — 401(k) and profit-sharing plan contribution limits (IRS)](https://www.irs.gov/retirement-plans/plan-participant-employee/retirement-topics-401k-and-profit-sharing-plan-contribution-limits)
- [SEP contribution limits, including grandfathered SARSEPs (IRS)](https://www.irs.gov/retirement-plans/plan-participant-employee/sep-contribution-limits-including-grandfathered-sarseps)
- [One-Participant 401(k) Plans (IRS)](https://www.irs.gov/retirement-plans/one-participant-401k-plans)
- [Qualified business income deduction (IRS)](https://www.irs.gov/newsroom/qualified-business-income-deduction) — the Section 199A / SSTB phase-out row above
- [Publication 969 — Health Savings Accounts and Other Tax-Favored Health Plans (IRS)](https://www.irs.gov/publications/p969)
- [Rev. Proc. 2025-32 — 2026 inflation adjustments, including the long-term capital gains thresholds (IRS)](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf)
- [Retirement plan and IRA required minimum distributions FAQs (IRS)](https://www.irs.gov/retirement-plans/retirement-plan-and-ira-required-minimum-distributions-faqs) — RMD starting ages under SECURE 2.0

---

## Backdoor Roth IRA Strategy & the Pro-Rata Rule

### Context & Core Mechanism
The "Backdoor Roth" is a multi-step strategy used by high earners to fund a Roth IRA when their modified adjusted gross income (MAGI) exceeds the legal threshold for direct contributions. It relies on making a **non-deductible (after-tax) contribution** to a Traditional IRA, followed immediately by a **conversion** of those funds into a Roth IRA.

However, the strategy depends entirely on minimizing the tax liability of the conversion step. This tax liability is governed by the IRS **Pro-Rata Rule** under Internal Revenue Code (IRC) Section 408(d), which mandates that any distribution or conversion from an IRA must consist of a proportional mix of pre-tax and after-tax dollars across **all** non-Roth IRA accounts.

### The December 31st Balance Requirement
A common misconception is that the taxability of a conversion is determined by the account balances on the day the conversion takes place. In reality, **the IRS measures the total balance of your aggregated IRAs at midnight on December 31st of the calendar year in which the conversion occurs.**

Under the **IRA Aggregation Rule**, the IRS treats all of an individual's non-Roth IRAs as a single, combined pool of capital. This includes:
* Traditional IRAs
* Rollover IRAs
* SEP-IRAs
* SIMPLE IRAs

*Note: Employer-sponsored plans (like standard 401k, 403b, or 457b accounts) and Inherited IRAs are excluded from this aggregation pool.*

#### The Calculation Formula
The tax-free portion of a Roth conversion is calculated using the formula found on **IRS Form 8606 (Line 6 through Line 10)**:

$$\text{Tax-Free Portion \%} = \frac{\text{Total After-Tax Contributions (Basis)}}{\text{Total Balance of ALL Aggregated non-Roth IRAs on Dec 31st} + \text{Current Year Conversions/Distributions}}$$

If your aggregate Traditional, SEP, and SIMPLE IRA balances are not exactly **$0.00** on December 31st, a portion of your conversion will be retroactively subjected to ordinary income tax, nullifying the advantage of a clean backdoor contribution.

### Common Timing Traps
1. **The Late-Year Rollover:** A user completes a clean $7,000 backdoor conversion in February when their IRA balance is zero. In October of that same calendar year, they change jobs and roll a $100,000 pre-tax 401(k) into a Traditional Rollover IRA. On December 31st, their aggregate IRA balance is $100,000. The February conversion is now subject to the Pro-Rata rule, triggering a retroactive tax bill.
2. **Delayed Clearance:** Attempting to clear out a pre-tax IRA near the end of December. If processing delays push the final transfer or reverse-rollover past midnight on December 31st, the snapshot will capture the lingering pre-tax funds.

### Mitigating Strategies to Achieve a Zero Balance
* **The "Reverse Rollover":** Roll any pre-tax Traditional, Rollover, SEP, or SIMPLE IRA balances into an active employer 401(k) or 403(b) plan. Because workplace 401(k) balances do not count toward the IRA aggregation calculation, this removes them from the Pro-Rata equation.
* **Full Conversion & Tax Settlement:** If the pre-tax balance is negligible (e.g., accrued interest or small legacy balances), convert the entire amount to the Roth IRA alongside the backdoor contribution and pay ordinary income tax on the pre-tax portion to establish a permanent $0 basis moving forward.
* **Solo 401(k) Transition:** For users with valid self-employment income, opening a Solo 401(k) provides an eligible refuge for pre-tax IRA funds that shields them from the Pro-Rata calculation.

### Official IRS Documentation References
* **IRS Form 8606 (Nondeductible IRAs):** Lays out the step-by-step reporting lines. Line 6 specifically demands the fair market value of all IRAs as of December 31.
  * [Official Landing Page](https://www.irs.gov/forms-pubs/about-form-8606)
  * [Form 8606 PDF Form (current year)](https://www.irs.gov/pub/irs-pdf/f8606.pdf)
  * [Form 8606 Instructions PDF](https://www.irs.gov/pub/irs-pdf/i8606.pdf)
* **IRS Publication 590-B (Distributions from IRAs):** Explains the underlying statutory logic under the "Prorating Only Nondeductible Contributions" section.
  * [Official Landing Page](https://www.irs.gov/forms-pubs/about-publication-590-b)
  * [Publication 590-B Full Web Guide](https://www.irs.gov/publications/p590b)
  * [Publication 590-B PDF Version](https://www.irs.gov/pub/irs-pdf/p590b.pdf)
* **IRS rollover rules:** Governs the "reverse rollover" mitigation above, including the one-rollover-per-year limit and the direct vs. indirect rollover distinction.
  * [Rollovers of retirement plan and IRA distributions](https://www.irs.gov/retirement-plans/plan-participant-employee/rollovers-of-retirement-plan-and-ira-distributions)
* **IRS Publication 590-A (Contributions to IRAs):** Contribution limits, deductibility, and Roth eligibility rules.
  * [Publication 590-A](https://www.irs.gov/publications/p590a)

---

## Mega-Backdoor Roth: Mechanics and Limits

### Core Mechanism
The mega-backdoor Roth is a Tier 4 strategy that goes well beyond the standard $7,500 IRA-based backdoor Roth. It uses the much larger **Section 415(c) annual additions limit** ($75,000 for 2027; $72,000 for 2026) that applies to an employer's defined-contribution plan (401(k), 403(b), profit-sharing, or Solo 401(k)).

The mechanism has two required steps:
1. **After-tax contributions to the 401(k), beyond the standard pre-tax/Roth employee deferral.** Many plans stop at the employee deferral limit ($25,500 for 2027), but some allow additional *after-tax* (not Roth, not pre-tax — a third contribution type) contributions up to the overall 415(c) ceiling ($75,000 for 2027).
2. **In-plan Roth conversion or in-service withdrawal.** The after-tax contributions must be converted to Roth status — either via an in-plan Roth conversion (moving the after-tax bucket to the plan's Roth 401(k) bucket) or an in-service withdrawal to an external Roth IRA — ideally done promptly, since any earnings that accrue on the after-tax money before conversion are taxable at conversion, similar to the standard backdoor Roth's basis-tracking issue.

### The Available Space, Concretely
$$\text{Available mega-backdoor room} = \text{415(c) limit} - \text{employee deferral} - \text{employer match/contribution}$$

For 2027, if an employee maxes the standard $25,500 deferral and receives no employer match, up to **$49,500** ($75,000 − $25,500) of after-tax contribution room is theoretically available ($47,500 for 2026) — but employer matching or profit-sharing contributions reduce this dollar-for-dollar. A household should get the actual number from their plan's contribution structure, not assume the full amount is available.

### The Critical Gate: Plan Design
Unlike the IRA-based backdoor Roth (which any taxpayer can execute regardless of employer), the mega-backdoor Roth is entirely dependent on the specific 401(k) plan document. Many plans — especially at smaller employers — do not support after-tax contributions or in-plan conversion at all. **Always confirm with the plan administrator before assuming this is available**, rather than defaulting to "check with HR" as a vague action item — ask specifically: (1) does the plan accept after-tax (non-Roth, non-pre-tax) employee contributions, and (2) does it support in-plan Roth conversion or in-service withdrawals of those after-tax dollars. Solo 401(k) plans can often be structured by the plan provider specifically to support this from the outset, which is an advantage over adopting a generic off-the-shelf Solo 401(k) document.

### Common Pitfalls
* **Assuming it's unavailable without asking.** This is flagged in the Tier 4 reference file as a common miss — many employees never ask HR/the plan administrator whether after-tax contributions are supported, and skip a potentially large annual Roth-space lever as a result.
* **Letting after-tax contributions sit and accrue earnings before converting.** Earnings that accrue between the after-tax contribution and the Roth conversion are taxable at conversion — convert promptly (ideally automatically, if the plan supports "auto-convert" after-tax contributions).
* **Not accounting for employer contributions reducing available room.** The $72,000 ceiling includes employer money — a generous match or profit-sharing contribution can substantially shrink the after-tax space actually available.
* **Catch-up contributions do not increase the $72,000 limit** — the 415(c) ceiling is separate from the age-50+ catch-up allowance that applies to the employee deferral piece.

### Sources
- [401(k) limit increases to $24,500 for 2026, IRA limit increases to $7,500 (IRS)](https://www.irs.gov/newsroom/401k-limit-increases-to-24500-for-2026-ira-limit-increases-to-7500)
- [The 415(c) Annual Additions Limit, Explained](https://retirementcheck101.com/library/415c-annual-additions-limit.html)
- [IRS Notice 2014-54 — Allocation of pre-tax and after-tax amounts in plan distributions](https://www.irs.gov/pub/irs-drop/n-14-54.pdf) — the primary-source basis for splitting after-tax contributions from earnings on rollover or conversion
- [One-Participant 401(k) Plans (IRS)](https://www.irs.gov/retirement-plans/one-participant-401k-plans)

---

## Whole Life Insurance Mechanics: 7-Pay Test, MEC Status, and PUA Riders

### The 7-Pay Test and Modified Endowment Contracts (IRC §7702A)
A life insurance policy that meets the general tax-law definition of life insurance (IRC §7702) still gets favorable tax treatment on cash-value growth and access — but only if it also passes the **7-pay test** under IRC §7702A, enacted by the Technical and Miscellaneous Revenue Act of 1988 (TAMRA).

The 7-pay test measures whether a policy is being funded too aggressively in its early years: if the cumulative premiums paid at any point during the first 7 contract years exceed what a level-premium schedule would require to pay up the policy in exactly 7 annual installments, the policy fails the test and becomes a **Modified Endowment Contract (MEC)**.

**Why this matters practically:** a policy funded with a large paid-up additions (PUA) rider — precisely the structure that makes whole life cash-value growth efficient (see below) — can inadvertently trip the 7-pay test if funded too aggressively too fast. This is a real design tension: PUA riders accelerate cash-value growth, but overfunding them in the early years risks MEC status.

**Consequence of MEC status:** loans and withdrawals from a MEC are taxed **gains-first** (any growth above basis is taxed as ordinary income before basis is considered untaxed), and withdrawals/loans taken before age 59½ can also trigger a 10% federal penalty on the taxable portion — eliminating the tax-free policy loan feature that is usually the main reason someone funds cash-value life insurance aggressively in the first place. MEC status is generally permanent for the life of the contract once triggered; it cannot be undone by later reducing premiums.

### Paid-Up Additions (PUA) Rider
A PUA rider allows additional premium dollars, beyond the base policy premium, to purchase small increments of fully paid-up additional coverage — each increment immediately adds both death benefit and cash value, without triggering additional ongoing premium obligations of its own. This is the standard mechanism insurance professionals use to make a whole life policy's cash-value accumulation more efficient than a "base-only" policy, since a higher proportion of each dollar goes toward cash value rather than the base policy's higher built-in cost structure and commission load.

**The tension to flag to a client:** a policy with a well-structured PUA rider is generally a better whole life product than a base-heavy policy with minimal PUA — but funding a PUA rider aggressively is exactly the kind of overfunding that can trip the 7-pay test and cause MEC status. A qualified agent/CFP structuring the policy correctly should be managing this tradeoff explicitly, and it's a fair question for a client to ask directly: "how does the funding schedule stay under the 7-pay limit while maximizing the PUA rider?"

### What to Ask For Before Any Purchase
- The **in-force illustration at guaranteed rates**, not just the projected/non-guaranteed dividend scenario — the guaranteed column is the only one that represents a contractual promise
- Explicit confirmation of **7-pay test compliance** and that the policy is not designed to become (or risk becoming) a MEC, unless MEC status is a deliberate choice for a specific goal
- The **commission structure** — whole life commissions are commonly front-loaded in the 50-100%+ of first-year-premium range, which is worth knowing when evaluating why a particular policy or funding schedule was recommended

### Sources
- [26 U.S.C. §7702A — Modified endowment contract defined (Cornell LII)](https://www.law.cornell.edu/uscode/text/26/7702A)
- [The 7-Pay Test Under IRC Section 7702A: MEC Rules (LegalClarity)](https://legalclarity.org/the-7-pay-test-under-irc-section-7702a-mec-rules/)
- [IRC Section 7702: Federal Tax Definition of Life Insurance (LegalClarity)](https://legalclarity.org/irc-section-7702-federal-tax-definition-of-life-insurance/)

---

## Estate Tax Exemptions: Federal and State Landscape

### Federal Exemption
The federal estate tax exemption is **$15,480,000 per individual ($30,960,000 per married couple)** for 2027 ($15,000,000 / $30,000,000 for 2026), made permanent (and indexed for future inflation) by the One Big Beautiful Bill Act (OBBBA), signed July 2025 — a substantial increase from the pre-OBBBA 2025 figure of $13.99M. The federal exemption is portable between spouses (a surviving spouse can use a deceased spouse's unused exemption, with the correct election filed).

**Practical implication:** given how high the federal exemption now sits, most Tier 5 conversations in practice are actually driven by **state** estate or inheritance tax exposure, not federal — state exemptions are dramatically lower and, critically, many states do **not** offer spousal portability the way the federal system does.

### States With an Estate Tax (12 states + DC, as of 2026)
Connecticut, Hawaii, Illinois, Maine, Maryland, Massachusetts, Minnesota, New York, Oregon, Rhode Island, Vermont, Washington, and the District of Columbia.

Exemption amounts and cliff structures vary significantly by state and change periodically — do not assume a figure without checking the specific state. Some of these states (New York is a well-documented example) have an exemption **cliff**: if the estate exceeds the exemption by more than a small margin (commonly cited around 105% of the exemption in NY), the *entire* estate becomes taxable, not just the amount above the exemption — a materially different (and much harsher) mechanism than the federal system's marginal excess-only taxation.

### States With an Inheritance Tax (5 states, as of 2026)
Kentucky, Maryland, Nebraska, New Jersey, and Pennsylvania. Inheritance tax is levied on the recipient of an inheritance (with the rate commonly depending on the recipient's relationship to the deceased — spouses and children are typically exempt or taxed at the lowest rate, more distant relatives and unrelated beneficiaries at higher rates) rather than on the estate itself before distribution.

**Maryland is the only state that imposes both** an estate tax and an inheritance tax.

### Everywhere Else
The remaining ~34 states impose neither an estate tax nor an inheritance tax at the state level — for a household in one of those states, only the federal exemption is relevant, which given the current $15M/individual level means most households will never face estate tax exposure at all.

### Life Insurance and the Gross Estate

**A life insurance death benefit is included in the insured's gross estate**, for both federal and state purposes, when the insured owns the policy. This matters most for households that are *currently* comfortably below a state exemption, because the recommendation to buy term coverage can itself create the exposure — a household well under a state threshold can be pushed over it by the very policy intended to protect them. In a state with an exemption cliff, that converts the *entire* estate to taxable rather than just the excess, which can cost more than the coverage was ever worth.

Two further points that are easy to get wrong:

- **The exposure usually lands at the second death, not the first.** The unlimited marital deduction means a transfer to a surviving spouse is untaxed regardless of size. The estate to measure against the exemption is therefore the *survivor's*, which by then holds both spouses' assets plus any death benefit — and in states without portability, against a single exemption.
- **Sequence matters.** Where an irrevocable life insurance trust (ILIT) is warranted, the trust should be formed first and should apply for and own the policy from inception. Transferring an *existing* policy into an ILIT starts a three-year lookback under IRC §2035, during which the death benefit is still included in the estate.

**Whenever recommending life insurance, project the estate against the client's state exemption *including* the proposed death benefit before recommending an ownership structure.** This check costs one calculation and is routinely skipped.

### Why This Matters for Tier 5 Identification
A household's Tier 5 status should be checked against **both** the federal exemption and their specific state's rules (if any) — a $4M estate in a no-estate-tax state has no exposure at all, while the same $4M estate in a state with a lower exemption and a cliff (again, New York is the frequently cited example) may already be in taxable territory. Don't apply a single "$X net worth triggers Tier 5" rule of thumb across all households; the state of residence changes the answer materially.

### Sources
- [The Estate Tax Exemption Amount for 2026 (Kiplinger)](https://www.kiplinger.com/taxes/new-estate-tax-exemption-amount)
- [Where Not To Die In The U.S. In 2026 (Forbes)](https://www.forbes.com/sites/kellyphillipserb/2026/05/16/state-estate-inheritance-taxes-probate-costs-2026/)
- [16 States With Estate Taxes or Inheritance Taxes (AARP)](https://www.aarp.org/money/retirement/states-with-estate-inheritance-taxes/)
- [States With No Inheritance Taxes or Estate Tax in 2026 (Kiplinger)](https://www.kiplinger.com/taxes/states-with-no-inheritance-estate-tax)
- [Estate tax (IRS)](https://www.irs.gov/businesses/small-businesses-self-employed/estate-tax) — federal exemption, portability, and Form 706 filing
- [Frequently asked questions on gift taxes (IRS)](https://www.irs.gov/businesses/small-businesses-self-employed/frequently-asked-questions-on-gift-taxes) — annual exclusion, lifetime exemption, and gift-splitting between spouses
- [About Form 709 — United States Gift (and Generation-Skipping Transfer) Tax Return (IRS)](https://www.irs.gov/forms-pubs/about-form-709)

---

## 529 Plans: Contribution Mechanics, State Availability, and Tax Parity

### There Is No Federal Annual Contribution Limit

This is the single most misunderstood feature of 529 plans, by clients and advisors alike. A 529 has no annual contribution cap in the way a 401(k) or IRA does. What people call "the limit" is really **four separate constraints**, and a household will typically be bound by a different one than they assume:

| Constraint | What it is | Doubles for a married couple? |
|---|---|---|
| **Annual gift tax exclusion** | $20,000 (2027; $19,000 for 2026) per donor, per beneficiary. Exceeding it is *legal* — it consumes lifetime exemption and requires Form 709 | **Yes** — two donors, so $40,000 (2027) to the same beneficiary |
| **Five-year gift-tax averaging ("superfunding")** | Front-load 5× the annual exclusion in one year, elected on Form 709 | **Yes** — $100,000 per donor, $200,000 per couple (2027) |
| **State income tax deduction cap** | Varies by state; commonly a few thousand to $10,000+ | **No** — a state's MFJ figure is already the joint number |
| **State aggregate balance cap** | Total balance per beneficiary across all of that state's accounts; commonly $300,000–$600,000 | **No** — per beneficiary, not per donor |

**Ask which of these the client has been targeting** (see "Never Accept 'We Max It Out' at Face Value" in SKILL.md). The most common pattern by far is a household anchoring to the *state deduction cap* — because that is the number the state's plan markets — while leaving the far larger federal gift exclusion unused. The state deduction is worth the cap multiplied by the state marginal rate, typically a four-figure annual sum. The federal benefit forgone is tax-free compounding on the difference, over the whole horizon to matriculation, which is routinely two orders of magnitude larger. Quantify both before concluding the client's practice is sensible.

### Superfunding: The Trade-Off to Quantify

Five-year averaging front-loads five years of exclusions into a single contribution, capturing compounding on the full amount immediately rather than in annual instalments. The cost is that in states which cap the deduction annually **with no carryforward of excess contributions**, the client forfeits the deduction in each of the averaging years in which they make no new contribution.

Do not present superfunding as unambiguously correct. Compute both paths — the additional balance from front-loading, against the state deductions given up — and present the net. Front-loading usually wins, but by a margin that is often small enough that a client who dislikes the five-year commitment or the Form 709 filing can reasonably contribute the full annual exclusion instead and capture most of the benefit. Either dominates anchoring to a state deduction cap; do not let the choice between them become a reason for delay.

### Aggregate Balance Caps Bind Before You Expect

The aggregate cap applies to *contributions*, not to subsequent market growth — an account may grow past the cap, but no further contributions are accepted while the balance sits above it. In a well-funded plan with a long horizon this frequently binds several years before matriculation, which means a household cannot simply contribute its way to full funding. Model the cap explicitly rather than projecting unconstrained contributions, and tell the client which years will need funding from outside the 529.

### K-12 Tuition: Check State Conformity Before Recommending It

Federal law permits 529 withdrawals for K-12 tuition, and the OBBBA raised the annual cap to **$20,000 per beneficiary beginning in 2026** (from $10,000). Against a large private school bill this looks compelling on its face.

**But a number of states never conformed to the K-12 provision** — New York is the most frequently cited example — and treat K-12 withdrawals as *non-qualified for state purposes*. The consequence is recapture of every state deduction previously claimed on that account, plus state income tax on the earnings portion of the withdrawal. For a household in a high-tax state with years of deductions behind it, that can turn an apparent saving into a real cost.

Never present the federal rule as if it settles the question. Check the specific state's conformity first, and if the state has not conformed, say so plainly and keep the 529 pointed at higher education.

### Overfunding Is Now Substantially Recoverable

SECURE 2.0 permits rolling up to **$35,000 lifetime** of leftover 529 funds into the beneficiary's own Roth IRA, subject to conditions (the account must generally have been open 15 years, the rollover is capped each year at the beneficiary's IRA contribution limit and requires earned income, and contributions from the preceding five years are ineligible). Raise this whenever a client hesitates to fund a 529 fully out of fear of overfunding — it does not eliminate the risk, but it materially reduces the downside of the most common objection to adequate funding.

### Availability
Every state plus the District of Columbia sponsors at least one 529 college savings plan, with one partial exception: **Wyoming terminated its own state-sponsored 529 plan in 2006** and does not currently offer one. This is not a practical obstacle for Wyoming residents, though, for two reasons: (1) Wyoming has no state income tax, so there was never a state-deduction incentive to use an in-state plan anyway, and (2) **you are generally not restricted to your own state's 529 plan** — nearly any state's plan can be opened by a resident of any other state, regardless of where you live. The only reason residency typically matters is whether your *home* state offers a tax deduction or credit tied to using its own plan (see below).

Because of this open-enrollment structure, the real decision for most families isn't "does my state have a 529 plan" — it's "does my state's tax treatment lock me into using its plan, or can I shop nationally for a better one (lower fees, better investment options) without losing a deduction."

### Three Categories of State Tax Treatment

**1. No state income tax (deduction question is moot).**
Alaska, Florida, Nevada, New Hampshire, South Dakota, Tennessee, Texas, Washington, and Wyoming have no broad-based personal income tax, so there's no state deduction to chase either way — residents of these states should simply pick the 529 plan with the best investment options and lowest fees nationally (common choices include Utah's my529 or Nevada's Vanguard 529, though this changes as plans compete on fees — check current comparisons rather than treating any specific plan as a permanent recommendation).

**2. Home-state-only deduction (the most common category).**
Most states with an income tax offer a deduction or credit for 529 contributions, but **only** if the contribution goes to that state's own plan. This is the category most families fall into, and it's why checking "does contributing to our home state's plan actually save us money on our state return, and if so, is the plan itself any good" is a standard part of the 529 conversation. New York's plan (referenced elsewhere in this skill, with a deduction up to $10,000/year for MFJ) is a well-known example of this category.

**3. Tax parity states — deduction available regardless of which state's plan you use.**
As of 2026, approximately nine states offer this: Arizona, Arkansas, Kansas, Maine, Minnesota, Missouri, Montana, Ohio, and Pennsylvania. Residents of these states get to have it both ways — they can shop for the best plan nationally (by fees and investment options) while still claiming their home state's deduction. Deduction caps vary significantly by state (from roughly $1,000 per beneficiary in some states to $19,000+ per beneficiary in others), so confirm the specific state's cap and rules rather than assuming a figure — this list and the specific caps are exactly the kind of state-specific detail that changes with legislation, so verify current rules via a source like savingforcollege.com before relying on it in a client conversation.

**4. States with income tax but no 529 deduction at all.**
A handful of states with an income tax (e.g., California) do not offer any state tax benefit for 529 contributions, in-state plan or otherwise. For these households, the "which plan" decision is purely about fees and investment quality, same as a no-income-tax state — there's no deduction to factor in.

### Practical Guidance
When a client asks about a 529 plan, the actual sequence of questions is: (1) does their state offer a deduction, and is it tied to their own plan or open to any plan (categories 2 vs. 3 above); (2) if tied to their own plan, is that plan actually competitive on fees/investments, or does the deduction not make up for a mediocre plan; (3) if there's no deduction at all (categories 1 or 4), just pick a strong national plan on the merits. Don't default to "use your home state's plan" as boilerplate advice — for households in category 1 or 4, or households in category 2 whose home-state plan is mediocre, that's not actually the right answer.

### Sources
- [529 plans and state tax benefits (J.P. Morgan)](https://am.jpmorgan.com/content/dam/jpm-am-aem/americas/us/en/529-documents/529-plan-state-tax-map.pdf)
- [529 Tax Parity States: Full List and Deduction Limits (LegalClarity)](https://legalclarity.org/529-tax-parity-states-full-list-and-deduction-limits/)
- [How Much Is Your State's 529 Plan Tax Deduction Really Worth? (Saving For College)](https://www.savingforcollege.com/article/how-much-is-your-state-s-529-plan-tax-deduction-really-worth)
- [Wyoming 529 Plan Rules And College Savings Options (The College Investor)](https://thecollegeinvestor.com/529-plan-guide/wyoming/)
- [529 contribution limits 2026 (Fidelity)](https://www.fidelity.com/learning-center/smart-money/529-contribution-limits) — annual exclusion, MFJ doubling, superfunding
- [529 Contribution Limits 2026: Maximums by State (Saving For College)](https://www.savingforcollege.com/article/maximum-529-plan-contribution-limits-by-state) — state aggregate balance caps
- [States that do not conform with federal 529 plan tax laws (Saving For College)](https://www.savingforcollege.com/article/states-that-do-not-conform-with-federal-529-plan-tax-laws) — K-12 conformity
- [No Income Tax States 2026 (World Population Review)](https://worldpopulationreview.com/state-rankings/no-income-tax-states)
- [Publication 970 — Tax Benefits for Education (IRS)](https://www.irs.gov/publications/p970) — qualified 529 expenses, K-12 treatment, and the 529-to-Roth IRA rollover
- [About Form 709 (IRS)](https://www.irs.gov/forms-pubs/about-form-709) — the gift tax return; see its instructions for the five-year averaging ("superfunding") election
- [Frequently asked questions on gift taxes (IRS)](https://www.irs.gov/businesses/small-businesses-self-employed/frequently-asked-questions-on-gift-taxes)

---

## Trump Accounts (IRC §530A): Custodial Accounts for Minors

### Origin and Core Mechanism
"Trump Accounts" are a new tax-advantaged account for minors, created under **IRC §530A** by the Working Families Tax Cuts title of the One Big Beautiful Bill Act (OBBBA), enacted July 4, 2025. Structurally, a Trump Account functions as **a traditional IRA for a child** during a "growth period" that runs from birth until the year before the beneficiary turns 18 — contributions are non-deductible (after-tax) but grow tax-deferred, and the account is subject to a mandated, narrow investment menu rather than the beneficiary's choice.

**This is new legislation with regulations still being finalized.** IRS Notice 2025-68 (December 2025) gave initial guidance; proposed regulations followed in the Federal Register in March 2026. Treat the mechanics below as current best understanding, not settled final rules — confirm against the latest IRS guidance before relying on specifics in a client conversation, per the skill's Tax Guidance Standard.

### Eligibility and Establishment
- An account may be opened for **any U.S.-citizen child under 18** with a valid Social Security Number, regardless of birth year.
- The election to open an account must be filed **on or before December 31 of the year the child turns 17**, using **IRS Form 4547** (filed with a tax return, submitted separately, or made through the taxpayer's online IRS account).
- **No contributions of any kind may be made before July 4, 2026**, even for accounts established earlier.

### The $1,000 Federal Seed (Pilot Program) Contribution
A one-time **$1,000 federal contribution** is available only for U.S.-citizen children **born January 1, 2025 through December 31, 2028** — this is the "pilot program" cohort, distinct from general eligibility above. It requires an affirmative election on Form 4547 and does **not** count against the $5,000 annual contribution limit. Because it is government money rather than the family's own after-tax contribution, it creates **no basis** — the full $1,000 (plus its growth) is taxable as ordinary income when eventually withdrawn, unlike a personal contribution.

### Annual Contribution Limit ($5,000 Aggregate)
All contributions to a given child's account — from parents, other family, friends, the beneficiary's own earnings, an employer, or a cafeteria plan — **share a single $5,000-per-year cap** (indexed for inflation starting 2027). There is no per-contributor limit within that; the constraint is per child, aggregated across every source. Two sources within that shared cap have distinct tax handling:
- **Individual/family contributions** are non-deductible and establish **basis** — the beneficiary can later withdraw this portion tax-free.
- **Employer contributions**, capped separately at **$2,500/year** (indexed) within the overall $5,000, are deductible to the employer and excluded from the employee's taxable income — but like the federal seed money, they create **no basis** for the beneficiary.

This basis-tracking distinction is the same conceptual trap as the backdoor Roth's pro-rata rule (see above): a withdrawal is taxed based on the *ratio* of contributed-basis to total account value, not on which dollars the family thinks they're pulling out first.

### Investment Requirements During the Growth Period
Unlike a self-directed IRA, funds must be held in a **specific, mandated investment structure** for the entire growth period: an unleveraged mutual fund or ETF tracking a broad index of primarily U.S. companies (an S&P 500-style index is the explicit example in guidance), with **annual fees and expenses capped at 0.10%**. There is no menu choice beyond selecting among funds that meet this test — this is a meaningfully more restrictive structure than a 529 plan's typical age-based or static allocation options.

### Access Restrictions and Conversion to a Traditional IRA at 18
**No distributions are permitted during the growth period** except for a rollover, correction of an excess contribution, or the beneficiary's death — there is **no hardship exception**, which is a stricter rule than either a 529 or a standard IRA. Beginning January 1 of the year the beneficiary turns 18, the account converts to a standard **Traditional IRA**, at which point it can be moved to any custodian, invested at the beneficiary's discretion, and is governed by ordinary Traditional IRA distribution rules going forward (including the 10% early-withdrawal penalty before 59½, subject to the usual IRA exceptions).

### Practical Guidance
- **This is not a 529 substitute.** A 529 offers tax-free growth *and* tax-free qualified withdrawals for education; a Trump Account offers only tax-*deferred* growth, and withdrawals are taxed as ordinary income to the extent they exceed basis, regardless of purpose. For a household focused purely on education funding, the 529 remains the more tax-efficient vehicle — the Trump Account is better framed as a general, restricted-investment head start toward the child's adult financial life (comparable in spirit to a custodial Roth IRA, but funded by others rather than the child's own earned income).
- **Don't assume the $1,000 seed applies broadly.** It's specific to the 2025–2028 birth-year pilot cohort — a family with an older child can still open an account and contribute up to $5,000/year, but will not receive the federal seed money.
- **Flag the basis mechanics before a client contributes.** Because employer and federal-seed dollars carry no basis while personal contributions do, a family funding the account primarily through an employer benefit should understand more of the eventual withdrawal will be taxable than they may assume.
- **Because this is pilot-stage legislation, revisit this section against current IRS guidance before advising on it** — final regulations, contribution mechanics, or the seed-money cohort could still change.

### Sources
- [26 U.S.C. §530A — Trump accounts (Cornell LII)](https://www.law.cornell.edu/uscode/text/26/530A)
- [IRS Notice 2025-68 — Notice of intent to issue regulations with respect to section 530A](https://www.irs.gov/pub/irs-drop/n-25-68.pdf)
- [Treasury, IRS issue proposed regulations for Trump Accounts contribution pilot program (IRS Newsroom)](https://www.irs.gov/newsroom/treasury-irs-issue-proposed-regulations-for-trump-accounts-contribution-pilot-program-treasury-department-to-deposit-1000-into-the-account-of-each-eligible-child)
- [Treasury, IRS issue proposed regulations on how to open initial Trump Accounts (IRS Newsroom)](https://www.irs.gov/newsroom/treasury-irs-issue-proposed-regulations-on-how-to-open-initial-trump-accounts-under-the-one-big-beautiful-bill)
- [Federal Register: Trump Accounts (proposed rule, March 9, 2026)](https://www.federalregister.gov/documents/2026/03/09/2026-04533/trump-accounts)
- [Form 4547 — Trump Account Election(s) (IRS)](https://www.irs.gov/pub/irs-pdf/f4547.pdf)
- [Instructions for Form 4547 (IRS)](https://www.irs.gov/pub/irs-pdf/i4547.pdf)
- [Trump Accounts: Overview and Policy Considerations (Congressional Research Service, via Congress.gov)](https://www.congress.gov/crs-product/R48910)
- [4 million children have been signed up for Trump Accounts (IRS Newsroom)](https://www.irs.gov/newsroom/4-million-children-have-been-signed-up-for-trump-accounts-with-1-million-claiming-the-1000-pilot-program-contribution)

---

## Retirement Income: Social Security, Medicare, and the Healthcare Bridge

SKILL.md's retirement-planning guidance (claiming-age optimization, the spousal age-gap checks, the survivor "blackout period," and pricing the pre-Medicare healthcare bridge) depends on figures and rules that change annually or are easy to misremember. Confirm each against the sources below, and prefer the client's own SSA statement to any general estimate.

### What to verify, and where
- **Maximum benefit and the current-year COLA** — use the SSA's annual COLA fact sheet rather than a remembered number.
- **Claiming-age reductions and delayed-retirement credits** — SSA's Benefits Planner pages give the reduction schedule by birth year and full retirement age.
- **Spousal benefits and deemed filing** — a spousal benefit is payable only once the worker has filed (a worker who suspends also suspends benefits paid to others on their record), is capped at 50% of the worker's PIA at the spouse's full retirement age, is reduced if taken earlier, and earns no delayed retirement credits. For anyone born on or after January 2, 1954, filing for either their own or a spousal benefit is deemed a filing for both. SSA's spousal benefits pages cover the reduction percentages by age.
- **Survivor benefits, including the child-in-care and age-60 eligibility rules** behind the blackout-period analysis — use SSA's survivor benefits pages, and read the child-benefit and widow(er) sections separately.
- **The retirement earnings test** — relevant to anyone claiming before full retirement age while still working.
- **Medicare premiums and income-related surcharges (IRMAA)** — IRMAA is assessed on income from two years prior, which matters for planning large Roth conversions or a liquidity event near age 63–65.
- **Trust fund solvency** — the Trustees Report is the source for any "what if benefits are reduced" stress test; state the assumption used rather than treating it as a forecast.
- **Taxation of benefits** — a portion of benefits can be taxable depending on combined income; see IRS Publication 915.
- **Funding the years before claiming** — the bridge layout, break-even method, withdrawal-tax stacking and conversion economics are in [Retirement Decumulation](#retirement-decumulation-bridge-funding-withdrawal-taxes-roth-conversions-and-cash-buffers).

### Medicare premiums from 65 (2027)
Price these for each spouse from their 65th birthday for life, growing faster than general inflation (state the rate). The standard Part B premium rose from $202.90 (2026) to $209.40 (2027); the Part B deductible is $292.

| Household MAGI two years earlier — single | — married filing jointly | Part B monthly premium | Part D surcharge added to the plan premium |
|---|---|---|---|
| ≤ $112,000 | ≤ $224,000 | $209.40 | $0.00 |
| $112,001–$141,000 | $224,001–$282,000 | $293.10 | $15.40 |
| $141,001–$177,000 | $282,001–$354,000 | $418.80 | $39.70 |
| $177,001–$212,000 | $354,001–$424,000 | $544.40 | $64.00 |
| $212,001–$499,999 | $424,001–$749,999 | $670.00 | $88.30 |
| ≥ $500,000 | ≥ $750,000 | $711.80 | $96.40 |

- **Part D**: plan premiums vary; the 2027 base beneficiary premium (the national reference figure, not a quote) is $41.33 a month, and out-of-pocket drug costs are capped at $2,400 a year in 2027.
- **Medigap or Medicare Advantage**: Medigap premiums vary widely by state, age, plan letter and pricing method, so get quotes or use a clearly labeled assumption rather than a remembered figure. Medicare Advantage often has a low or zero premium but higher cost-sharing and network limits; don't price it as free.
- **IRMAA tiers are cliffs**: one dollar over a threshold triggers the whole surcharge for that tier. A Roth conversion, a large gain or the sale of a home two years before a Medicare year can cost more than its tax suggests. A life-changing event (retirement, death of a spouse) can be reported on Form SSA-44 to use current income instead.

### Marketplace (ACA) premium tax credits before 65
The enhanced credits of 2021–2025 expired at the end of 2025 and had not been restored for 2027 coverage as of late 2026 — check the current position before relying on this. Without them, households above 400% of the federal poverty line get no premium tax credit at all, and from tax year 2026 there is no cap on repaying excess advance credits. Eligibility uses the coverage year's MAGI, which in the bridge the household largely chooses: funding the bridge from taxable sales (only the gain counts) or Roth money keeps MAGI low, while Roth conversions and pre-tax withdrawals raise it. Some states add their own subsidies. Price the bridge both with and without a credit when MAGI is near the cliff.

### Sources
- [2027 Cost-of-Living Adjustment (COLA) Fact Sheet (SSA)](https://www.ssa.gov/news/en/cola/factsheets/2027.html) — 3.6% COLA for 2027; taxable maximum $192,300
- [2026 Cost-of-Living Adjustment (COLA) Fact Sheet (SSA)](https://www.ssa.gov/news/en/cola/factsheets/2026.html)
- [Retirement Age and Benefit Reduction (SSA Benefits Planner)](https://www.ssa.gov/benefits/retirement/planner/agereduction.html)
- [Receiving Benefits While Working (SSA Benefits Planner)](https://www.ssa.gov/benefits/retirement/planner/whileworking.html)
- [Survivor benefits (SSA)](https://www.ssa.gov/survivor)
- [Medicare Premiums (SSA Benefits Planner)](https://www.ssa.gov/benefits/medicare/medicare-premiums.html)
- [Medicare costs (Medicare.gov)](https://www.medicare.gov/basics/costs/medicare-costs) — 2026 and 2027 Part A, B and D figures, including the Part D out-of-pocket cap
- [2027 Medicare Parts A & B Premiums and Deductibles (CMS)](https://www.cms.gov/newsroom/fact-sheets/2027-medicare-parts-b-premiums-deductibles) — Part B premium, deductible and the 2027 Part B and Part D IRMAA tables
- [Medicare Part D 2027 National Average Monthly Bid Amount Information (CMS)](https://www.cms.gov/newsroom/fact-sheets/medicare-part-d-2027-national-average-monthly-bid-amount-information) — 2027 base beneficiary premium
- [9 Things to Watch for the 2027 ACA Open Enrollment Period (KFF)](https://www.kff.org/affordable-care-act/9-things-to-watch-for-the-2027-aca-open-enrollment-period/) — status of the enhanced premium tax credits and the 400% FPL cliff
- [Reports from the Board of Trustees (SSA)](https://www.ssa.gov/oact/TR/)
- [Publication 915 — Social Security and Equivalent Railroad Retirement Benefits (IRS)](https://www.irs.gov/publications/p915)
- [Retirement plan and IRA required minimum distributions FAQs (IRS)](https://www.irs.gov/retirement-plans/retirement-plan-and-ira-required-minimum-distributions-faqs)

---

## Equity Compensation and Investment Protections

SKILL.md instructs the reader to look for off-balance-sheet equity compensation before concluding a net worth snapshot, to treat unvested equity as a footnote rather than an asset, and to check a target-date fund's glide path against the money's real horizon. The sources below back those points.

### What to verify, and where
- **Tax treatment of stock options and equity awards** — option type (incentive vs. non-qualified) and the timing of income recognition drive the tax bill. Check whether withholding at vesting or exercise is likely to cover the household's actual marginal rate.
- **Capital gains treatment and holding periods** — governs what happens to shares after vesting or exercise.
- **SIPC coverage limits** — SIPC protects customers if a brokerage fails, not against market loss. Confirm what it does and does not cover before telling a client a position is protected; unvested awards are forfeitable, which is why this skill treats them as a footnote rather than an asset.
- **Target-date fund glide paths** — the SEC bulletin explains the "to" vs. "through" design distinction behind the vintage-versus-horizon check.

### Sources
- [Topic no. 427, Stock options (IRS)](https://www.irs.gov/taxtopics/tc427)
- [Publication 525 — Taxable and Nontaxable Income (IRS)](https://www.irs.gov/publications/p525)
- [Topic no. 409, Capital gains and losses (IRS)](https://www.irs.gov/taxtopics/tc409)
- [What SIPC Protects (SIPC)](https://www.sipc.org/for-investors/what-sipc-protects)
- [Target Date Funds — Investor Bulletin (Investor.gov)](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins/target-date-funds-investor-bulletin)
- [S corporation compensation and medical insurance issues (IRS)](https://www.irs.gov/businesses/small-businesses-self-employed/s-corporation-compensation-and-medical-insurance-issues) — the "reasonable compensation" standard for the Tier 4 S-corp election

---

## Retirement Decumulation: Bridge Funding, Withdrawal Taxes, Roth Conversions and Cash Buffers

The mechanics behind SKILL.md's guidance on the years between retirement and claiming. Every method here works from a handful of inputs the client can supply in conversation; statements and transaction exports make the inputs more precise but are never a precondition. State every assumption (return, inflation, gain share, tax brackets) next to the figures it produces, and label nominal versus current dollars.

### Laying out the bridge
One row per year from retirement to the claiming age, with these columns:

| Column | Notes |
|---|---|
| Living costs | Inflate at the stated rate, except a fixed-rate mortgage payment, which stays flat in nominal dollars until payoff |
| Education | Tuition and college costs that fall inside the window, placed by the child's actual grade |
| Healthcare | Pre-Medicare coverage for anyone under 65, plus Medicare premiums for anyone over it. Price it separately; healthcare usually inflates faster than general spending. An HSA can pay part of this column (see below), but don't treat it as a general tax-free source before 65 |
| Social Security received | Zero until the claiming age in the base case; filled in for an earlier-claiming comparison |
| Tax | Computed with the stacking method below, not a flat rate |
| Total drawn, and as % of the portfolio | The figure that answers "can we afford the bridge" |

Run at least a base case, a lower-return or lower-savings case, and a bad-start case (a market decline in the first year or two). Where the plan has a cash buffer, show its build-up years before retirement and its use during the bridge.

**State one pass/fail test before running any of them**, and apply it to every scenario and variant. A workable default: the plan passes if the portfolio meets the need through the planning horizon both at a low real return and in a bad-start case at the base return. Report each scenario as pass or fail against that test, with the margin, so a ratio of 1.01 isn't called "safe" in one table and "marginal" in another.

### The need at retirement
The portfolio target is set by spending minus guaranteed income (Social Security, pensions) for each year after the bridge, not only during it. Build the spending side from the household's current spending, then:

1. **Add back what is deducted from pay**, which transaction exports never see: health, dental and vision premiums, commuter benefits, FSA-funded spending, group-insurance buy-ups. Take the list from a recent pay stub and decide line by line what continues, stops or changes in retirement.
2. **Drop what stops**: retirement-plan and HSA contributions, payroll taxes, work costs, and the mortgage after payoff.
3. **Add health cover as its own line in every phase**: employer cover while working; private or marketplace cover before 65 for each spouse; Medicare from 65 for life (Part B, Part D, Medigap or Medicare Advantage — see [Retirement Income](#retirement-income-social-security-medicare-and-the-healthcare-bridge)), checked against the IRMAA brackets. Grow it faster than general inflation and state the rate.

For a couple retiring before 65, the Medicare line alone is often several hundred dollars a month per person, and it lasts for life; leaving it out understates the portfolio target materially.

### HSA withdrawals in the bridge
| Withdrawal | Before 65 | From 65 |
|---|---|---|
| Qualified medical expenses (including reimbursement of earlier expenses incurred after the HSA was opened, with receipts kept) | Tax-free | Tax-free |
| COBRA premiums; health premiums while receiving unemployment compensation; qualified long-term-care premiums (capped by age) | Tax-free | Tax-free |
| Individual-market (ACA) premiums | Taxable plus 20% additional tax (not a qualified expense) | — |
| Medicare Part A, B, D and Medicare Advantage premiums | — | Tax-free |
| Medigap premiums | — | Taxable as income, no additional tax |
| Anything else | Taxable as income **plus a 20% additional tax** | Taxable as income, no additional tax |

So in a withdrawal-order model, the HSA is not a third tax-free account after taxable and Roth before 65. Use it against the qualified part of the healthcare column, or against saved receipts, and otherwise leave it invested until 65. Each spouse can no longer contribute to an HSA once they enroll in Medicare, and a non-spouse beneficiary inheriting an HSA owes income tax on the whole balance, both of which favor spending it during the couple's lifetimes.

### Break-even age for a later claim
Compare the claiming options on **household** cash flows, not the worker's benefit alone. For a married couple, each month's figure is the sum of:

1. the worker's own benefit, from their claiming month;
2. the spouse's own benefit, from the spouse's claiming month;
3. the spousal top-up — 50% of the worker's PIA minus the spouse's own PIA, reduced if the spouse is under full retirement age when it starts — beginning **no earlier than the later of** the worker's filing month and the spouse's own filing month (and the spouse's 62nd birthday);
4. after the first death, the survivor benefit in place of the deceased's and the survivor's own (the survivor gets the larger of the two, not both).

Accumulate the streams for each option month by month from the earliest claiming date being compared, discounting each month's payment at a chosen real rate, and find the first month in which the later claim's cumulative value overtakes the earlier claim's. Report it at two or three real rates (0%, 2% and 4% is a useful spread): break-even moves several years later as the rate rises. When the worker's deferral also delays a spousal top-up, the lost spousal months can push break-even out by years; show them as their own line so the client can see the cost. Alongside it, report the portfolio value given up by waiting, measured at the later claiming age, and the survivor value of the higher benefit (the annual difference times the survivor's expected remaining years) — for a couple with a wide age gap, the survivor value often decides the question. Lead with the direction, and say when the answer is close.

### Withdrawal taxes by stacking
1. Total ordinary income: wages, pre-tax account withdrawals, Roth conversions, interest, and the taxable share of Social Security (up to 85% federally — IRS Publication 915).
2. Subtract the standard deduction (or itemized deductions) — from ordinary income first, then from gains if ordinary income is smaller than the deduction.
3. Tax the remaining ordinary income through the brackets.
4. Stack long-term gains and qualified dividends on top: the part that falls within the 0% band (see the thresholds table) is untaxed, then 15%, then 20%. Ordinary income fills the 0% band first, which is why conversions and pre-tax withdrawals can make gains more expensive.
5. Add the 3.8% net investment income tax on the lesser of net investment income and the amount by which modified AGI exceeds the threshold. The threshold is fixed in statute, so more households cross it every year.
6. Apply the state's rules. Some states tax gains as ordinary income; many exclude Social Security; Treasury interest is exempt from state income tax.

The gain share of each taxable sale comes from cost-basis figures (market value minus basis, divided by market value). Without them, run a range. Lot selection — selling high-basis lots first — lowers the gain share in the early years at the cost of a higher one later.

**In a model kept in today's dollars, the gain share rises over time.** Basis is fixed in nominal dollars, so its real value falls with inflation while the holdings grow. Gain share in year *t* ≈ 1 − (basis ÷ (1 + inflation)^t) ÷ real market value in year *t*, with new contributions added to basis as they are made. For example, holdings worth $100 with a $75 basis (25% gain), growing 4% a year real with 2.5% inflation and no new money, are worth about $219 in today's dollars after 20 years against a basis worth about $46: a gain share near 79%. Track basis in nominal dollars, or step the gain share up over the projection, rather than carrying today's figure forward.

### Roth conversion economics
- **Effective conversion cost** = (total tax for the year with the conversion − total tax without it) ÷ amount converted. Include the tax on gains realized to raise the cash for the conversion tax; leaving it out understates the cost when the tax is paid from appreciated holdings.
- **Compare against** the projected marginal rate (federal plus state) on required distributions once they start, with brackets indexed for inflation. The first distribution is the prior year-end pre-tax balance divided by the IRS life-expectancy factor (Publication 590-B, Appendix B). When the sole beneficiary is a spouse more than 10 years younger, the Joint and Last Survivor table applies instead of the Uniform Lifetime table, which produces smaller distributions — and so a weaker case for converting.
- **Watch the side effects**: Medicare income-related surcharges (IRMAA) use income from two years earlier; marketplace health-insurance subsidies, if any family member relies on them, can be lost; and a large conversion can push realized gains out of the 0% band.
- **Report a range, not a point.** Results are sensitive to the gain share, the future bracket and the valuation method. In particular, valuing gains left in a taxable account as taxable at liquidation favors realizing them early, while assuming a step-up at death does the opposite. Say which method was used.

### Cash buffer arithmetic
- **Build time from new savings**: years = ln(1 + target × y ÷ S) ÷ ln(1 + y), where S is annual new taxable savings and y is the after-tax cash yield. Divert savings for that many years before the retirement date.
- **Carrying cost**: roughly buffer × (expected investment return − after-tax cash yield) × years held. A buffer that is refilled to stay full is held for the whole bridge, so it costs more in normal markets than one spent down early.
- **Spending rule**: draw from the buffer only while the **market** (the portfolio's return index, or a broad index) is below its previous high, and refill once it recovers. Don't key the rule to the portfolio's balance: withdrawals alone keep the balance below its previous high, so a balance-based rule spends the buffer in normal markets. In a model, track a cumulative return index separately from the balance. Holding cash during a crash, and not having to sell at the bottom, is where its value comes from.

### Sources
- [Delayed Retirement Credits (SSA)](https://www.ssa.gov/benefits/retirement/planner/delayret.html) — credits stop at 70
- [Who can get Family benefits (SSA)](https://www.ssa.gov/family/eligibility) — a spouse qualifies only once the worker is entitled to (has filed for) retirement benefits; up to half the worker's benefit
- [Publication 969 — Health Savings Accounts and Other Tax-Favored Health Plans (IRS)](https://www.irs.gov/publications/p969) — qualified expenses, insurance premiums that qualify, and the 20% additional tax
- [Publication 915 — Social Security and Equivalent Railroad Retirement Benefits (IRS)](https://www.irs.gov/publications/p915)
- [Publication 590-B — Distributions from IRAs (IRS)](https://www.irs.gov/publications/p590b) — life-expectancy tables in Appendix B
- [Retirement plan and IRA required minimum distributions FAQs (IRS)](https://www.irs.gov/retirement-plans/retirement-plan-and-ira-required-minimum-distributions-faqs)
- [Rev. Proc. 2025-32 (IRS)](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) — 2026 capital gains thresholds
- [Net Investment Income Tax (Topic 559, IRS)](https://www.irs.gov/taxtopics/tc559)
- [Medicare Premiums (SSA Benefits Planner)](https://www.ssa.gov/benefits/medicare/medicare-premiums.html) — IRMAA and the two-year lookback

---

## Sizing Life Insurance: The Year-by-Year Survivor Gap

The steps behind SKILL.md's "Sizing Life Insurance." Run it once for each spouse's death. Work in today's dollars, state the inflation and discount rates, and keep every figure after tax.

### Laying out the survivor years
One row per year from the death to the chosen horizon (the youngest child's independence, or the survivor's own retirement):

| Column | Notes |
|---|---|
| Survivor's earnings | Stated assumption: continues, reduces, or stops for a period. Earnings before the survivor's full retirement age reduce *their* survivor benefit under the earnings test, not the children's |
| Survivor pensions | Employer or government survivor annuities, with their own start and stop dates |
| Social Security: parent's benefit | About 75% of the deceased's PIA while caring for a child under 16; stops when the youngest turns 16 |
| Social Security: each child | About 75% of the deceased's PIA until 18, or 19 while still in high school |
| Social Security: widow(er) | From 60 (about 71.5% of PIA, rising to 100% at the survivor's full retirement age); nothing between the parent's benefit ending and 60 — the blackout period |
| Family maximum | All benefits on one record are capped (roughly 150–180% of PIA); scale the parent's and children's benefits down proportionally when it binds |
| Spending | The household's spending without the deceased's personal costs; hold a fixed-rate mortgage payment flat in nominal terms |
| Health cover | If the deceased's employer provided it: COBRA for up to 36 months, then individual-market cost for the survivor and children, priced separately |
| Education | Costs in the years they fall, by each child's grade |
| Tax on the survivor's income | See filing status below; children's Social Security benefits are the child's income, not the parent's (IRS Publication 915) |
| Gap | Need (spending + health + education + tax) − income |

### Filing status steps down
- **Year of death**: the survivor can still file jointly.
- **Next two years**: qualifying surviving spouse — joint brackets and standard deduction — but only with a dependent child living at home, and only if not remarried.
- **After that**: head of household while a qualifying dependent remains, then single. Each step raises the tax on the same income.

### From gap to cover
1. Discount the yearly gaps at two or three real rates (for example 0%, 2% and 4%) and sum them.
2. Add one-time needs: final expenses, debts the survivor would want cleared, an emergency reserve.
3. Subtract existing resources: individual policies; group life (it ends with the job, so it may not be there in a later year); liquid assets that are not earmarked for the survivor's own retirement. Don't count retirement accounts the survivor will need after the horizon.
4. The remainder is the additional cover needed. Life insurance proceeds are generally received free of federal income tax; interest on proceeds paid in installments is taxable.
5. Report the direction first (covered, or short by roughly how much), then the range across discount rates, and the years that drive it — usually the early years and the blackout period.

A 10–12 times income rule of thumb is a sanity check, not a method: it ignores survivor benefits, the tax and filing-status changes, and the uneven timing of the gap.

### Sources
- [Survivor benefits (SSA)](https://www.ssa.gov/survivor) — eligibility and benefit percentages for widow(er)s, parents caring for children, and children
- [Receiving Benefits While Working (SSA Benefits Planner)](https://www.ssa.gov/benefits/retirement/planner/whileworking.html) — the earnings test
- [Publication 501 — Dependents, Standard Deduction, and Filing Information (IRS)](https://www.irs.gov/publications/p501) — qualifying surviving spouse and head of household rules
- [Publication 915 — Social Security and Equivalent Railroad Retirement Benefits (IRS)](https://www.irs.gov/publications/p915) — benefits paid to a child are the child's income
- [Life insurance & disability insurance proceeds (IRS)](https://www.irs.gov/faqs/interest-dividends-other-types-of-income/life-insurance-disability-insurance-proceeds)
- [COBRA continuation coverage (U.S. Department of Labor)](https://www.dol.gov/general/topic/health-plans/cobra) — continuation rights; the 36-month period for a spouse and dependents after the employee's death is in 29 U.S.C. §1162(2)(A)(iv)
