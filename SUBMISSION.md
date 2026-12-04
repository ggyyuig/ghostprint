# Ghostprint — Kiroween 2026 submission draft

## Category
**Costume Contest**

## One-line pitch
Ghostprint is a local-first privacy workbench that turns secrets hiding in ordinary documents into a reviewable haunting — then creates a clean copy without uploading the original.

## Description
Incident handoffs, logs, and config notes are full of data that looks like normal text until it becomes a breach. Ghostprint scans text in the browser, maps sensitive traces to exact line and column locations, and lets a reviewer select what to exorcise. The exposure index is a transparent deterministic heuristic, not a probability. Redaction can explain a replacement with a semantic label, preserve the footprint with a mask, or remove it entirely.

The app is intentionally local-first: there is no backend, login, analytics, network request, or document persistence. The findings list never renders original values. The synthetic demo is safe to share and uses non-operational fixtures.

## Why Costume Contest
The haunted interface is functional language, not decoration: the trace chamber is where input is inspected, the exposure index prioritizes review, the finding list makes invisible traces tangible, and the exorcism kit produces a safe artifact. Lilac spectral accents distinguish local privacy controls; amber and red map urgency; low-motion orbiting marks the otherwise invisible processing state.

## Judge walkthrough (under 60 seconds)
1. Open the app and click **Try the haunted demo**.
2. Point out that the document has not been uploaded and the header says **100% local**.
3. Read the exposure index and the count of mapped traces.
4. Toggle one finding off to show reviewer control; switch Critical/High filters.
5. In **Exorcism Kit**, try **Explain with labels**, **Mask in place**, and **Remove entirely**.
6. Click **Download .txt** and open the downloaded clean copy.

## Kiro usage write-up — complete before submitting
The repository includes the project spec, steering file, and quality hooks under `/.kiro`. Before submission, replace this paragraph with the factual Kiro session details: which Kiro surface was used (IDE, CLI, Web, or Crew), the dates/period of use, the prompts or spec workflow that shaped the scanner and UI, and the concrete hook output that caught a bug. Do not claim a Kiro feature that was not actually used.

The intended engineering loop is documented in `KIRO_USAGE.md`: spec first, persistent privacy/accessibility steering, and tests/build hooks after source edits. The scanner is pure TypeScript and includes deterministic tests plus property-based checks for overlap handling, unicode offsets, idempotence, and redaction leakage.

## Links to fill before Devpost submission
- Public GitHub repository: `https://github.com/ggyyuig/ghostprint`
- Working app URL: `https://ggyyuig.github.io/ghostprint/`
- Public YouTube demo (<3 minutes recommended): `REPLACE_WITH_PUBLIC_YOUTUBE_URL`
- Optional social post: `REPLACE_OR_DELETE`
- Optional blog post: `REPLACE_OR_DELETE`

## Manual test information
- No account required.
- No login credentials required.
- Test in a current Chromium, Firefox, or Safari browser.
- Click **Try the haunted demo** for a complete synthetic fixture.
- To test your own data, paste text or upload `.txt`, `.md`, `.csv`, `.log`, `.json`, `.yaml`, `.xml`, or `.html` up to 2 MB.
- The app is free to use and should remain publicly accessible throughout the judging period.

## Video outline (2:20)
- 0:00–0:15 — Problem: secrets hide in ordinary handoffs.
- 0:15–0:35 — The local-first promise and the Costume Contest concept.
- 0:35–1:05 — Load the demo, show the score and line/column map.
- 1:05–1:35 — Filter findings, toggle selection, explain that raw values are never shown.
- 1:35–2:05 — Switch redaction modes and show the clean preview.
- 2:05–2:20 — Download the artifact, close with the privacy guarantee.

## Compliance checklist
- [ ] New project started during the official submission period.
- [ ] Public GitHub repository, not GitLab/Bitbucket.
- [ ] `LICENSE` is visible and recognized by GitHub.
- [ ] Root `/.kiro` is committed and not ignored.
- [ ] Actual Kiro usage is accurately documented.
- [ ] Public working app URL is free, accessible, and does not require login.
- [ ] Public YouTube demo shows the app on the built-for device and uses permitted media only.
- [ ] All submission material is in English or has complete English translations.
- [ ] Verify eligibility, registration, and any team/bonus prize claims separately in Devpost.
