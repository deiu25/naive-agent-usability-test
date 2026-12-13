# The rig: environment, ticket, dry run, runs

Load triggers: building the test environment; writing the participant's ticket; the moderator dry run; launching a participant run

Steps 2-5 of the loop in `SKILL.md`.

## Contents

1. The test folder
2. Isolation checklist
3. The ticket
4. The moderator dry run
5. Launching a run
6. Rig artefacts the participant must be told about

## 1. The test folder

One folder per app, outside the app's repository (the repository is shared and deployed; the test holds
copied data and test passwords):

```
<app> UX/
  01-usage.md               step 1: usage queries and their results
  02-test-report.md         the first report
  0N-retest-*.md            one per retest
  new-hire-test/
    README.md               how to rebuild and rerun the test, its limits
    brief.md                the ticket (from templates/brief.md)
    sandbox/                clone, copy, sample, snapshot, reset, verify-run scripts
    runs/<date>-<n>/        participant-report.md, actions.csv, log.md, summary.txt, verify-run.txt, screenshots/
```

The counting script fills `screenshots/` from the paths the transcript names (`references/moderator.md`,
section 1), never by file time from the driver's screenshot folder, which other sessions write to as well.

A second flow of the same app gets its own subfolder with the same layout (`<app> UX/<flow>/01-usage.md`,
`02-…`, `new-hire-test/`); rig scripts both tests share (clone, copy, app start) stay in the first test's
`sandbox/` and are called from there, while sample, snapshot, reset and verify-run are per test.

When an earlier test of another app exists on this machine, ask the user where it lives and read its
folder as a worked example; never copy its data, accounts or passwords into a new test.

## 2. Isolation checklist

Build each item from the code path of the ticket's steps, not from the list of pages.

- **App copy**: the code under test served on its own port or host, separate from the instance other
  sessions or developers use, with its own error log you read after each run. Serve it through a front
  router that runs only the flow's entry points (anything else answers 403) and writes, per request, the
  request's parameters and the code files it loaded (PHP: `get_included_files()` at shutdown; Node: a
  `--require` hook that records the modules loaded, or the build's route list beside the request log;
  another stack: its module list). The router listens on every loopback address the browser may resolve
  the rig's name to (`127.0.0.1` and `::1`), proven with the participant's browser and not with curl: a
  browser that tries `::1` first shows an error page where curl falls back without a word. The parameters
  are how an export is graded (its filters) and the files are the flow's
  code path: intersect them with a search of the copied code for production hosts, addresses, linked-server
  names and mail servers; hits inside are cut, hits outside are off the path by evidence, not by page name.
  Intersect again after each run: a participant reaches code the dry run did not load.
- **Data copy**: from production, read-only on the production side, with phones, emails and other
  personal data replaced: every screenshot the participant takes goes to the model provider. Enough
  history for the task (the screens the participant passes show it). Run its database with production's
  time zone and compare the two clocks once: a container on UTC stamps every save hours off, and the
  participant reads that stamp.
- **Upstream systems**: for every step, list what its button reads outside the app's own database (an
  ERP, a warehouse system, a nightly import, master data). Copy those records for the ticket's items or
  stub them. A local copy whose upstream tables lack columns the current code reads fails at the first
  real step. A service whose absence switches production behaviour off belongs here too: a rate limiter, a
  feature-flag service or a licence check that fails closed answers every action of the flow with an
  error in a production build. Search the code for what fails closed in production, give each a local
  stand-in that allows and logs, and see every action of the flow succeed once in the dry run.
- **Outbound cut by construction**: mail server pointed at a closed local port, SMS and API keys
  removed or pointed at a sink, official number series replaced by a test series. Prove each cut in the
  dry run: trigger it once and see it fail or land in the sink.
- **Browser-side outbound**: the participant's browser fetches what the pages name, so search the served
  pages and static files for absolute URLs to production hosts (an icon, a logo, a link). Rewrite them in
  the router's responses and, where the driver allows it, restrict the browser to the rig's host
  (`references/drivers.md`); prove it once with a harmless outside host, never with production. A rewrite
  of response bodies keeps each replaced string's byte length (pad it, never shorten or lengthen it; a
  port written with leading zeros pads an address: `http://localhost:003000`): frameworks embed
  length-prefixed payloads (a Next.js page's RSC chunks, some JSON streams), and an address shortened by
  two bytes broke every page whose text named the site, with React error 412 under a 200. A rewriting
  router also strips `If-None-Match` and `If-Modified-Since` on the way up and `ETag` on the way down: the
  upstream validator describes the body before the rewrite, and the browser kept its broken copy on a 304.
- **Accounts**: one test account with the rights row of the real operator the test imitates, copied
  from every table the menu and the flow read, not only the flow's own. With several real operators, copy
  the one who has every right the ticket needs and the fewest rights outside the flow, and name the other
  in the report; "never admin" means never more than that operator has, whatever the account type is
  called. Its password exists only in the copy; a real account's password never goes into a brief.
- **Sample**: the ticket's real records. For to-do work, move them into the near future in the copy only
  (dates, status), so they look like work still to do; for period-close, reporting or audit work keep the
  real dates, take the copy close to the runs and include the months before the period: the filters and
  the derived columns follow the dates, and in a copy that starts with the period a filter left open toward
  the past returns the right rows by accident. Pick them so the flow's rules are exercised: two variants of
  the usual case and one awkward item. For a task that creates a record (a new customer, a new price
  list), take a real configured one, save its values as the answer key, and delete it and its children
  from the copy only; the key then grades what the participant enters.
- **Snapshot and reset**: a backup taken after setup, a reset script that restores it, and a verify-run
  query that lists, against the snapshot: the ticket's records; every other record the test account
  touched (must be zero); new documents and their numbers; messages queued or sent. Each test names its
  own backup file, or a second test of the same app overwrites the first one's snapshot without an error.
  Restoring the snapshot as a second database lets the verify-run compare every table (row count and
  checksum), which catches a write the ticket never mentions.
- **Browser state**: the app may keep a session, filters, columns or tabs in cookies, `localStorage` or
  `sessionStorage`. Before every run log out, clear all three for the test origin and read them back
  empty on the login page (the length of `document.cookie` and of both storages; a driver may withhold
  the values): closing and reopening a browser
  session can keep the profile, cookies included (`references/drivers.md`). A script cannot reach an
  `HttpOnly` cookie, so delete the rig's server-side sessions too; the old cookie then points at nothing.
  Otherwise the second participant inherits the first one's login or settings.

## 3. The ticket

Start from `templates/brief.md` and fill every slot:

- **Persona**: years of experience in the domain, none in this app, nobody to ask, a plain device. A
  persona sets what the participant knows, never how well it reasons: written as slow or weak with
  numbers, it still infers what the model infers and only writes its report in plainer words. When the
  user asks for a less able participant, say so, and offer what can be lowered: fewer years in the trade,
  trade terms it does not know. Write no ability words into the brief.
- **Task**: the manager's note with the real record numbers and the outcome wanted, in the words the
  business uses. Before saving, extract the visible texts of the flow's views and scripts (text between
  tags, string literals) and search the persona and the note for each, word-bounded, case and diacritics
  folded. Rewrite every hit that is a screen, menu, tab or button name, or a field label or help
  sentence copied whole. A single trade word that is also part of a label (invoice, batch, shift,
  customer) stays when the persona's trade uses it, and is listed in the run folder with that reason: on
  a setup screen the fields are named after the rules, so a note in business words cannot reach zero.
- **House rules**: only the ticket's records; no messages to anyone; any in-app help allowed; exports only
  for the files the ticket asks for. When the deliverable is a file, the participant cannot open it: it
  writes which button it pressed, and the moderator grades the export by its request in the router's log.
- **Tools**: only the screenshot, mouse and keyboard tool and the tab list, named exactly; every other
  tool forbidden by name; the host's own rules (notes vault, memory, observation logs, other browsers)
  declared off for this participant, because the person who asked wants a participant with no context.
- **Tool limits** (section 6 and the driver's section in `references/drivers.md`), told up front so they
  are not reported as problems.
- **Log**: one line per action with intent, choice, result and confidence, the markers BLOCKED, MISTAKE,
  SURPRISE, UNCLEAR, HELP, a first impression per new screen, screenshots saved to disk at each new
  screen and each block, a summary per ticket step.
- **Stop conditions**: done; three failed tries at one thing, then "STUCK AT STEP X" and the next step
  if it can be done without the stuck one; an action cap, so a lost participant stops instead of
  wandering (start from the template's value and raise it for a longer flow).
- **Final report**: the layout in the template; the moderator reads it, it is not the test's result.

## 4. The moderator dry run

Before the first participant, with the participant's account, in the rig:

1. Do every ticket step once, through the screens, to the end the ticket asks for.
2. At each step watch the app's error log and the network panel: an error the participant would meet is
   a rig defect until proven to be the app's.
3. Trigger each outbound effect once and confirm it was cut.
4. Read the timestamps of every row the dry run wrote against the clock you saw.
5. Run the verify-run query, then the reset script, then the verify-run query again: it must show the
   snapshot state.
6. Type every text a step depends on (a search, a code, a name) in each variant its records allow
   (diacritics, case, spacing), with the participant's driver. Participants rewrite what they copy from
   the ticket: four out of four typed a client name without the diacritics the ticket wrote, so a
   variant they never type is tested only here. The report lists the variants no participant typed,
   read from the transcript.
7. Open one of each thing the flow opens besides its screens (a PDF or other document shown in the
   browser, a print view, a download, a new window) with the participant's driver, then read the
   session's state: a driver can lose the whole session on one content type (`references/drivers.md`,
   section 4). What does not survive goes into the brief as a tool limit, with what the participant does
   instead.
8. Through the router, open at least one page whose text names the production address (a guide or a help
   page that quotes a link) and read the browser console, not only the HTTP status: a page the rewrite
   broke answered 200 and showed its error only on screen and in the console (section 2, Browser-side
   outbound).

**A rig reused for a later test or a retest** gets the screens' newer code copied in. Before the dry run,
diff the old and the new code of the flow's path for table and column names, check each against the
rig's schema (`INFORMATION_SCHEMA` or the stack's equivalent), add what is missing, and take a new
snapshot under the new test's own backup names, so the earlier test's snapshot stays as it was. Refreshed
code once read three columns and, the next time, two tables the copied schema lacked: every request of a
ticket step would have failed. A retest adds the layout and the answer key (`references/moderator.md`,
section 6).

The dry run may use an isolated automation browser (it keeps the participant's browser free and reaches
the network panel): it proves data, errors and rights, not what a screenshot shows. A finding from it that
depends on timing or on what is visible is marked "moderator dry run" and checked against the runs. A
snapshot read right after a click can predate a reload: wait for the element, not a fixed time.

## 5. Launching a run

1. Reset the database to the snapshot; start the app copy; log out in the browser; on the login page
   clear the test origin's cookies, `localStorage` and `sessionStorage`, delete the rig's server-side
   sessions, and read the three stores back empty (section 2, Browser state).
2. The participant's browser connected and on the rig's machine, its request to the rig seen in the
   server log (`references/drivers.md`, section 1); no other session using it (one run at a time).
3. Launch a fresh subagent with the filled brief as its whole prompt and its model named in the launch
   (Claude Code: the Agent tool's `model`), never inherited: a main session switched to another model
   launches default subagents on the new one, and a retest runs on the baseline's model
   (`references/moderator.md`, section 6). Write down its agent id: its transcript is
   `~/.claude/projects/<project>/<session>/subagents/agent-<id>.jsonl`; the counting script writes the
   model the transcript records, and the driver, into the run's `summary.txt`.
4. Do not message the participant while it runs. When it returns, save nothing from memory: run the
   verify-run query into `runs/<date>-<n>/verify-run.txt` and the counting script on the
   transcript into the same folder (`references/moderator.md`).
5. The second run uses a new subagent, after a new reset and a new browser clear (step 1).
6. After the last run of the session, stop what the test started. Stop, not delete: the rig's files and
   snapshot stay for the retest. Close the participant's browser session with the driver's own close
   call (Claude in Chrome: its tabs only, never the user's browser). Prove the app copy and the database
   container stopped by state, never by the stop command's result: the port no longer listening and its
   process gone (`Get-NetTCPConnection -LocalPort N`, `lsof -i :N`), the container exited. Stopping the
   shell that launched a server can leave the server running: a stopped background launcher reported
   success while the app copy still listened on its port.

## 6. Rig artefacts the participant must be told about

Each of these produced a false finding before it was in the brief (Claude in Chrome; another driver's
artefacts are in its section of `references/drivers.md`):

| Artefact | What the participant sees | In the brief |
|---|---|---|
| Native dropdown lists | the open list never shows in a screenshot | choose with the keyboard: letters and arrows |
| Date fields | shown in the browser's language (month/day/year) | a limit of the tool, not a problem to report |
| A tab the app opens | stays behind the participant's tab; for a person it comes to the front | check the tab list after a click that can open a tab |
| Hover text (`title`) | never appears in screenshots | write "I needed an explanation here", not "there is none"; the moderator checks the code |
| Local server | one request at a time, slow saves | timings say nothing about production |
