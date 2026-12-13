# The moderator's checks: counting, claims, report, retest

Load triggers: after a participant run, before counting, labelling claims or writing a report; reading a retest or writing its conclusion

Steps 6-9 of the loop in `SKILL.md`.

## Contents

1. Counting
2. The database diff
3. Labelling every claim
4. Two runs
5. The report
6. Retest
7. The real measure

## 1. Counting

```bash
python -I -X utf8 <skill dir>/scripts/analyze_transcript.py [--driver agent-browser|agent-browser-mouse] \
    --step "1=<regex>" --step "2=<regex>" --help-open "<regex>" --help-close "<regex>" \
    <transcript.jsonl> <run folder>
```

It writes `actions.csv` (one row per tool call, with each gesture's label and, when asked, its step and
help mark), `log.md` (the participant's own text in order), `participant-report.md` (its final report) and
`summary.txt` (what it prints), copies into `screenshots/` every screenshot file the transcript names (the
`saved` column: the path in each screenshot's result; with Claude in Chrome only the ones saved to disk),
and prints the driver, the participant's model as the transcript records it, the duration, the calls per
tool, the gestures, the gestures and help per step, the tools outside the allowed set, and the screenshot
files it could not find on disk. Run it once without `--step` and `--help-*` to read the labels before
writing the patterns.

- **Gestures** are click, type, key, scroll, drag and hover. Screenshot, zoom and wait are looking, not
  doing. The gesture count from the script is the number the report uses. A row of `actions.csv` with an
  empty time is a counting defect, resolved before any number is used: an earlier version of the script
  counted twice each call the transcript repeated without a timestamp. The participant's own count usually
  differs (it counts tab closes, its own log lines, or guesses); report both when they differ by more than
  a few and say which one the tables use.
- **Per step**: before the runs, name for each step the first element only that step uses (a menu item,
  a button); the step starts at the first gesture on it, and a gesture on an earlier step's element takes
  the count back there. Write each as `--step NAME=REGEX` on the `label` column: the participant's own
  description of the click with Claude in Chrome, the element's name from the last annotated screenshot
  with agent-browser. On coordinates (`--driver agent-browser-mouse`) gestures carry no element name, so
  plan on time boundaries: run the script once without a split, read the first gesture of each step off
  `actions.csv` by time and point (the click on the step's first element), and give each as
  `--step-from NAME=HH:MM:SS` (its UTC time column; `HH:MM:SS.mmm` when two steps meet inside one
  second). The `START STEP N` line the brief asks for (`--step-text "START STEP (\d+)"`) saves that work
  only when the participant writes it as it goes; in the first coordinate runs both participants wrote it
  in their final report alone. Help is marked by time there: one `--help-time HH:MM:SS-HH:MM:SS` per
  stretch the participant's journal says it spent in the help, from its first to its last gesture there
  in `actions.csv` (UTC, both ends included). The participant's step summaries are a fallback only when
  they carry timestamps: a participant that writes its log at the end leaves none. With any
  driver, split by time when the steps share their way in (one menu, list or record page leads to every
  step) or a step's only element of its own is its last gesture: an element split then counts each step's
  navigation to the step before it. Take each step's first gesture after the previous step's outcome (a
  confirmation, a saved record) off `actions.csv`, and apply the same rule to every run.
- **Exports**: a file the ticket asks for is graded by its request in the rig's router log (the export
  action and its filters), never by the participant's word; the participant cannot open the file.
- **Steps outside the browser**: where the brief has the participant write down what it would do in a
  terminal, a desktop program or on another device, grade each written command on four points: the
  command, where it runs, its order among the others, and whether its placeholders are understood. One
  copied from a page the participant read counts as found; one it composed itself is its perception,
  labelled like a claim (section 3).
- **Help is its own column.** Actions spent reading in-app help are counted apart from actions spent
  searching on screen. Name the help's open and close elements before the runs too (`--help-open`,
  `--help-close`; an Escape key also closes; on coordinates, `--help-time`); the script counts help per
  step, inside the step totals, so no help number is rebuilt by hand. Never rebuild the step split or the
  help count in a side script either: a second counter drifts on the first gesture kind it forgets (one
  left out drags and lost 3 of 69 gestures), and a comparison then measures the two counters. Help read
  before the first gesture is the participant's style: two participants differ there more than a fix
  moves the number.
- **Forbidden tools**: the script must print none. A run that used one keeps its report, but the steps
  where it used the tool are void.

## 2. The database diff

Run the verify-run query of the rig. Expected: only the ticket's records changed, no messages left. A
record outside the ticket that the test account touched is reported as a finding twice over: about the
participant (it went off the ticket) and about the app (what made the wrong record easy to touch, such
as a list that kept the previous selection). Then reset.

## 3. Labelling every claim

Every sentence of the participant's report of the form "the app does not X", "X is wrong", "X was lost",
"there is no explanation for X" is a claim. Before the report, give each one a label:

| Label | Evidence that earns it | How it goes into the report |
|---|---|---|
| confirmed | the code on the path the step runs (`file:line`), or a query on the data | a repair candidate, with the location |
| rig artefact | a property of the rig explains it (`references/rig.md`, section 6; test data age; local server) | out of the repair list; added to the brief if it was not there |
| perception | the code or the data shows the app does X; the participant believed otherwise | a clarity finding: "the participant believed...; the app does...; what would make it visible" |
| unverified | neither code nor data settles it | listed as such, with the check that would settle it |

A claim can hold three things, each labelled apart: the behaviour ("one alert per missing record"), the
participant's count or list ("5 alerts"), and the premise it rests on ("these 9 were never sent").
Confirming the behaviour in the code confirms neither of the others: a count or a list is checked in the
rig's log or the transcript, never taken from the participant, and a premise is checked as a claim of its
own. One report confirmed an alert from the code and wrote the participant's 5 beside it; the request log
held 7 missing records, and the 9 orders the participant called never sent were all in it.

How to look:

- Read the code that actually runs on that path (the handler, its callers), not a comment or a plan.
- "There is no explanation": search for hover text (`title`), help pages and inline hints for that
  element before writing it down. The participant cannot see hover text.
- "This label or value is wrong": look for the users' own convention first, in the documents they wrote
  by hand before the app or in the data. A value the domain writes that way on purpose is not a defect.
- "I lost everything": check what the close button does to the form's values before calling it data loss.
- A cause you found that the participant did not report is a confirmed finding too.

## 4. Two runs

Make one table: each claim, one column per run, its label. Claims both participants met are the
credible core; a claim from one run only stays in the report, marked as such. The difference between
the two runs' totals is the size of the noise; say it next to any comparison.

## 5. The report

Fill `templates/report.md`. Its order matters, because the reader comes for two lists, what is wrong and
what to do about it: "In short" in two to four lines (did they finish, did they decide correctly, what the
problems cost); then the problems found, one numbered line each, in plain words, with what it cost; then
what to improve, one numbered item per change with its gain, its cost, the problem it answers and its
target, ordered by gain; then the questions that block a change. Only after these come how the test ran
and the use measured in step 1, in a few lines that say which flow the test aims at and why (its queries
and tables stay in the step 1 file); then cost per step; then each problem in detail, in the order of the
flow, with its evidence and label; then what went well; then what the test does not show.

Your own sentences get the check the participant's claims get: a number, a duration or a "correct" in the
report carries its source (the router log line, the query, `file:line`), and a sentence with none is
checked or cut before the hand-over. A conclusion drawn from a data field (a date, a status, a quantity)
takes the field's meaning from the code that writes or reads it, never from its name, and cites that line:
one report concluded that no order would be late because none left after its delivery date, while the
code wrote that date as the unloading day at the customer and past transports took 4 to 6 days.

Each finding the report hands to the repair plan carries its target: the gestures the step should cost
after the repair, or the answer it should get. The retest compares with that number (section 6); without
one it shows only a direction.

## 6. Retest

After repairs: the same brief, the same snapshot, the same driver and the same participant model, new
participants; two runs for the final retest.

Before the runs, on the repaired rig:

- **The participant's model and driver**, read from the baseline runs' `summary.txt` (for a baseline
  counted without one, from the `model` field of its transcript's assistant lines), never from memory of
  the session: one retest was pinned to the model the moderator remembered for the baseline, and the
  baseline transcripts showed another. The retest launch names that model
  (`references/rig.md`, section 5).
- **The schema** the refreshed code reads, checked against the rig (`references/rig.md`, section 4).
- **The layout**: a screenshot of every screen the repairs changed, at the participants' viewport,
  compared with the same screen in the baseline runs' screenshots: overflow, wrapping, clipped labels,
  an element pushed below the fold. A regression found there is a finding of the repair, whether or not
  a participant meets it. A repair once pushed a search box past its panel's edge: the moderator's own
  dry-run screenshot showed it, nobody looked, and one participant of two mentioned it.
- **The answer key**, re-derived on the repaired rig. A repair that makes hidden evidence visible can
  change what a careful participant answers: once item dates moved from hover text into the detail,
  both participants answered 12 where the key said 7, and 12 was right under the question's literal
  reading. Record each newly acceptable answer with its source.
- **The targets**, one per step the repairs address, set with the repair plan (section 5); a plan that
  set none gets them now, before any run is read.

Reading the runs:

- Compare each run's `summary.txt` model and driver with the baseline's before any number: a difference
  is a confound, named in the retest conclusion beside the numbers it touches.
- Re-derive the step split before counting: the repairs may have added a shortcut into a later step
  (a link from an earlier screen) or moved a step's evidence into an earlier one. List each step's entry
  elements again, the old ones plus every new shortcut and the elements of a return to an earlier step
  for a re-check. Run the new split on the baseline transcripts first: the baseline numbers must come out
  unchanged, or the comparison measures the rule, not the repair.
- When a repair moved a step's evidence into an earlier step, the gestures left in the later step are
  re-verification: report them so, and name where the participant first saw the evidence.
- Compare per step against the baseline and against the targets set when the repairs were planned.
- A step that got worse is a finding even when the total fell; say which repair or which difference in
  participant style explains it, or that it is unexplained.
- Gains on "finding the start" next to help read before the first gesture are not yet the fix's gain.
- One baseline run and one retest run show a direction, not a size: ask for the second run before a
  firm conclusion, and give the first conclusion in those terms.
- Label the new claims exactly as in section 3; a claim the repair was meant to remove and that is
  still there is reported first.

## 7. The real measure

The agent's numbers predict; people's use confirms. A few weeks after the last deploy (four is a
working default), rerun the step 1 queries on production, read-only, and compare per step and per person
with the first measure. Why the real users avoid a flow is not in any transcript: the report says so
and leaves that question to the person who asked for the test.

**When the access log cannot tell who or which step.** Offices often reach the server through one
address, and a single-page screen sends every action to one endpoint with the action in the request
body, which the log does not record. Then the log gives volume only (page opens, requests per day), and
the sources in order are: the rows each step writes, with user and date (a history table, a status
column); the rights tables, for who may; the records waiting for a step, for what its absence costs. The
usage lines say which of who, which step and how often stayed unanswered.
