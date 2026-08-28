# FAFSA & Financial Aid Assistant — Design

**Date:** 2026-08-28
**Status:** Approved design, pending implementation plan
**Target cycle:** 2027-28 FAFSA (opens ~Oct 1, 2026; uses 2025 tax year)

---

## 1. Purpose

Get a family from "we have no idea what any of this means" to sitting down at
studentaid.gov with every answer already decided, every document in hand, and a
predicted Student Aid Index — then to a side-by-side comparison of what each
college will actually cost.

The primary user is a North Carolina family with a high-school senior applying
to mostly private North Carolina colleges. The app is built to be usable by any
family, but NC is the deeply-curated state.

## 2. Hard constraints

**No submission.** There is no public API to file a FAFSA or CSS Profile.
Nothing may claim to file on the family's behalf. The app prepares, explains,
estimates, and tracks deadlines. The family transcribes into the official sites.

**Local-only.** No accounts, no database, no server-side persistence. All
answers live in browser `localStorage` as one versioned JSON document. SSNs and
financial data never leave the device. The only network calls are to the
College Scorecard API through a server proxy that sends *no user data* — only a
school identifier.

**Estimates are labeled as estimates.** Every computed dollar figure displays
which award year's federal tables produced it. A persistent disclaimer states
that only a school's financial aid office issues an actual award.

**Never advise misreporting.** Content teaches legitimate positioning only:
which assets are and are not reportable, how the "most financial support"
parent determination actually works, how asset timing relative to the filing
date matters. Content that suggests misstating a fact is a defect.

## 3. Non-goals for v1

- Outside/third-party scholarship matching (Fastweb-style marketplaces)
- Institutional *merit* scholarship matching by name
- Independent-student paths (age 24+, veteran, foster care, dependency override)
- Contributors without an SSN
- Accounts, sync, multi-device
- Deep eligibility rules for states other than North Carolina

Independent students and no-SSN contributors are the most valuable deferred
items and should be the first candidates for v2.

## 4. Scope decisions

| Decision | Choice |
|---|---|
| Aid tiers covered | Federal, state (NC deep), institutional need-based |
| Merit scholarships | Not matched by name; academic data used for packaging signal |
| Data residency | Browser localStorage only, export/import to file |
| Flow style | Full wizard, plain-English explanation on every question |
| Household paths | Married/together (foundation) + divorced/separated/remarried |
| CSS Profile | Full module — required at 8+ NC private colleges |
| Academic profile | Full — drives preferential-packaging estimates |
| Appeals | Full builder including drafted letter |

## 5. Key domain facts the app must encode

These are the rules families most often get wrong. They are current as of the
FAFSA Simplification Act and supersede most pre-2024 advice, including the
source video that prompted this project.

- **SAI replaced EFC** (2024-25 onward). SAI can be negative, floored at −$1,500.
- **Number in college no longer divides the contribution.** It is still
  collected but no longer reduces SAI. Families with multiple students in
  college are routinely blindsided by this.
- **Family farm and small business net worth are now reportable assets.**
- **Every contributor needs their own FSA ID** (student, each parent,
  stepparent) and each must consent to the IRS Direct Data Exchange.
  **Refusing consent makes the student ineligible for federal aid entirely** —
  not merely inconvenienced.
- **Divorced/separated parents:** the contributor is the parent who provided
  the **most financial support**, not the parent the student lived with most.
  If that parent has remarried, the stepparent's income and assets count.
- **Retirement accounts and primary residence are not reportable** on FAFSA.
  The CSS Profile *does* ask about home equity.
- **Prior-prior tax year:** the 2027-28 FAFSA uses the **2025** return.

## 6. North Carolina specifics

NC is the deeply-curated state pack and a first-class Phase 1 feature.

**NC Need-Based Scholarship (private college students)** — administered by
NCSEAA, up to **$7,640/year** for NC residents enrolled at least half-time
(6+ credit hours) at a qualifying NC private college. The FAFSA is the
application; no separate form.

Its eligibility rule is the single highest-value fact in the app: the applicant
must meet the requirements for the Federal Pell Grant **except the SAI used for
Pell awards**. A family whose SAI is too high for Pell can still receive this
grant. The engine must model this as a distinct predicate rather than gating it
behind Pell eligibility, and the UI must surface it explicitly to any NC family
who fails the Pell test.

**NC FAFSA deadlines:** UNC System June 1; community colleges Aug 15; **private
institutions "as soon as possible."** The private-college deadline is not a
date — it is a first-come-first-served pool. The deadline output therefore leads
with a countdown to the FAFSA opening and a file-immediately directive.

**CSS Profile required at NC privates** including Duke, Davidson, Wake Forest,
Elon, Guilford, Johnson C. Smith, Queens University of Charlotte, and Salem
College.

Also to be curated into the NC pack during implementation: Forgivable Education
Loans for Service (FELS), NC Teaching Fellows, Golden LEAF Scholarship, and the
current status of any consolidated legislative tuition grant programs.

**All NC figures above require verification against NCSEAA before release.**

## 7. Architecture

```
content/questions/fafsa/    FAFSA question bank (data, not code)
content/questions/profile/  CSS Profile question bank, same shape
content/questions/academic/ Student academic profile
engine/sai/                 SAI formula. Pure functions. No I/O.
engine/eligibility/         SAI + cost + enrollment -> Pell, SEOG, FWS, loans
engine/institutional/       Per-school grant and net price estimates
engine/appeal/              Trigger detection and letter generation
data/award-years/2027-28/   Annual federal tables
data/state-packs/nc.ts      NC programs, rules, deadlines
data/schools/               One curated pack per school
app/                        Wizard UI, outputs, appeal builder
app/api/schools/            College Scorecard proxy (API key stays server-side)
```

**Stack:** the existing Next.js 15 App Router / React 19 / TypeScript /
Tailwind 4 scaffold. The unrelated "KILN" README and its Google Places
references are removed as the first implementation task.

**The load-bearing separation:** the SAI formula and its dollar tables are the
parts that go stale annually. Tables live in `data/award-years/<year>/` as
plain data. The 2028-29 update is a new directory plus a verification pass, not
a code change. Engines are pure functions taking `(answers, tables)` — no
imports from `app/`, no network, no clock.

## 8. Data model

One versioned JSON document in `localStorage`:

```
{
  schemaVersion: number,
  awardYear: "2027-28",
  student: { ... },
  contributors: [ { role, ...answers } ],
  academic: { ... },
  schools: [ { id, ...curatedPack, userDeadlineOverrides } ],
  profileAnswers: { ... },
  meta: { createdAt, lastModified, tablesVersion }
}
```

Requirements:
- **Export to file / Import from file** — backup, carry forward to next year's
  re-file, and hand to another family.
- **Erase everything** — one visible, confirmable button.
- Schema migrations by `schemaVersion` so a saved document survives upgrades.

## 9. Question bank format

Every question is a data object with six content fields:

| Field | Purpose |
|---|---|
| `official` | Verbatim wording, so it matches the real site |
| `plain` | What it is actually asking |
| `whereToFind` | e.g. "Form 1040, line 11" |
| `commonMistake` | The specific error families make here |
| `saiEffect` | Direction and magnitude, honestly stated |
| `showIf` | Predicate over prior answers; drives skip-logic |

Plus `id`, `type`, `validation`, `contributor` (whose question it is), and
`officialUrl`.

The two banks share one renderer. Roughly 60% of CSS Profile questions overlap
FAFSA answers; the Profile wizard carries those forward and asks only the
delta — home equity, non-custodial parent, siblings' K-12 tuition, business and
real-estate detail. That reuse is why Profile is an increment, not a second
project.

## 10. SAI engine

Pure TypeScript implementing the federal need-analysis formula for a dependent
student:

1. Parent available income = AGI + untaxed income − allowances (income
   protection allowance by family size, payroll taxes, federal tax paid)
2. Parent asset contribution = reportable net worth × conversion rate
3. Adjusted available income → progressive assessment table → parent contribution
4. Student contribution = income above protection allowance + share of student assets
5. SAI = parent + student contribution, floored at −$1,500

Pell derivation: family size against federal poverty guidelines determines
maximum/minimum Pell eligibility; the SAI-based schedule is the fallback path.

**Verification requirement.** The Department of Education publishes exact
constants annually in its SAI Formula Guide. The 2027-28 guide may not be
published yet. No constant may be written from memory. The implementation plan
includes a task to obtain the current published guide and verify every value.
If 2027-28 tables are unavailable, the app uses 2026-27 and labels every output
with the table year actually used.

## 11. Institutional engine

Combines SAI, the school's cost of attendance, its published percentage of
demonstrated need met, and the student's position in its applicant pool into an
estimated institutional grant and projected net price.

**Preferential packaging.** Colleges give better need-based packages to students
they want more. Scorecard publishes test-score percentiles per school, so the
academic profile produces a positioning signal: above a school's 75th
percentile predicts better-than-average institutional aid; mid-pool predicts
average. This is why the academic profile earns its place without merit matching.

**Net Price Calculators.** Every college is federally required to host one, and
for a specific school it is more accurate than anything computed here because it
uses that school's real formula. Each school pack links directly to its NPC, and
the UI presents the NPC as the authoritative check on our estimate.

**School pack fields:** CSS Profile required (bool), FAFSA priority deadline,
Profile deadline, percent of need met, average institutional grant, cost of
attendance, test-score percentiles, NPC URL, aid office contact.

Seed packs: Duke, Davidson, Wake Forest, Elon, High Point, Campbell, Queens
University of Charlotte, Meredith. To be pruned and extended against the
family's real list.

## 12. Outputs

1. **Answer sheet** — every applicable question answered, in official FAFSA
   order, **split by contributor**, because each contributor logs in separately.
   Printable.
2. **Aid projection report** — SAI, Pell estimate, NC Need-Based Scholarship
   eligibility, and subsidized/unsubsidized loan limits by year. Per-school net
   price is appended in Phase 3 once school packs exist.
3. **Deadline calendar** — federal and NC state dates in Phase 1; each school's
   priority and Profile dates are added in Phase 3 with the school packs.
   First-come-first-served pools flagged loudly. Exports `.ics`.
4. **Document checklist** — tailored: divorced parents changes which return is
   needed; self-employment adds Schedule C; a stepparent adds theirs.
5. **School comparison table** — every school side by side: sticker price,
   estimated institutional grant, federal and state aid, projected out-of-pocket,
   deadlines, and which forms each school demands.

## 13. Appeal builder

Detects qualifying triggers (job loss, income drop, divorce, medical bills,
death in the family), distinguishes **professional judgment** (recalculating
aid on changed circumstances) from **dependency override** (declaring a student
independent) — different processes, different evidence — and drafts a
documented letter per school with the specific evidence that office will request.

Used in spring, after award letters arrive.

## 14. Phasing

| Phase | Contents | Driver |
|---|---|---|
| **1 — by Oct 1, 2026** | FAFSA wizard, SAI engine, NC state pack, outputs 1–4 (federal + NC scope only) | FAFSA opens; NC private-college money is first-come-first-served |
| **2 — Oct/Nov 2026** | CSS Profile module, academic profile | Profile opens Oct 1, but most school deadlines fall Nov–Feb |
| **3 — Nov/Dec 2026** | School packs, institutional engine, comparison table, appeal builder | Award letters arrive in spring |

## 15. Testing

- **Engines:** unit tests against worked examples from ED's published formula
  guide. This is the highest-value test surface — a wrong constant produces a
  confidently wrong dollar figure the family acts on.
- **Skip-logic:** property tests that no household configuration reaches an
  unanswerable or contradictory state.
- **Content:** a lint pass asserting every question has all six content fields
  populated and a valid `officialUrl`.
- **Persistence:** round-trip export/import, and migration tests across
  `schemaVersion` bumps.

## 16. Verification tasks required before release

1. Every SAI constant checked against ED's published SAI Formula Guide.
2. NC Need-Based Scholarship award amount, eligibility rule, and deadline
   confirmed with NCSEAA.
3. CSS Profile requirement confirmed per school with each aid office.
4. 2027-28 FAFSA opening date confirmed once ED announces it.
5. Federal loan limits confirmed for the 2027-28 year.

No dollar figure ships unverified.

## 17. Open questions

- The family's actual school list, to replace the seed packs.
- Whether named merit-scholarship matching gets added on top of the academic
  profile (small increment, mostly curation).
