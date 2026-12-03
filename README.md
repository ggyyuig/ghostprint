# Ghostprint 👻

> **Find the data that haunts your files.**

Ghostprint is a local-first privacy workbench for incident handoffs, logs, configs, and notes. It detects sensitive traces in the browser, maps each finding to a line and column, and creates a clean copy with explainable labels, masks, or removal. The original document never leaves the device.

Built for **Kiroween 2026 · Costume Contest**.

## Why it matters

A secret in a handoff note is easy to miss because it looks like ordinary text. Ghostprint gives the reviewer a visual map of exposure instead of asking them to trust a black-box upload. Its spooky visual language turns invisible traces into something reviewable: a trace chamber, an exposure index, and an exorcism kit.

## Features

- Offline deterministic detection for email, phone, payment card, Chinese ID, IP, secrets, private keys, JWT, URL credentials, IBAN, SSN, and custom terms.
- Overlap-aware prioritisation so a private key or credential wins over weaker matches.
- Risk score with transparent heuristic weights (not a probability).
- Redaction modes: semantic labels, length-preserving masks, or full removal.
- Safe findings list never renders original sensitive values.
- Text file input with 2 MB file limit and clear local error states.
- Keyboard-friendly controls, visible focus states, responsive layout, and high-contrast severity labels.

## Run locally

Requires Node.js 22+ and pnpm 11+.

```bash
pnpm install
pnpm dev
```

Open `http://127.0.0.1:4173` and click **Try the haunted demo**. The demo is synthetic and uses only `.invalid` email addresses and non-operational fixtures.

```bash
pnpm test   # scanner unit + property tests
pnpm build  # production build in dist/
```

## Privacy model

Ghostprint has no backend, analytics, network requests, accounts, or persistence. The scanner is a pure TypeScript module. Reports intentionally omit raw values, filenames, and original finding IDs. The only output that includes document text is the user-requested local redacted copy.

## Kiro build trail

This repository intentionally includes the root `/.kiro` directory:

- `.kiro/specs/ghostprint-product.md` — requirements and acceptance criteria.
- `.kiro/steering/project.md` — project constraints for privacy, accessibility, and the visual system.
- `.kiro/hooks/quality.json` — test/build hooks for keeping edits verifiable.
- `KIRO_USAGE.md` — submission write-up draft describing how Kiro was used.

## Submission checklist

See [`SUBMISSION.md`](SUBMISSION.md) for the English Devpost write-up, three-minute demo script, manual test steps, and deployment checklist.

## License

MIT — see [`LICENSE`](LICENSE).
