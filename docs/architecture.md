# Architecture Notes

## High-level system

```
Visitor browser
  |
Next.js website
  |-- archive routes
  |-- politician profile routes
  |-- record detail routes
  |-- promise detail/status routes
  |-- search
  |
Sanity CMS
  |-- Politicians
  |-- Records
  |-- Promises
  |-- Sources / Evidence
  |-- Events
  |-- Corrections
  |
Editorial workflow
  Draft -> Verification -> Review -> Published -> Correction/Archive
```

## Content relationships

- A politician can have many political records, promises, affiliations, and events.
- A political record belongs to one or more archive categories and may reference one or more politicians.
- Records have evidence/source items, including source URL, publisher, publication date, capture date, media type, and notes.
- Promise records have a jurisdiction, policy area, commitment date, deadline, status, and evidence of progress.
- A correction is linked to the record it amends and preserves a transparent history.

## Publication states

- Draft
- Needs verification
- In review
- Published
- Challenged
- Corrected
- Archived

Only Published content should be available in public queries by default.

## MVP editorial workflow

1. Researcher creates a draft record.
2. Add exact quote or promise wording, speaker, date, venue/context, and evidence links.
3. Editor verifies source, context, date, and classification.
4. Editor publishes.
5. The website automatically displays the record in relevant archive and profile views.
6. Challenges and correction requests enter an editorial queue; changes preserve the history.

## Security and reliability

- Admin/editor access must be authenticated and role-restricted.
- Secrets and API tokens must never be committed to Git.
- CMS write access should use server-side credentials only.
- Public data queries should expose only published records.
- Record source metadata and change history should be retained.
- User-submitted material should be private until reviewed.

## Frontend

The current prototype is a single-file HTML experience. The planned Next.js implementation should use shared components and content-driven pages rather than hard-coded archive entries.
