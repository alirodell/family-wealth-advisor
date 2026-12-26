# Draft an Emergency Financial Plan

Use this prompt to draft a plain-language guide your spouse, partner or
executor can follow in case of an emergency or if you were to become incapacitated. It combines two
things: a directory of what you own and where it is, and a staged action plan
for the first week, month, quarter and year.

**Works best with:** a workspace holding `Client_Profile.md` and an
`Investments/` folder of recent statements (see the README's *Setting up your
workspace*). Insurance policies and estate documents (will, trust, powers of
attorney) make it more complete but aren't required. Anything the model can't
find in your documents is left as a `[TODO]` for you to fill in rather than
guessed.

**Before you run it:** replace the bracketed placeholders. Rerun it once a
year, or after any big change, to keep the directory current.

**Privacy:** the guide lists full account numbers, so the person using it can
identify each account when they contact an institution. It never includes
passwords. Treat the finished document like a will or passport: store it
somewhere secure, don't email it unencrypted, and tell the person it's written
for where to find it.

---

## Prompt

```text
Please draft an Emergency Financial Plan for my family: a document my
[spouse/partner/executor] can follow if I die or become incapacitated.

Who it's for: [Name], who [is / is not] involved in our day-to-day finances.
Write for them in plain language and explain every financial term the first
time it appears.

Keep it simple and matter of fact. This is a reference document, not a letter
or counseling: give facts, instructions, deadlines and the reason for a step
where it matters. Don't include a personal note, reassurance, sympathy,
encouragement, or remarks about feelings or about how we divided the work. Write
"The joint checking account pays the mortgage", not "I always handled the bills
for us".

Use the documents in this workspace (Client_Profile.md, the Investments/
folder and its inventory, tax returns, insurance and estate documents if
present) as the source of truth. Don't estimate any balance or account
detail you can't find. Leave a clearly marked [TODO] for me instead.

Facts that may not be in the documents (optional): [insurance I know I have or
don't have, where the original will is kept, accounts with no statement here].
Use these as given, and note that they came from me.

Include full account numbers, copied exactly from the documents. If a document
shows only part of a number, give that part and leave a [TODO] for the rest.
Never include passwords anywhere in the document.

The plan should include:

1. Where things stand: net worth, how much cash we can reach quickly and how
   many months of spending it covers, and whether anything is urgent. If
   nothing is, say so plainly.
2. An asset directory: every account, policy, property and debt, with the
   institution, account type, full account number, approximate value and
   as-of date. For each large account, add one or two sentences on what it
   holds. For each one, say how [Name] gets access: joint owner,
   named beneficiary / TOD, spousal rollover, successor owner, or probate.
   Flag any account where that route is unclear or the beneficiary needs
   checking.
3. Bills and autopays: what comes out of which account, so [Name] knows
   which account has to stay funded.
4. Income changes: which income stops, which continues, and which new money
   may arrive (life insurance, Social Security survivor benefits, unvested
   equity, deferred compensation, final pay).
5. A staged action plan with separate tracks for death and for incapacity:
   - First week
   - First 30 days
   - 30 to 90 days
   - 3 to 12 months (retirement account rollovers, retitling, tax filings,
     revisiting the investment plan)
   For incapacity, cover powers of attorney, healthcare proxy, accessing
   accounts held only in my name, and disability insurance.
6. Things not to do: a "no major decisions for 6 to 12 months" rule, red
   flags for high-pressure sales, and which accounts to leave alone.
7. Key contacts: institutions with phone numbers, plus advisor, estate
   attorney, CPA, employer HR/benefits and insurance agent. Use [TODO] for
   any I haven't given you. Take phone numbers only from my documents or the
   institution's own website, and say which. If you can't confirm a number
   there, leave a [TODO]. This applies to every phone number in the guide.
8. Where documents live: the will, trust, POA, insurance policies, deeds,
   tax returns, the password manager and safe deposit box. Describe
   locations only. Don't use this workspace as the location. If I haven't
   said where a document is kept, leave a [TODO].
9. A one-page summary table of all accounts. It must reconcile with the
   directory in section 2.
10. A glossary of every financial term used.
11. A maintenance section: when this was last updated, what triggers an
    update (new account, job change, birth, move, beneficiary change), and a
    short list of my open TODOs.

Before you finish, check that every account in the summary table appears in
the directory, that the account numbers and values match, and that the totals
add up. List any gaps you couldn't fill from my documents.

Output as a .docx titled "[Family] Emergency Financial Guide – [Month Year]",
marked confidential.
```
