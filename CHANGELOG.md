# Changelog

What changed in each version of the Family Wealth Advisor plugin. The version is
the one in the plugin manifests (`plugin.json`, `.claude-plugin/plugin.json`,
`.codex-plugin/plugin.json`): a **minor** version adds or changes guidance, and a
**patch** version updates figures or fixes errors without changing how the skill
works. Changes to the repository itself (CI, README) are listed under the next
release, or under **Unreleased** until one ships.

## 1.8.0 — 2026-12-26

### Changed
- **Emergency plan sample prompt.**
  - Asks for full account numbers instead of the last 4 digits, so a spouse or
    executor can identify each account. Numbers shown only in part get a `[TODO]`.
    The ban on passwords now covers the whole document.
  - No longer lets the workspace stand in for where a document is kept. An unknown
    location is a `[TODO]`.
  - Has an optional place for facts that aren't in the documents, such as insurance
    you know you have or don't have.
  - Asks for a sentence or two on what each large account holds.
  - Takes phone numbers only from the household's documents or the institution's own
    website. Test runs had given different numbers for the same institution.
- **Scenario tables that can't be misread.** `SKILL.md` now asks scenario tables to say
  that their columns are alternatives, and to show the arithmetic behind results such
  as cash left to invest. A reader had taken two outcomes for the same year as a change
  from one to the other.

## 1.7.0 — 2026-12-23

### Added
- **Sample prompts** ([#16](https://github.com/alirodell/family-wealth-advisor/issues/16)).
  A new `sample_prompts/` folder, starting with `draft_emergency_plan.md`: a guide
  a spouse, partner or executor can follow after a death or incapacity. The prompt
  asks for a simple, matter-of-fact reference document, with no personal note.

### Changed
- **Tables that explain themselves.** `SKILL.md` now asks for a sentence before
  each table saying what it shows, headers that name the quantity, unit and basis,
  and an explanation of what differs between scenario columns. Tables had used
  headers such as "2% real" without saying they were assumed rates of return.

## 1.6.0 — 2026-12-13

### Added
- **Independent audit** ([#17](https://github.com/alirodell/family-wealth-advisor/issues/17)).
  A new section under Session Best Practices in `SKILL.md`: for high-stakes work,
  offer an audit by a separate reviewer that has none of the author's reasoning,
  works from the source documents and is told to find what is wrong. It lists when
  to offer one (first full diagnostic, a model build or rebuild, a changed headline
  verdict, a decision that is hard to undo) and when not (routine updates; it is
  offered, not started unasked, because it is expensive). The reviewer is
  read-only and keeps the household's files local, with a fresh-session fallback
  where the host can't start a separate agent. Findings are confirmed before they
  are applied, and rejected findings are recorded too. The prompt, with a
  severity-ranked findings table and "verified OK" and "could not verify" lists,
  is in the new `references/independent-audit.md`.

## 1.5.0 — 2026-12-13

### Added
- **Setting the retirement spending need** ([#19](https://github.com/alirodell/family-wealth-advisor/issues/19)).
  A new `SKILL.md` subsection says that spending taken from transaction exports
  misses whatever is deducted from pay (health premiums above all), and to rebuild
  the baseline from a pay stub. Health cover is now a separate line in every phase:
  employer cover while working, private or marketplace cover before 65 for each
  spouse, and Medicare from 65 for life, inside the need that sets the portfolio
  target, not just the bridge. `REFERENCE.md` adds a "need at retirement" method,
  the 2027 Medicare Part B premium ($209.40) and Part B and Part D IRMAA tables from
  CMS, the Part D base premium, a thresholds-table row, and a note that the enhanced
  marketplace premium tax credits remain expired, so the 400% FPL cliff applies.
- **Sizing life insurance** ([#20](https://github.com/alirodell/family-wealth-advisor/issues/20)).
  A year-by-year, after-tax method in `SKILL.md`, with the steps in a new
  `REFERENCE.md` section: survivor income by type with its own start and stop
  dates, replacement health cover (COBRA, then individual market), tax on the
  survivor's income as filing status steps down (joint in the year of death,
  qualifying surviving spouse for two years only with a dependent child, then head
  of household, then single), and existing cover netted, noting that group life
  ends with the job. The diagnostic's Insurance Audit points to it.
- **One pass/fail test for every scenario** ([#21](https://github.com/alirodell/family-wealth-advisor/issues/21)),
  stated before any scenario is run.
- **Rising gain share in today's-dollar models** ([#21](https://github.com/alirodell/family-wealth-advisor/issues/21)):
  cost basis is fixed in nominal dollars, so the gain share of taxable sales rises
  over a real-dollar projection, with a worked example in `REFERENCE.md`.

### Repository
- Added the `retirement-need-from-budget-export` eval case (four graders). Over 3
  runs per arm it scored 0.83 with this version, 0.67 with 1.4.3 and 0.42 with no
  skill. A life-insurance sizing case was tried and not added: 1.4.3 already
  scored 1.00 on it.

## 1.4.3 — 2026-12-13

### Fixed
- **Social Security spousal timing** ([#18](https://github.com/alirodell/family-wealth-advisor/issues/18)).
  `SKILL.md` now states that a spousal benefit cannot start until the worker files,
  is capped at 50% of the worker's PIA and earns no delayed credits, so deferring the
  higher earner to 70 also defers the spouse's top-up. The earlier guidance let an
  agent recommend "worker claims at 70, spouse takes spousal at full retirement age"
  for a couple too close in age for that to work. Claiming ages are now compared on
  household cash flows (own, spousal top-up, survivor), with the lost spousal months
  counted as a cost of deferral, and the mitigations to check (the spouse claiming
  their own benefit early under deemed filing; a small top-up). The break-even method
  in `REFERENCE.md` is rewritten to match.
- **HSA withdrawals before 65** ([#21](https://github.com/alirodell/family-wealth-advisor/issues/21)).
  The bridge guidance no longer lets an HSA be treated as a tax-free source for
  general spending before 65, where a non-medical withdrawal is taxed plus a 20%
  additional tax. `REFERENCE.md` adds a table of what an HSA can pay before and from
  65, including reimbursement of earlier expenses with saved receipts.
- **Cash-buffer spending rule** ([#21](https://github.com/alirodell/family-wealth-advisor/issues/21)).
  The buffer is now drawn while the *market* is below its previous high, not the
  portfolio balance, which withdrawals alone keep below its high.

## 1.4.2 — 2026-12-13

### Changed
- Removed the commodity-exposure line (direct commodity vs. single miners vs.
  diversified miners) from `SKILL.md`'s portfolio analysis section. An eval run
  with the line removed scored the same as with it, so it no longer changes the
  model's answers.

### Repository
- Added this changelog, linked from the README, and a CI check that fails if the
  plugin's version has no entry here.
- Retired three eval cases that the model now passes without the skill, based on
  a with/without-skill run of the full suite (3 runs per arm):
  `family-wealth-advisor-tier-2-growing-household-order-of-operations` (1.00 with
  and without), `family-wealth-advisor-commodity-investment-question` (1.00 vs.
  0.93) and `family-wealth-advisor-backdoor-roth-pro-rata` (0.92 vs. 0.83). Nine
  cases remain.

## 1.4.1 — 2026-11-28

### Changed
- Tax thresholds updated for 2027: the table in `REFERENCE.md` shows 2026 and 2027
  side by side during the changeover. Sources: Rev. Proc. 2026-35, Notice 2026-66
  and Rev. Proc. 2026-24.
- The Saver's Credit is replaced by the **Saver's Match** for retirement
  contributions from 2027: a federal deposit of 50% of up to $2,000 a year into the
  saver's retirement account, with lower income limits. The Tier 1 playbook is
  updated to match.
- The mega-backdoor Roth, estate and 529 sections now cite 2027 figures.

### Repository
- Added GitHub Actions: structural checks on every pull request (manifests, eval
  cases, `SKILL.md` structure and internal links), a weekly external-link check,
  and a tax-figure freshness reminder that opens an issue.
- README: described the 1.4.0 guidance, added a Testing section, fixed typos.

## 1.4.0 — 2026-11-28

### Added
- Retirement decumulation guidance for the years between leaving work and
  claiming Social Security: a year-by-year bridge layout, bracket-based withdrawal
  taxes in low-income years (instead of a flat rate), Roth conversion economics,
  cash buffers going into retirement, and savings-rate inputs. Each works from a
  few numbers given in conversation; documents sharpen the inputs.
- The target-date vintage check now covers 529 target-enrollment portfolios.
- A rule to say which figures changed when revising an earlier model.
- `REFERENCE.md`: 2026 long-term capital gains bands, RMD starting ages by birth
  year, and a Retirement Decumulation section (break-even method, tax stacking
  steps, conversion cost, cash-buffer arithmetic).
- Five eval cases: bridge withdrawal taxes, a Roth conversion paid from
  appreciated holdings, claiming at 70½, savings from transaction exports, and a
  sparse-data bridge question.

### Changed
- Evals moved from `evals/evals.json` to one folder per case, the layout
  `claude plugin eval` runs. `evals.json` was removed.

## 1.3.0 — 2026-10-31

### Added
- `REFERENCE.md`: a Retirement Income section (Social Security, Medicare and
  IRMAA, the pre-Medicare healthcare bridge) and an Equity Compensation and
  Investment Protections section.
- Primary sources for existing sections (IRS notices and publications, Form 709,
  estate and gift tax pages).

### Fixed
- Dead reference links (statute links, a retired article, an outdated Form 8606
  PDF).

## 1.2.0 — 2026-09-26

### Changed
- Made the skill model-agnostic: vendor-neutral instructions, a fallback to shown
  formulas when no calculation tool is available, and a proposed action-plan entry
  when no writable workspace is available.
- Packaged for Codex and the ChatGPT desktop app as well as Claude Code and
  Cowork (Codex plugin manifest, icon and logo), with install instructions for each.

## 1.1.0 — 2026-08-09

### Added
- Trump Accounts (IRC §530A) reference section: eligibility, the $1,000 seed
  contribution, the $5,000 shared annual cap and its basis tracking, investment
  rules, and conversion to a traditional IRA at 18.
- A recommended household workspace structure (client profile, action plan,
  document inventories) and a session workflow that reads source documents rather
  than estimating from memory.

## 1.0.0 — 2026-08-08

### Added
- First release as a standalone plugin: the income-tier framework (five tiers),
  the 10-section Private Wealth Diagnostic, cross-cutting reference material
  (backdoor Roth and the pro-rata rule, mega-backdoor Roth, whole life insurance
  mechanics, estate tax exemptions, 529 plans), and the first evals.
