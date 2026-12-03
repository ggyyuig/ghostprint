# Ghostprint — Steering

- Product language is concise, calm, and privacy-first. Never reveal scanned values in UI copy, logs, analytics, or error messages.
- Keep all scanning local and deterministic. No network calls from the product.
- Prefer small pure functions and explicit types. Avoid introducing a backend for demo features.
- Use CSS variables and semantic HTML. Every interactive element needs an accessible name and visible focus state.
- Keep the spooky aesthetic restrained: charcoal surfaces, lilac spectral accents, amber risk signals. Avoid gore, flashing effects, and low contrast.
- When changing detection logic, add tests for false positives, unicode offsets, overlap handling, and redaction leaks.
- The root `.kiro` directory is part of the judging artifact and must never be ignored.
