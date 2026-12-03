# Ghostprint — Product Spec

## Product promise
Ghostprint is a local-first, deterministic privacy workbench. It lets a person paste or upload text, see sensitive traces mapped to their exact locations, and export a cleaned copy without sending document contents to a server.

## User stories
- As a privacy-conscious writer, I can scan pasted text and immediately see a risk score and finding count.
- As a reviewer, I can inspect each finding with severity, type, line, and confidence without exposing more content than needed.
- As a document owner, I can redact selected findings with labels, masks, or removal and download the sanitized result.
- As a skeptical security lead, I can verify that scan processing is local, deterministic, and transparent.

## Acceptance criteria
1. The app works without credentials or a backend.
2. The main workflow is usable by keyboard and has visible focus states.
3. Findings are rendered with a line/column and severity; the original value is never shown in the findings list.
4. Redaction offers labels, masking, and removal; export is available as plain text.
5. A demo document is included so a judge can experience the complete flow in under one minute.
6. Empty, too-large, unsupported, and text-file upload states are handled clearly.
7. The UI is haunted but purposeful: spectral cards and scanline accents communicate trace discovery, not decoration alone.
