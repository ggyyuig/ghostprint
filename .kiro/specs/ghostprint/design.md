# Design: Ghostprint

## Architecture

- React/Vite shell with no server dependency.
- `src/lib/scanner.ts` is a pure TypeScript detection and redaction engine.
- `src/App.tsx` owns ephemeral UI state: source text, selection, filter, redaction mode, and download actions.
- `src/styles.css` provides the responsive spectral visual system and accessible focus states.

## Privacy boundaries

The scanner's internal `Finding.value` is used only to create the requested local redacted output. The findings list uses type-specific previews, and `safeReport` emits only allowlisted metadata. No browser storage or network API is called.

## Detection strategy

Detector candidates are generated in privacy priority order and overlap is resolved with a range occupancy map. Validators include Luhn, Chinese ID date/checksum, IBAN mod-97, JWT JSON structure, and bounded contextual secret patterns. Redaction merges any caller-provided overlap ranges before replacing text.

## Verification

Vitest runs unit and fast-check property tests. Kiro PostFileSave hooks run scanner tests after scanner edits and a production build after app edits.
