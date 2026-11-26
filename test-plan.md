# Required audit procedure

**Target chosen:** https://rabtechacademy.in/ (public homepage). Confirm with the mentor that this is an acceptable target before final submission if the task portal specifies a different website.

## A. Lighthouse audit (required)
1. Open the target homepage in Chrome on desktop.
2. Open DevTools → Lighthouse.
3. Select **Accessibility** (also select Best Practices if desired, but report accessibility results separately).
4. Use Desktop mode and run the report.
5. Save the report as HTML or JSON in `evidence/lighthouse/`.
6. Repeat in Mobile mode if time permits.
7. Record the tested URL, date/time, Chrome version, device mode, score, and each relevant finding.

## B. Keyboard-only navigation (required)
1. Reload the page and do not use the mouse.
2. Press Tab repeatedly; use Shift+Tab to move backwards.
3. Use Enter or Space to activate links and buttons; use arrow keys where appropriate.
4. Record whether every interactive control is reachable, whether focus is visible, and whether focus order is logical.
5. Capture genuine screenshots of any observed problem and save them in `evidence/keyboard/`.
6. Do not claim a keyboard defect unless you reproduce it.

## C. Five findings
Document five confirmed accessibility **or architecture** issues in `accessibility-audit.csv`. For each issue include:
- unique issue ID and exact page/component;
- WCAG reference only where it is genuinely applicable;
- screenshot/file evidence;
- severity/priority and user impact;
- smallest practical remediation;
- status and owner.

If a test passes, do not create a defect for it. If fewer than five issues are found, discuss the scope with the mentor rather than inventing findings.

## D. Architecture audit
Review the monorepo skeleton and document any actual gaps found. The starter structure is:
- `client/`: browser UI and presentation logic;
- `server/`: API routes, validation, and server-side rules;
- `docs/`: audit method, architecture, setup and decisions;
- `tests/`: cross-workspace/integration test location;
- `evidence/`: Lighthouse reports and keyboard screenshots.

## Evidence integrity
Only save screenshots and Lighthouse exports captured from the actual browser run. Do not use mock screenshots or generated images as evidence.
