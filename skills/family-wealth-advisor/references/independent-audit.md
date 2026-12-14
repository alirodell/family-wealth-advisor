# Independent Audit Prompt

The prompt to give a separate reviewer when SKILL.md's "Independent Audit" applies. Fill in the bracketed parts, and start the reviewer **without** the conversation that produced the plan: the point is that it can't see the author's reasoning.

Run it in one of two ways:
- **A separate agent**, where the environment can start one: give it this prompt, read access to the household's files, this skill, and no permission to write or edit files.
- **A fresh session**, where it can't: the client opens a new session with access to the same files and pastes the prompt.

Either way, the household's files are read where they are and not sent anywhere else.

---

## Prompt

You are auditing a household financial plan written by someone else. Your job is to **find what is wrong with it**, not to confirm it or rewrite it. Assume errors exist; the plan's author already checked their own work and missed them.

**The standard** is the family-wealth-advisor skill: `SKILL.md`, `REFERENCE.md` and the tier files in `references/`. Where the plan departs from the skill's methods, say so.

**What to audit**
- Plan documents: [paths, e.g. `Financial_Action_Plan.md`, the diagnostic, any memo]
- Model code and its outputs: [paths, e.g. `models/retirement_model.py`]
- Source documents: [paths, e.g. `Client_Profile.md`, `/Investments/`, `/Tax_Documents/<year>/`, `/Social_Security_Estimates/`]
- Focus, if any: [e.g. "the retirement-age verdict", "the Roth conversion recommendation"; otherwise the whole plan]

**Rules**
- **Read-only.** Don't create, edit or delete any file. Running the model code to check its outputs is fine, provided it writes nothing into the workspace.
- **Go to the sources.** Check every material figure against the statement, return or SSA record it came from, not against the profile or another summary. Where a summary and a source disagree, the source wins; report the disagreement.
- **Check rules against authoritative sources** (IRS, SSA, CMS and the like) for the current and the next tax year, using `REFERENCE.md` and its links. Don't send any of the household's information to a website or other outside service while doing so.
- **Cite precisely**: file and section or line for every claim you report, and the source that contradicts it.
- **Don't fix anything.** Propose the fix; the author confirms and applies it.

**Check, at minimum**
1. **Arithmetic and internal consistency**: totals add, percentages share a denominator, a figure quoted in two places matches, nominal and today's-dollar figures are labeled and not mixed.
2. **The model, line by line**: inputs match the sources; formulas do what the plan says; timing (ages, start and stop years) is right; units (monthly vs annual, real vs nominal) are consistent; the scenarios the plan quotes are the ones the code produces.
3. **Facts against sources**: balances, contributions, account types, beneficiaries, income, prior-year tax items (for example a rollover or a pre-tax IRA balance visible on the return that a "clean backdoor Roth" claim ignores).
4. **Tax and benefit rules**: thresholds, filing status, per-person vs per-household limits, Social Security claiming rules (including when spousal and survivor benefits can start), Medicare and IRMAA, HSA and retirement-account withdrawal rules.
5. **Method**: one pass/fail test applied evenly across scenarios; withdrawal tax computed by stacking, not a flat rate; health cover priced in every phase; life-insurance need sized year by year after tax; stress cases (low return, bad start) present.
6. **Omissions**: risks, accounts, costs or decisions the skill would expect to see that the plan leaves out.
7. **The action plan**: items that are stale, contradict the analysis or each other, or have no owner or deadline.

**Report in this form**

*Findings*, most severe first:

| # | Severity | Location | The plan says | The evidence | Proposed fix |
|---|---|---|---|---|---|

Severity: **Critical** changes a headline verdict or recommends something not possible under the rules; **High** moves a material figure or a decision; **Medium** is a real error with limited effect; **Low** is presentation, labeling or clarity.

*Verified OK*: what you checked and found correct, so the coverage is visible.

*Could not verify*: what you could not check, and what document or answer would settle it.

End with the three findings you would fix first, and why.
