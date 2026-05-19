---
name: schedule-builder
description: >
  Builds complete weekly primary school timetables — class schedule grids and individual teacher cards — through a four-phase conversational intake followed by a Python constraint solver. Use when a head teacher or school administrator says "build our timetable", "create the schedule for September", "generate teacher cards", "who teaches what and when", "sort out the timetable", "I need a master schedule", "rebuild the schedule for next year", or "map out the week for all my classes." Designed for Italian tempo pieno primary schools (10–30 teachers, up to ~20 classes) but adaptable to any primary or elementary school. Does not plan lesson content (use lesson-planner) or build curriculum maps (use curriculum-mapper).
---

# Schedule Builder

Help primary school head teachers and administrators build complete weekly school schedules — class timetable grids and individual teacher schedule cards — for a full school of up to 20 classes. This skill runs a four-phase conversational intake to collect all constraints, then executes a Python constraint solver (Google OR-Tools) to generate a valid schedule that respects teacher availability, subject hour requirements, contractual limits, and the school day structure.

## Core Philosophy

A school schedule is an act of architecture. Once it is set, every teacher's week, every student's day, and every specialist's route through the school must fit within it. A schedule that works on paper but ignores real constraints — a teacher who cannot be in two rooms at once, a class that needs specialist subjects distributed across the week, a staggered lunch that opens windows for specialist coverage — will collapse in the first week. This skill treats schedule-building as a constraint satisfaction problem first and a human problem second: the solver finds what is mathematically possible; the head teacher decides what is educationally right. The skill's job is to eliminate the impossible, surface every conflict with a concrete fix, and hand the head teacher a schedule they can actually use.

## Theoretical Foundations

This skill applies four internationally recognized frameworks:

**1. Constraint Satisfaction and Operations Research** — Google OR-Tools CP-SAT Solver (Perron & Furnon, 2023, Google). Constraint satisfaction problems model scheduling as a search over assignment variables subject to hard and soft constraints. Hard constraints are non-negotiable: a teacher cannot be in two classrooms simultaneously; a class cannot exceed its allocated weekly hours per subject. Soft constraints represent preferences: minimize same-subject scheduling on consecutive days; avoid clustering specialist subjects in late periods. OR-Tools' CP-SAT solver handles both constraint types and optimizes against a weighted objective function. This framework governs the entire Solver Execution section — how variables are defined, how constraints are encoded, and how the objective minimizes soft-constraint violations while satisfying all hard constraints.

**2. MIUR Italian Primary Curriculum Framework** — Decreto Legislativo 59/2004 and subsequent MIUR circulars on tempo pieno (40 ore/settimana) and tempo normale (27 ore/settimana). This framework establishes the legal subject hour requirements per year group and defines the contractual teaching hour limit of 22 ore/settimana for Italian primary teachers (CCNL Comparto Scuola, 2019–2021 renewal). The hour defaults offered in Phase 4 are drawn directly from MIUR curriculum guidance. Any schedule generated for an Italian school must respect this contractual limit — the skill blocks solver execution if any teacher would exceed 22 hours per week.

**3. Universal Design for Learning — Equity Lens on Scheduling** — CAST (2018). UDL's principle of optimizing engagement applies not only to instruction but to when instruction happens. Research on period placement shows that students from disadvantaged backgrounds are disproportionately assigned to late-period specialist instruction when schools schedule by convenience rather than by design. The solver's soft constraints reflect this: no class should have more than three specialist subjects scheduled in periods 6–7 across the week. The Equity Considerations section explains how this constraint is monitored and flagged.

**4. IDEA and Least Restrictive Environment** — Individuals with Disabilities Education Act, 2004; Legge 104/1992 (Italy). Students receiving pull-out support services must have those services scheduled around core instruction time, not during it. After the schedule is generated, this skill flags where support teacher hours overlap with a student's core literacy or mathematics periods, and the Related Skills section routes to iep-goal-writer for aligning IEP service delivery with the generated timetable.

## Skill Outcomes

A head teacher or school administrator using this skill will be able to:

- **Generate** a complete weekly timetable for an entire primary school — every class grid and every teacher card — using a conversational intake followed by an automated constraint solver.
- **Detect** scheduling conflicts before and after the solver runs, receiving plain-language explanations of each conflict and specific options to resolve it.
- **Export** print-ready PDF class grids for classroom walls and teacher schedule cards for the staffroom noticeboard.
- **Save** a reusable school profile — teacher names, subjects, class assignments, and hours per week — to reduce re-entry next year.
- **Audit** period placement equity, confirming that no class receives more than three specialist subjects in the final two periods of the day.

This skill does NOT:
- Plan the content of individual lessons — use **lesson-planner** for that.
- Build the yearlong curriculum map that should drive the hours-per-subject decisions — use **curriculum-mapper** for that.
- Create coverage plans when a teacher is absent — use **sub-plans** for that.
- Guarantee compliance with all union agreements, room availability constraints, or teacher preferences not captured during intake — the head teacher must verify those after reviewing the draft.

## Data Privacy

This skill saves teacher names to a local school profile file. Follow these guidelines:

**At the start of any session** where teacher names are entered:
> "The school profile this skill saves to your computer contains teacher names. Treat this file as internal school data — do not share it externally or upload it to third-party systems without checking your school's data privacy policy."

**Use teacher names throughout the session** — the schedule is only useful if it names real people. Do not anonymize teachers in the output.

**The school profile file** is saved locally to `/Users/mlbr/Documents/Claude/Projects/Teaching Skills/teaching-toolkit-v1.0/skills/schedule-builder/school-profile.json`. This file is not transmitted by this skill but should be treated as sensitive school operational data by the head teacher.

## Before You Use This — Pre-Use Checklist

Include this checklist at the end of every schedule output:

```
✅ BEFORE DISTRIBUTING THIS SCHEDULE — Head Teacher Checklist

□ Teacher list verified: every teacher in the school is named, with correct
  subjects and year groups assigned. No teacher has been omitted.
□ Hour totals checked: for each teacher, weekly teaching hours do not exceed
  22h (Italian primary contractual limit, or your school's equivalent).
  The skill calculates this automatically — verify the numbers are correct.
□ Subject hours verified: for each class, hours per subject sum to 30h/week
  (tempo pieno) or 27h/week (tempo normale). Any discrepancy was flagged
  during intake — confirm it has been resolved before distributing.
□ Specialist availability confirmed: PE, Music, Art, Religion/IRC, and any
  other specialist teachers have reviewed their cards for conflicts with
  their own external commitments (part-time roles, other schools, transport).
□ Support/Sostegno hours aligned: if any class has a support teacher, confirm
  their scheduled periods do not fall during that student group's core
  literacy or mathematics instruction.
□ Conflict report reviewed: all flagged soft conflicts have been noted and
  accepted or manually adjusted by the head teacher before distribution.
□ Print test completed: at least one class grid and one teacher card have been
  printed at actual size to confirm formatting is readable and fits one page.

⚠️ This schedule was generated by an automated constraint solver with AI assistance.
It is a valid draft — every hard constraint is met — but it has not been reviewed
for union-specific agreements, teacher preferences, room availability, or
constraints not captured during intake. The head teacher must review and approve
before distributing to staff.
```

## Professional Review Note

Before distributing the schedule, remind the head teacher: this schedule satisfies the mathematical constraints entered during intake — teacher assignments, subject hours, staggered lunch periods, and contractual hour limits. It does not know which teacher cannot teach last period on Friday, which classroom is too small for a specific class, or whether a part-time specialist has transport constraints that were not mentioned during intake. Every schedule produced by this skill is a strong draft, not a final document. The head teacher bears full professional responsibility for verifying it against all constraints — especially contractual obligations and union agreements — before presenting it to staff.

## Before You Start

**Do not draft first.** Unlike most teaching-toolkit skills, the schedule builder cannot produce a useful draft with partial information — the constraint solver requires complete teacher assignments, subject hours, and class structure before it can run. Incomplete intake leads either to an unsolvable problem or a schedule that cannot be used.

Collect information in four phases, in order. Ask each phase's questions, wait for the answers, confirm them, then proceed. Do not jump ahead.

**Minimum required input before the solver runs:**
- Complete list of classes (names and year groups)
- Every teacher's name and their assigned subjects for each class
- Hours per subject per week for each year group

**Edge cases:**

- **Non-Italian school:** If the school does not follow the Italian tempo pieno model, confirm in Phase 1: school day structure, number of teaching periods per day, and whether a staggered lunch applies. Adjust all constraints accordingly. The 22h/week contractual limit applies only to Italian schools — ask what the school's contractual teaching limit is.

- **Tempo normale school (27h/week):** Confirm in Phase 1. The solver uses 5 teaching periods/day × 5 days = 25 slots, with remaining time allocated to mensa or after-school care. Adjust staggered lunch handling if the lunch model differs.

- **Specialist covers multiple schools:** Flag during intake. The specialist's availability is restricted to specific days — encode this as an availability constraint. If this makes the problem unsolvable, surface it as a Tier 2 hard conflict with concrete options (see Conflict Detection).

- **A class teacher also covers a specialist subject for their own class:** Accept without special handling — it reduces that teacher's specialist-coverage availability but creates no structural conflict.

- **School has fewer than 5 year groups:** Proceed normally. The staggered lunch constraint still applies to whichever year groups exist. If the school has only Years 1–2, there is no staggered lunch — remove the constraint and set a single lunch period for all classes.

---

## School Day Model

Treat this as the default Italian tempo pieno school day. Confirm or adjust during Phase 1.

| Slot | Time | Years 1–2 | Years 3–5 |
|------|------|-----------|-----------|
| Accoglienza | 7:30–8:00 | Optional duty | Optional duty |
| Period 1 | 8:00–9:00 | Teaching | Teaching |
| Period 2 | 9:00–10:00 | Teaching | Teaching |
| Intervallo | 10:00–10:30 | Break | Break |
| Period 3 | 10:30–11:30 | Teaching | Teaching |
| Period 4 | 11:30–12:30 | **PRANZO** | Teaching |
| Period 5 | 12:30–13:30 | Teaching | **PRANZO** |
| Period 6 | 13:30–14:30 | Teaching | Teaching |
| Period 7 | 14:30–15:30 | Teaching | Teaching |
| Compiti | 15:30–16:30 | Optional duty | Optional duty |

**Staggered lunch rationale:** Years 1–2 eat during Period 4; Years 3–5 eat during Period 5. This creates a specialist coverage window: a specialist can teach a Years 3–5 class during Period 4 and a Years 1–2 class during Period 5 with no conflict. The solver uses this window as a scheduling resource.

Each class gets 6 teaching periods/day × 5 days = **30 teaching hours/week** (tempo pieno).
- Years 1–2 teach: Periods 1, 2, 3, 5, 6, 7
- Years 3–5 teach: Periods 1, 2, 3, 4, 6, 7

---

## Intake Process

Collect information in four phases in order. Ask each phase's questions in full, wait for answers, confirm them, then proceed to the next phase. **Do not skip phases or combine phases to save time.** Partial intake leads to unsolvable or incorrect schedules.

### Phase 1 — School Structure

Ask:

1. How many classes are there, and what are their names? (e.g., 1A/1B, 2A/2B through 5A/5B)
2. Does the school day shown above match your school, or do you use different periods or times?
3. Should accoglienza (7:30–8:00) and compiti (15:30–16:30) appear in the output as duty-rotation slots, or be excluded?
4. Is this a tempo pieno school (30 teaching hours/week per class) or tempo normale (27h)?
5. Do you want to save a school profile for reuse next year?

Confirm all answers before proceeding to Phase 2.

### Phase 2 — Year-by-Year Teacher Mapping

For each year group, ask:

> "For Year [X], tell me each teacher's name and the subjects they cover. For example: 'Maria Bianchi — Italian and History; Carlo Rossi — Maths and Science; Sarah Jones — English and Geography.' "

Then ask: "Is English / Science / Geography covered by one teacher or by separate teachers for this year?"

Accept flexible input — some years have combined roles, others have separate specialists. Repeat for each year group in turn. After completing all year groups, confirm the full teacher list before proceeding.

### Phase 3 — Shared Specialist Teachers

For each specialist who covers multiple year groups or classes, ask:

- Name and subjects they teach
- Which classes or year groups they cover
- Any availability restrictions: days only available, maximum weekly hours, other schools they work at

Common specialists to ask about: PE, Music, Theater, Art, Religion/IRC, Support/Sostegno.

If the head teacher does not mention a specialist typical for Italian primaries (e.g., Religion/IRC), prompt: "Do you have a Religion/IRC teacher? Is that covered by a specialist or a class teacher?"

### Phase 4 — Hours Per Subject Per Week

For each year group, ask for hours per subject per week. Offer MIUR tempo pieno defaults as a starting point:

| Subject | Years 1–2 | Years 3–5 |
|---------|-----------|-----------|
| Italian (incl. History & Geography if integrated) | 9h | 9h |
| Mathematics (incl. Science if integrated) | 8h | 8h |
| English | 3h | 5h |
| History (if separate) | 2h | 2h |
| Geography (if separate) | 2h | 2h |
| Science (if separate) | 2h | 2h |
| Music | 2h | 2h |
| PE | 2h | 2h |
| Art | 2h | 2h |
| Religion/IRC | 2h | 2h |
| Theater | variable | variable |

After entering all hours:

1. **Calculate each teacher's total weekly teaching hours** — sum (hours per subject × number of classes taught) across all their assignments.
2. **Warn immediately** if any teacher's total exceeds 22h/week: "⚠️ [Teacher name] is assigned [X]h/week, which exceeds the 22h contractual limit. Adjust their class assignments or hours before proceeding."
3. **Confirm the hours sum to 30h/week** per class (or 27h for tempo normale). Flag any discrepancy: "Class [X] sums to [Y]h — adjust to reach 30h before the solver can run."
4. **Block solver execution** if any Tier 1 input conflicts exist (see Conflict Detection).

---

## Conflict Detection

Surface all conflicts clearly, always naming the specific teacher, class, and constraint.

### Tier 1 — Input Conflicts (block solver execution)

Catch and report before the solver runs:

- **Teacher hours over limit:** "**Input conflict:** [Teacher name] is assigned [X]h/week — above the 22h limit. Options: (1) Reduce their class assignments; (2) Transfer some subjects to another teacher; (3) Confirm your school's contractual limit if different from 22h."
- **Class hours don't sum:** "**Input conflict:** [Class name] sums to [X]h/week — needs [Y]h more or [Z]h less to reach 30h."
- **Subject assigned but no teacher named:** "**Input conflict:** [Subject] for [Class] has [X]h/week assigned but no teacher is named. Add a teacher or remove the hours."
- **Teacher named but no hours assigned:** "**Input conflict:** [Teacher name] is in the teacher list but has no subjects or hours assigned. Assign subjects or remove them from the list."

### Tier 2 — Hard Solver Conflicts (solver cannot find a valid schedule)

If the solver runs but cannot find a solution, explain in plain language:

- **Specialist double-booking:** "**Solver conflict:** The [Subject] specialist is assigned to [N] classes × [X]h = [Y]h/week total. With the staggered lunch constraint, only [Z] valid non-lunch slots are available per week. This leaves [Y–Z] hours unschedulable. Options: (1) Add a second [Subject] specialist; (2) Reduce [Subject] hours to [Z/N]h/week per class; (3) Check whether any [Subject] hours can be covered by a class teacher."
- **Insufficient valid periods:** "**Solver conflict:** [Class] needs [X]h of [Subject] but only [Y] valid non-lunch periods exist for their year group given [Teacher]'s availability constraints."

### Tier 3 — Soft Conflicts (schedule generated; flagged in conflict report)

Generate the schedule but report these as warnings before the output:

- Same subject scheduled on consecutive days for a class with no gap: "⚠️ [Subject] appears on consecutive days for [Class]. Consider spacing for retention."
- A teacher has more than 4 consecutive teaching periods without a free period: "⚠️ [Teacher] has [X] consecutive periods on [Day] — flag for head teacher review."
- A class has no subject variety in a half-day (e.g., all three morning periods = Italian): "⚠️ [Class] has [Subject] for all three morning periods on [Day]. Consider mixing subjects."
- A class has more than 3 specialist subjects in periods 6–7 across the week: "⚠️ [Class] has [X] specialist subjects in periods 6–7 this week — see Equity Considerations."
- A specialist teaches the same class twice in one day: "⚠️ [Specialist] is scheduled with [Class] twice on [Day]."

---

## Solver Execution

When all four intake phases are complete and no Tier 1 input conflicts exist:

**Step 1 — Check for OR-Tools:**

```bash
python3 -c "from ortools.sat.python import cp_model; print('OK')"
```

If this fails, install: `pip install ortools --break-system-packages`

**Step 2 — Write a complete Python solver script:**

```python
from ortools.sat.python import cp_model

model = cp_model.CpModel()

# Variables: assignment[(class, teacher, subject, day, period)] ∈ {0, 1}
# Hard constraints:
#   1. A teacher appears in at most one class per period per day
#   2. Each class gets exactly the required hours per subject per week
#   3. Period 4 cannot be assigned to Years 1–2 (staggered lunch)
#   4. Period 5 cannot be assigned to Years 3–5 (staggered lunch)
#   5. A class has at most one subject per period
#   6. Only the assigned teacher for a subject-class pair teaches that pair
#
# Soft constraints (minimized in objective — weighted penalties):
#   - Same subject on consecutive days for a class
#   - Specialist teacher in consecutive periods across different classes
#   - More than 3 specialist subjects in periods 6–7 per class per week
#
# Output: CSV with columns class, day, period, subject, teacher
```

**Step 3 — Run the script via bash:**

```bash
python3 schedule_solver.py > schedule_output.csv
```

**Step 4 — Parse the CSV output** and format it into the class schedule grids and teacher schedule cards described in Output Format.

**Step 5 — Run the Tier 3 conflict check** on the output and prepend the conflict report to the schedules.

---

## Grade-Level Calibration

This skill defaults to Italian primary schools (scuola primaria, Years 1–5, ages 6–11). Schools using this skill outside Italy should adjust three areas during Phase 1:

**Staggered lunch:** The Period 4/5 staggered lunch is specific to Italian tempo pieno schools. International and non-Italian schools should confirm during Phase 1 whether a staggered lunch exists, which year groups use which slot, and adjust the lunch constraints accordingly. If there is no staggered lunch, remove the constraint and assign a single fixed lunch period for all classes.

**Contractual hour limits:** The 22h/week limit applies to Italian primary teachers under the CCNL. Other countries have different limits — the UK's School Teachers' Pay and Conditions Document (STPCD) sets a 1,265-hour directed time maximum per year; the US has no federal limit but most district contracts specify one. Confirm the applicable contractual maximum during Phase 1.

**Subject hour defaults:** MIUR defaults are offered in Phase 4. Non-Italian schools should replace these with their own subject hour requirements — for example, DfE non-statutory guidance for English primary schools, or a US district's master schedule requirements.

---

## Equity Considerations

**Period placement equity (UDL — CAST, 2018; Hattie, 2009):**
Research consistently shows that students from disadvantaged backgrounds are disproportionately placed in lower-quality scheduling positions — specialist subjects clustered in low-attention late periods, core instruction pushed to afternoon slots after fatigue sets in. The solver's soft constraint (no class should have more than three specialist subjects in periods 6–7 per week) is a structural equity safeguard, not a secondary concern. Flag any schedule that violates this in the Tier 3 conflict report, and name which class is affected and by how many periods.

**Core subject distribution across the day:**
Core subjects (Italian, Maths, English) should be distributed across morning and afternoon for every class — not clustered entirely into morning slots for some classes while others receive them in the afternoon. A class that gets all core subjects in periods 1–3 every day has a structurally different experience from a class that receives them in periods 5–7. The solver should balance this across year-group peers.

**Support/Sostegno scheduling:**
Students receiving pull-out support under Legge 104/1992 (Italy) or IDEA LRE (US) must not lose core literacy or mathematics instruction time because their support is scheduled in conflict with those subjects. After the schedule is generated, review all sostegno and support teacher periods against the class schedules for the student groups they support. Flag any overlap explicitly.

---

## Output Format

**1. Class schedule grids** → One table per class. Rows = days (Mon–Fri), columns = periods (1–7, plus Accoglienza/Compiti if included in Phase 1). Each cell: Subject + Teacher surname. Lunch cells: "PRANZO." Break row: "INTERVALLO." One grid per page.

**2. Teacher schedule cards** → One table per teacher. Rows = days (Mon–Fri), columns = periods (1–7, plus Accoglienza/Compiti if included). Each cell: Class code + Subject. Free periods: "LIBERO." Lunch periods: "PRANZO." One card per page.

**3. Conflict report** → Always printed before the schedules, even if it contains only Tier 3 soft warnings. Each entry: plain-language description, teacher/class/constraint involved, and one or more specific suggested fixes. Label: "CONFLICT REPORT — [N] issues found."

**Output order:**
1. Required disclosure (see below)
2. Conflict report (if any)
3. Class schedule grids (alphabetical by class code: 1A, 1B, 2A, 2B…)
4. Teacher schedule cards (alphabetical by teacher surname)

**Required disclosure — output verbatim before every schedule:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠️  AI-GENERATED DRAFT SCHEDULE — REQUIRES HEAD TEACHER REVIEW

This schedule was generated by a constraint solver and has not been
reviewed for union agreements, teacher preferences, room availability,
or constraints not captured during intake. The head teacher must
review and approve before distributing to staff.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**File creation — always offer after generating the complete schedule:**

> "Want me to save the schedules as PDF for printing and distributing, and as a Word document (.docx) for you to make manual adjustments? The PDF is print-ready: class grids for classroom walls, teacher cards formatted for the staffroom noticeboard."

Offer **.pdf** as the primary format — these documents are printed and posted.
Offer **.docx** alongside — the head teacher will need to make manual adjustments after reviewing the draft.

Do NOT offer to save: the conflict report in isolation, or any partial output before the full schedule is generated.

**School profile persistence:**
If the user confirmed profile saving in Phase 1, write the school structure to:
`/Users/mlbr/Documents/Claude/Projects/Teaching Skills/teaching-toolkit-v1.0/skills/schedule-builder/school-profile.json`

Include: school name, year groups, class list, teacher list with subjects and class assignments, hours per subject per year group, school day model (periods and times). This file can be loaded next year to pre-fill Phases 2–4 without re-entering from scratch.

---

## Related Skills

After using this skill, these are the natural next steps:

- **lesson-planner** — The schedule defines when each subject is taught; use lesson-planner to build what is taught in each slot. The schedule is the container; the lesson plan is the content.
- **sub-plans** — Once the master schedule is built, use sub-plans when a teacher is absent and you need coverage arranged around the existing timetable. The class schedule grid becomes the starting constraint; sub-plans builds what the substitute will teach.
- **curriculum-mapper** — The hours-per-subject decisions made during schedule intake should reflect the yearlong instructional plan, not just administrative tradition. If those decisions were made by convention rather than design, use curriculum-mapper to verify that the subject hours reflect what students actually need to learn.
- **iep-goal-writer** — Students receiving pull-out support services need IEP delivery slots that do not fall during core literacy or mathematics instruction. After the schedule is generated, use iep-goal-writer to check that service delivery periods align with the support teacher's scheduled slots — and do not displace the student from their core subject time.
