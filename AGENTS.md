# Development instructions — Sprite Postprocess

This repository contains a standalone sprite post-processing toolkit, not game logic.

- Keep the original RGBA source image immutable; export derived revisions and record hashes, transforms and provenance.
- Preserve deterministic replay of local edits, masks, crop registration and per-frame anchors.
- Changes that affect extraction/alignment must be covered by unit tests; editor/patch behavior requires browser regression tests.
- Do not invent access to external ImageGen APIs or claim test fixtures are generated artwork.
- Do not require any Hellscape asset or browser runtime for production operation.
- Keep experimental outputs, screenshots and GIFs under ignored `artifacts/`; version source code, meaningful test inputs, docs and canonical fixtures.
- Use versioned docs and PRs for changes; avoid duplicate code paths and avoid merge before the required reviews.
- When the tool is imported into another application, integration details go in that application's documentation, not in this general tool's core rules.

## Interface and content design

Apply these rules when designing, implementing, or reviewing interfaces and when writing issues, functional specifications, or design documents.

- Design around the user's task. Keep the interface simple, easy to scan, readable, and easy to use. Show only information relevant to the current task, using clear, concise language suited to the audience.
- Avoid unnecessary disclaimers, redundant qualifications, filler introductions, and explanations of self-explanatory controls. Keep text and visual components that serve a purpose.
- Keep functional, technical, editorial, and design specifications, internal metadata, implementation details, processing procedures, and methodology in documentation, metadata, or administrative tools. Surface technical details in the editor when they help users carry out their work, such as checking alignment or tracing an export.
- Use progressive disclosure for useful secondary information. Avoid sections, dialogs, tooltips, and advanced settings for details that serve no user need.
- Keep required legal, attribution, safety, and accessibility information available, along with details users need to make informed decisions. Consider mobile use and avoid unnecessary clutter and scrolling.
- Before completing an implementation or review, check every visible element. Remove anything that does not help users understand, navigate, or complete their task. Treat superfluous information as a design defect.
