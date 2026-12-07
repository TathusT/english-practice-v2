# English Journey — prototype 0.1

## Run locally
Install Node.js 20+ and run `npm install`, then `npm run dev`. Open the URL printed by Vite (usually http://localhost:5173). For production: `npm run build`, `npm run preview`. Import the repository into Vercel as a Vite project. No API keys required.

## Actual content
230 original vocabulary entries, 1,000 distinct sentence examples generated from 20 reusable patterns × 50 actions, 20 chunk patterns. Thai and Vietnamese translations are draft, not professionally reviewed; CEFR labels are approximate. No 5,000-word dataset is included. JSON files are in public/content. The sentences are pattern drills, not 1,000 independently authored dialogues.

## Implemented
Responsive React/TypeScript UI, language choice each refresh, nine themes, flashcards, typing, choice, translation, builder, chunks, TTS listening, basic review, dictionary, favorites filter, XP, localStorage progress, mistake history, backup/reset. Reading and conversation are explicitly labeled short-sentence practice previews, not full stories or branching scenarios. English UI labels remain in some places. No backend, PWA, images, full grammar, speaking assessment, matching game, or placement test. No cross-device sync. Answer matching is exact after normalization; valid alternatives may be rejected. Mastery is a simple three-correct heuristic. Backup validation is basic. XP protection is session-local, not a secure ledger. Content tests check structure and duplicates only.

## Verification
`npm test` executed successfully in authoring environment. npm registry DNS was unavailable, so dependency installation, TypeScript/build, browser testing and deployment could not be performed. Run these locally before deploying. No deployed URL. This is a partial implementation, not the full master prompt.

## Vocabulary update
Current vocabulary: 716 unique entries ({'A1': 311, 'A2': 199, 'B1': 206}). See CONTENT_STATUS.md. CSV included. Not a complete A1–B1 curriculum.

## Vocabulary update
Level selection removed from all modes. Source: vocabulary-complete.json, 4620 records; 4592 playable records with both translations; original preserved as vocabulary-source.json. Missing POS is displayed blank. Source IDs differ from older vocabulary, so old per-word progress may not match.

## v2.0 shared profiles
Node 22 recommended. `npm install` then `npm run dev`. Local dev uses the `user/` folder (gitignored); use the same running server from PC and phone on LAN. Production: import repository into Vercel, create a **private Vercel Blob store**, connect it to the project (BLOB_READ_WRITE_TOKEN), redeploy. Do not commit tokens. The API uses `user/<normalized-name>.json` in Blob. No password: anyone with access can impersonate any name including admin; restrict site access if possible. Admin Settings exports all profiles in one JSON and imports matching profiles; it downloads a pre-restore backup first. Restore is not atomic across multiple profiles. Keep backups offline. Local and production storage are separate; export/import to migrate. Existing browser progress can be imported when creating a new profile. Polling every 15 seconds and on focus; writes queued per browser. Stale revisions are rejected, with unsaved data export and manual reload/import recovery. Revision check is not atomic across simultaneous serverless requests; avoid simultaneous edits to the same profile. No offline sync guarantee. Local API tests run with npm test. Vercel Blob integration and frontend build require installed dependencies and live configuration; not verified in creation environment. Existing reading/conversation previews remain unchanged.
