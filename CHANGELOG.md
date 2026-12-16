# Changelog

## 1.9.0

One correction from a retest whose brief gave the participant the test account's password.

- `scripts/analyze_transcript.py`: a value the brief gives in backticks after "password" or "parola", in the participant's prompt or in a later user message, is written as `<secret>` in `actions.csv`, `log.md` and `participant-report.md`. The summary counts the passwords found and the replacements made. Before, the password the participant typed reached the run folder: on a synthetic transcript it came out in all three files, and on both real transcripts of one retest it came out twice in `actions.csv`, in the `description` and `label` columns. On those two transcripts nothing else changed: `log.md` and `participant-report.md` came out identical.

## 1.8.0

Four corrections from a navigation retest at a phone width on a reused rig, and from the plan that first scheduled it.

- `SKILL.md` step 5, `references/drivers.md` section 1: a run needs the user present to keep the default driver's window in front, or a driver the user chose beforehand that runs without them. A plan that names the test settles which before it is approved. One plan promised the test as a verification step, and the session that reached the step ran unattended and could do neither.
- `references/drivers.md` section 2: before the first run, the moderator reads `innerWidth`, `screenX` and `outerWidth` in the page after `resize_window`, which reported success three times while nothing changed (the window was minimized, then maximized). Chrome stops near 670 px of outer width, so a phone viewport needs page zoom on the rig's origin, set by the user, recorded in the report and reset after the last run. `templates/brief.md` and `templates/ro/brief.md` tell the participant the page is zoomed on purpose.
- `references/rig.md`: a router that rewrites response bodies keeps each replaced string's byte length and strips `If-None-Match`, `If-Modified-Since` and `ETag`. An address shortened by two bytes broke a Next.js page whose text named the site (React error 412 under a 200), and the browser kept the broken copy on a 304. The dry run opens a page whose text names the production address and reads the console, not only the status.
- `scripts/analyze_transcript.py`: each tool call id counts once, at its first occurrence, whatever line repeats it, beside the skip of `api-request-blob` lines from 1.7.0; the summary counts the repeats with the replayed calls. A run counted before 1.7.0 reported 31 gestures, 3 of them calls the transcript held a second time without a timestamp. `references/moderator.md` section 1: a row of `actions.csv` with an empty time is a counting defect, resolved before any number is used.

## 1.7.0

Two corrections from a test whose participants hit a context compaction mid-run, and from the reader of its report.

- `scripts/analyze_transcript.py`: lines of type `api-request-blob` are skipped. After a compaction the transcript holds the request sent again, with no timestamp and under the same tool call ids, and the script counted those calls a second time, as gestures with an empty time that a time split put in whichever step it chose. On two real runs the gesture count fell by 4 and by 6, to the count made by hand. The summary says how many replayed calls it left out.
- `templates/report.md`, `templates/ro/raport.md`: the report opens with the two lists its reader comes for. "In short" in two to four lines, then "Problems found" (one numbered line each, with what it cost), "What to improve" (one numbered change each, with its gain, its cost, the problem it answers and its target, ordered by gain) and "To decide". How the test ran, the use from step 1, the cost tables and each problem in detail follow. A reader of the old order, method and cost first, could not tell from the report what was wrong or what to fix.
- `references/moderator.md` section 5 and `SKILL.md` step 8 state the same order.

## 1.6.0

Two corrections from a retest on coordinates, compared step by step with its baseline.

- `scripts/analyze_transcript.py`: `--help-time HH:MM:SS-HH:MM:SS` (repeatable, both ends included, across midnight too) marks help by time with any driver, so help is counted per step on coordinates, where gestures carry no element name and `--help-open` matches nothing. `--step-from` and `--help-time` also take milliseconds (`HH:MM:SS.mmm`), for two steps that meet inside one second. The summary's first line names the driver and the participant's model as the transcript records it, and the summary is also written to `summary.txt` in the run folder.
- `references/moderator.md`: on coordinates help is marked with `--help-time`, and neither the step split nor the help count is rebuilt in a side script: one that left out drags lost 3 of 69 gestures. A retest holds the driver and the participant's model equal too, read from the baseline runs' `summary.txt`, never from memory: a retest pinned to the model the moderator remembered for its baseline ran on another model than the baseline. Each run's `summary.txt` is compared with the baseline's before any number, and a difference is named as a confound.
- `references/rig.md`: the participant's model is named in the launch, never inherited from the main session, whose model can change between a test and its retest.
- `SKILL.md`, `references/drivers.md`, `templates/`: the retest keeps the ticket, the snapshot, the driver and the model; the report's Retest section says what was held equal.

## 1.5.0

Two corrections from a test on finished records, where the participant could open each record's PDF.

- `references/drivers.md`: with agent-browser, a PDF shown in the browser, by a link or by its address, restarts the headless browser with an empty profile. The next call reports `launched: true` with one tab on `about:blank`, and the login, every cookie and `localStorage` are gone. A PDF of a few hundred bytes does it, and the same calls without a PDF keep the session. The brief then tells the participant not to open documents but to write which one it would open and what it would look for, and a step that needs what the document says is reported as not tested with this driver.
- `references/rig.md`: the moderator dry run opens one of each thing the flow opens besides its screens (a document, a print view, a download, a new window) with the participant's driver, and reads the session's state after it. The persona sets what the participant knows, never how well it reasons: a participant written as slow or weak with numbers still infers what the model infers. A request for a less able participant is answered with that, and with what can be lowered: years in the trade, trade terms.
- `templates/`: the persona slot carries that note for the moderator, and the report's "The agent is not a person" says the agent reasons as well as its model whatever ability its persona was given.

## 1.4.0

Corrections from a first test on a Node.js and PostgreSQL app whose flow continues in a terminal.

- `references/drivers.md`: the browser's machine is proven by the rig's own request log, not by the driver's list, which can mark a browser on another computer as local because it compares the operating system only; on Windows a process list tells at once. The check ends with one screenshot, and the participant's window stays in front for the whole run: a minimized or hidden window times out on every capture. The clean-browser read-back reads the three lengths, since Claude in Chrome withholds the values of `document.cookie` and `sessionStorage`.
- `references/rig.md`: the router listens on every loopback address the browser may resolve the rig's name to, proven with the participant's browser, because curl falls back from `::1` without a word while the browser shows an error page. A service whose absence switches production behaviour off, such as a rate limiter that fails closed, gets a local stand-in that allows and logs. The code path of a Node app is read from a `--require` hook or the build's route list.
- `references/moderator.md`: steps that share their way in (one menu or record page leads to every step) are split by time, with any driver, because an element split counts each step's navigation to the step before it. Commands the participant writes down for steps outside the browser are graded on the command, where it runs, its order and its placeholders.
- `templates/`: an optional first-day rule for a flow that continues outside the browser: the participant writes down what it would do there, and carries on.
- `scripts/analyze_transcript.py`: the help text says `--step-from` serves any driver.
- `README.md`: the evidence now covers four flows of three applications.

## 1.3.1

- `SKILL.md`: the description opens with when to use the test and what it is not for, and the method summary follows. Claude Code cuts each description in its skill listing (at 250 characters on one machine where this was measured), and the old one kept its triggers after character 405, so that listing showed only the start of the method. The description is now 564 characters, with the exclusions ending at character 248.

## 1.3.0

Two corrections from the earlier tests: one about when to offer the test, one about checking the report.

- `SKILL.md`: the description offers the test beside a defect diagnosis when users say a screen does not work well without saying how, because the two answer different readings of the complaint. The checklist before hand-over asks for a claim's counts and premises to be checked apart from its label.
- `references/moderator.md`: a claim can hold a behaviour, a count and a premise, and each gets its own label; confirming the behaviour in the code confirms neither of the others. A conclusion drawn from a data field takes the field's meaning from the code that writes or reads it, never from its name. One report wrote the participant's 5 where the request log held 7, and concluded no order would be late from a date field that held the unloading day.
- `templates/`: in the table of the participant's claims, a count or a premise gets a row of its own.

## 1.2.0

Corrections from the retest of the third test's flow, after its repairs.

- `references/rig.md`: a clean browser now covers cookies and the rig's server-side sessions, read back empty on the login page before each run. The dry run types every text a step depends on in each variant its records allow: four participants out of four typed a client name without the diacritics the note wrote. A rig reused for a later test or a retest gets its schema checked against the newer code before the dry run. After the last run, the moderator stops what the test started and proves each stop by the port and the process.
- `references/drivers.md`: closing an agent-browser session and opening it again under the same name keeps the profile and its cookies; the file said the reopened session started empty.
- `references/moderator.md`: before a retest's runs, the moderator compares a screenshot of every repaired screen with the first test's, at the participants' viewport, re-derives the answer key on the repaired copy, and sets a target for each step the repairs address. The report gives each finding its target when it goes to the repair plan.
- `scripts/analyze_transcript.py`: the `saved` column holds the path each screenshot's result names, with both drivers, and the files are copied into the run folder's `screenshots/`. On three earlier transcripts the gestures and the log are unchanged.
- `templates/`: each finding carries its target, and the report names the typed input no participant produced.
- `SKILL.md`: the checklist before hand-over asks for cookies read back empty, the untyped variants in the report, and nothing left running.

## 1.1.1

Not released on its own; its changes ship in 1.2.0.

- `scripts/analyze_transcript.py`: the per-tool line names the calls as the participant made them, not the default driver's names they are counted as.
- `references/drivers.md`: on coordinates, the wheel can report a scroll over an area with its own scrollbar while nothing moves, and an option set on the open, such as `idleTimeout`, is lost at the first call made without options.

## 1.1.0

Corrections from a third test: a month-end finance report in a second application, with the participant driven by agent-browser on coordinates.

- `references/drivers.md`: a section for agent-browser on coordinates, where the participant sees plain screenshots and clicks by position, with its setup, its allowed tools and its artefacts. Before choosing a driver, take one look at the flow's heaviest page and measure what comes back: an annotated screenshot of a 25-row grid passed 25,000 tokens.
- `scripts/analyze_transcript.py`: `--driver agent-browser-mouse` counts a click (move, button down, button up) once and a drag once. `--step-text` and `--step-from` split the gestures by step when they carry no element name, from the participant's marker lines or from the time each step began.
- `references/rig.md`: a front router that runs only the flow's entry points and logs each request's parameters and the code files it loaded. The rig also cuts what the participant's browser requests from production hosts, and the copy's database runs in production's time zone. Period-close and reporting work keeps its real dates. When several people do the job, the file says whose rights the test account copies.
- `references/moderator.md`: a file the note asks for is graded by its request in the rig's log. The file also says what to measure when the access log cannot tell who used a step, and asks for a source next to each number the moderator writes in the report.
- `templates/`: the brief allows the exports the note asks for, and the report states the real use in a few lines.
- `SKILL.md`: step 1 takes the intended order of steps from what the team wrote down when the process owner cannot be asked.

## 1.0.0

First public release.

- `SKILL.md`: the nine-step loop, the rules that hold in every run, and the checklist before a report is handed over.
- `references/rig.md`: the isolated test environment, the participant's note, the moderator's dry run and the launch of a run.
- `references/moderator.md`: counting gestures, the database diff, the labels for the participant's claims, and how to read a retest.
- `references/drivers.md`: the two browser drivers tried so far, Claude in Chrome and agent-browser, with what each one lets the participant see.
- `templates/brief.md` and `templates/report.md`, with Romanian versions in `templates/ro/`.
- `scripts/analyze_transcript.py`: gestures per step and help gestures from a Claude Code transcript, with `--selftest`.
- `evals/`: three scenarios run with and without the skill.
