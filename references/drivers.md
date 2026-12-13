# Browser drivers: what the participant gets, what each one distorts

Load triggers: choosing the participant's browser; filling the tool section of the brief; counting a run made with a driver other than Claude in Chrome

The rest of the method does not depend on the driver. What does: the tool names in the brief, the
gesture/looking mapping the counting script uses, how a clean browser is made, and the driver's own
artefacts, which go into the brief so they are not reported as problems.

## Contents

1. Before choosing: the browser must reach the rig, and one look must be cheap
2. Claude in Chrome (default)
3. agent-browser (annotated screenshots)
4. agent-browser on coordinates
5. Another driver

## 1. Before choosing: the browser must reach the rig, and one look must be cheap

A rig served on `localhost` is reachable only from a browser on the same machine. Before the first run,
prove the machine by the rig, not by the driver: load the rig's login page in the browser the participant
will use and see that request in the rig's own log. A list of connected browsers (`list_connected_browsers`
for Claude in Chrome) can mark a browser on another computer as local, because its flag compares the
operating system only. When two browsers are listed, or the load "ended without loading a page" and the log
shows nothing, look for the browser's process on the rig's machine (`tasklist /FI "IMAGENAME eq chrome.exe"`
on Windows), ask the user to open one there, and select it by its id. A browser on another machine needs
the rig on an address it can reach, which reopens the isolation checklist. The same check ends with one
screenshot: a browser that loads the page can still time out on every capture while its window is
minimized or behind others.

Then take one look, with the driver's normal call, at the flow's heaviest page (the widest table, the
longest list) and read the size of what came back. A run needs dozens of looks: above a few thousand
tokens per look the participant's context fills before the flow ends, and the driver is out for this
flow. An annotated agent-browser screenshot of a 25-row grid with 20 columns returned about 600 numbered
elements, most of them outside the viewport, and passed 25,000 tokens; the coordinate variant (section 4)
returned the image alone.

If the default driver is not available, say so and ask before switching: the driver changes what the
participant can see, so the user decides.

A run needs the user in one of two ways, and a plan that names the test settles which before it is
approved. Either the user is present at a stated time to keep the default driver's window in front
(section 2), or the user chose beforehand a driver that runs without them, knowing what it distorts:
agent-browser (sections 3 and 4) or another isolated automation browser, such as chrome-devtools in
isolated mode (section 5). Left to the step, the question can meet an unattended session, which can do
neither: the default driver needs the window, and a switch needs the user's yes.

## 2. Claude in Chrome (default)

- Allowed tools: `mcp__claude-in-chrome__computer`, `mcp__claude-in-chrome__tabs_context_mcp`,
  `mcp__claude-in-chrome__tabs_close_mcp`. ToolSearch line:
  `select:mcp__claude-in-chrome__computer,mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__tabs_close_mcp`.
- Gestures: `left_click`, `right_click`, `double_click`, `triple_click`, `type`, `key`, `scroll`,
  `left_click_drag`, `hover`, `scroll_to`. Looking: `screenshot`, `zoom`, `wait`.
- Clean browser: log out, then on the login page clear the test origin's cookies, `localStorage` and
  `sessionStorage` and read them back empty (`references/rig.md`, section 2, Browser state). The driver
  withholds the values of `document.cookie` and `sessionStorage`, so read the three lengths.
- Window: the participant's browser window stays in front and unminimized for the whole run, and nobody
  clicks in it; a hidden window freezes screenshots and the run stalls. Ask the user for it before the
  first run.
- Viewport: before the first run, after `resize_window`, read `innerWidth`, `screenX` and `outerWidth` in
  the page as the moderator (`javascript_tool`): the resize reports success while nothing changes. A
  minimized window (`screenX` near -32000) or a maximized one ignores it, and only the user can restore
  it. Chrome stops near 670 px of outer width (a 659 px viewport at last verification), so for a narrower
  viewport, such as a phone layout, ask the user for page zoom on the rig's origin (the width at 100%
  divided by the zoom: 659 px at 125% read 527), record the viewport in the report, and ask the user to
  reset the zoom after the last run, since Chrome keeps it for the origin. The brief then tells the
  participant the page is zoomed on purpose.
- Counting: `scripts/analyze_transcript.py` (default driver).
- Artefacts for the brief: the table in `references/rig.md`, section 6.

## 3. agent-browser (annotated screenshots)

No coordinate click: `agent_browser_screenshot` with `annotate: true` puts a number on every clickable or
typable element, and clicks and typing go to `@eN`. The number list covers the whole page, not the
viewport, so this variant suits small pages only; measure it first (section 1) and use section 4 for a page
with a data grid.

- Open the session as the moderator with `allowedDomains` set to the rig's host (`["localhost"]`): the
  browser then refuses every other host, so an absolute link to production in a page goes nowhere. Prove
  it once with a harmless outside host, never with production.

- Allowed tools: `mcp__agent-browser__agent_browser_` + `screenshot`, `click`, `type`, `press`, `scroll`,
  `wait_ms`, `back`, `tab_list`, `tab_switch`, `tab_close`; every call with the session name the moderator
  opened. Forbidden by name in the brief: `open`, `snapshot`, `get_text`, `read`, `eval`, `fill`, `select`,
  `wait_for_text`, `find`. The brief also says `selector` takes only an `@eN` from the last annotated
  screenshot, never CSS, and no cropped screenshots: left unsaid, a participant guesses CSS selectors
  (a dialog body, a table wrapper) to crop and to scroll, which no person can do.
- Gestures: `click`, `type`, `press`, `scroll`, `back`, `tab_switch`. Looking: `screenshot`, `wait_ms`.
- Clean browser: closing the named session (`agent_browser_close`) and opening it again under the same
  name keeps the profile: the open reported `reused: true` with the first open's launch hash, and the
  first run's session cookie was still on the page. So, as the moderator on the rig's login page, expire
  every cookie of the origin and clear both storages with `agent_browser_eval`, delete the rig's
  server-side sessions (a script cannot reach an `HttpOnly` cookie), and read `document.cookie` and
  `localStorage.length` back empty.
- Counting: `scripts/analyze_transcript.py --driver agent-browser`.
- Artefacts, all told in the brief:
  - the number list returned with each screenshot holds elements outside the viewport (a link far below
    the visible part of the page): tell the participant to use only numbers visible in the image;
  - the numbers mark every clickable thing and the list names them, an affordance hint a person does not
    get: a step the participant passes is weaker evidence than with the default driver;
  - no hover at all, so `title` text is never seen;
  - the default viewport is smaller than a laptop screen: read its size in the dry run and state it in
    the report;
  - `agent_browser_scroll` without a selector does not move a page or dialog that scrolls inside its own
    container; the participant falls back on clicking inside and pressing PageDown. Find in the dry run
    how each scrolling container of the flow moves with the allowed calls, and write it in the brief;
  - a ref taken before the page redraws part of itself fails as "stale ref": the participant must take a
    new screenshot, so a redraw costs it a gesture a person would not spend;
  - a PDF shown in the browser ends the session: section 4, the same artefact.

## 4. agent-browser on coordinates

The participant looks at plain screenshots and clicks by position, as with Claude in Chrome. It needs the
agent-browser MCP server started with the profiles `core,mobile` (`agent-browser mcp --tools core,mobile`;
a change to the host's MCP configuration: ask the user, then reconnect the server) and was exercised on
agent-browser 0.41 with its headless Chrome.

- Moderator setup per run: `agent_browser_open` with the session name, the rig's logout page,
  `allowedDomains` set to the rig's host and `extraArgs: ["--hide-scrollbars", "false"]` (headless
  screenshots hide scrollbars by default, and a person sees them); then `agent_browser_set_viewport` to a
  laptop size (1366 x 768) and the login page.
- The participant calls every tool with the session name only. A later call without options keeps
  `allowedDomains` and `extraArgs` (it reports `reused: true` and the open's launch hash), but not a daemon
  option such as `idleTimeout` set on the open: that call restarts the background browser with the
  default options (`restartedBackground: true`, another launch hash, one tab on `about:blank`).
- Allowed tools: `mcp__agent-browser__agent_browser_` + `screenshot` (no `annotate`, no `selector`),
  `wait_ms`, `mouse_move`, `mouse_down`, `mouse_up`, `mouse_wheel`, `keyboard_type`, `press`, `tab_list`,
  `tab_switch`, `tab_close`; every call with the session name. Forbidden by name: `open`, `click`, `type`,
  `fill`, `select`, `scroll`, `snapshot`, `get_text`, `read`, `eval`, `find`, `wait_for_text`, `set_viewport`.
- Gestures: a click is `mouse_move` + `mouse_down` + `mouse_up` and counts once; a drag (a `mouse_move`
  while the button is down) counts once; a `mouse_move` not followed by `mouse_down` is a hover;
  `mouse_wheel`, `keyboard_type`, `press`, `tab_switch`. Looking: `screenshot`, `wait_ms`, `tab_list`.
- Counting: `scripts/analyze_transcript.py --driver agent-browser-mouse --step-from NAME=HH:MM:SS ...`. The
  gestures carry no element name, so the moderator reads each step's start off a run without a split
  (`references/moderator.md`, section 1); a `START STEP N` line the participant writes as it goes
  (`--step-text`) spares that, but it may arrive only in the final report. Help: `--help-time` ranges.
- Clean browser: as in section 3 (cookies and both storages cleared by the moderator and read back empty;
  a close and a reopen alone keep them).
- Artefacts, all told in the brief:
  - native dropdown lists and a date field's calendar are drawn in the screenshot, but a click on an option
    or a day does not reach them: click the control, then arrows and Enter; digits one by one with `press`
    in a date field, where `keyboard_type` does nothing;
  - `mouse_wheel` scrolls only vertically (it ignores `dx` and a held Shift): a table wider than the
    window moves by dragging its scrollbar, which shows only with `--hide-scrollbars false`;
  - over an area that scrolls inside the page (its own `overflow-y: auto`, the document no taller than
    the window), `mouse_wheel` can report `scrolled: true` and deliver a trusted wheel event while nothing
    moves (`scrollTop` stays 0); observed on one app at last verification;
  - hover text the page draws appears after a `mouse_move`; the browser's own `title` text does not;
  - after an export the browser shows nothing; the request in the rig's log is the evidence;
  - a PDF shown in the browser (a link to it, or its address) restarts the headless browser with an empty
    profile: the call succeeds, fails or times out, and the next one reports `launched: true` with one tab
    on `about:blank`; the login, every cookie and `localStorage` are gone, and the run with them. A PDF of
    a few hundred bytes does it; the same calls without a PDF keep `launched: false`. Applies to section 3
    too, same browser. The brief then says not to open documents: the participant writes which one it
    would open and what it would look for there, the moderator opens it after the run, and a step that
    needs what the document says is reported as not tested with this driver;
  - a click costs three calls and a person's one: compare gestures, not calls, with another driver's run.

## 5. Another driver

Before the first run, write its section here from one moderator session with it: the allowed tools and
the ToolSearch line, which calls are gestures, how a clean browser is made, what the participant sees that
a person would not (and the reverse), and how its transcript is counted. Ask the user before using it.
