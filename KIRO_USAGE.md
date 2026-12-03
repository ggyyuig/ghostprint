# Kiro build journal

This project was built as a new Kiroween 2026 submission. The repository includes a product spec, project steering, and automated quality hooks under `/.kiro`.

## Factual submission note
Before submitting, replace this file's summary with the exact Kiro surface, dates, prompts, and feature usage that the builder actually used. The repository must not overclaim Kiro usage: a `.kiro` directory alone is not proof of tool use under the official rules.

## Intended engineering loop
- Spec-driven requirements in `.kiro/specs/ghostprint-product.md`.
- Persistent privacy and accessibility constraints in `.kiro/steering/project.md`.
- Test/build automation in `.kiro/hooks/quality.json`.
- Pure TypeScript scanner with deterministic unit and property-based tests.
- UI composed around a stable scanner API and a local-only product promise.
