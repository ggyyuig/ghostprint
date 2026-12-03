# Requirements: Ghostprint

## Goal
Build a local-first web application that helps a reviewer find and remove sensitive traces from text documents without uploading document contents.

## User stories
1. A privacy-conscious writer can paste or upload a text document and run a local scan without credentials.
2. A reviewer can see a deterministic exposure score, finding counts, type, severity, confidence, line, and column without seeing raw sensitive values.
3. A document owner can select findings and create a clean copy using labels, masks, or removal.
4. A judge can run a synthetic demo in under one minute and download the sanitized output.

## Acceptance criteria
- No backend, network request, account, analytics, or persistence is required.
- Text upload accepts common text formats and rejects unsupported/oversized inputs with a clear message.
- Finding rows are keyboard-accessible and show visible focus/selection states.
- Redaction must not leak the selected raw values in label or mask mode.
- Scanner tests cover checksums, false positives, unicode offsets, overlap handling, deterministic output, and report safety.
