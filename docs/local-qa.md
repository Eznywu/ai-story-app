# Run the family story app locally

Use this run for Phase A and the poster follow-up. Record the commit before you start. The local flow uses generated fixtures for story, narration and artwork. The recording suite uses synthetic microphone input and a normal test session.

## Start the app

Use Node 24 and npm with a clean checkout. Set up an empty, disposable PostgreSQL database on your own machine. For example, with PostgreSQL already running and your local role allowed to create databases:

```sh
createdb audiobook_test
export DATABASE_URL="postgresql://localhost/audiobook_test"
export MOCK_PROVIDERS=1
git rev-parse HEAD
npm ci
npx prisma migrate deploy
npm run build
npm start
```

Add your local PostgreSQL role to the connection string if needed. Use a fresh terminal for the browser tests below. Open http://localhost:3000, choose a listener, theme, length and default narrator, and create a story. Open the reader, play narration, save the poster, then refresh My Stories. Reopen the story and confirm the audio and saved poster survive refresh. A second poster save should preserve the first save. The default guest mode is suitable for a disposable single-family fixture. A mock audio tone confirms the audio path. A human listening session is needed to rate real narration.

## Verify a change

Run from the repository root with the local test database and mock setting above. Install Chromium once per Playwright version.

```sh
npm test
npm run lint
npm run build
npx tsc --noEmit
npx playwright install chromium
npm run test:ui
```

On hosts where the tsx launcher cannot create its IPC socket, the same unit tests run with:

```sh
node --import tsx --test tests/*.test.ts tests/narration/*.test.ts tests/voices/*.test.ts
```

Playwright starts its own built server on port 3456, enables sign-in and seeds a test account. Its database must be on localhost or 127.0.0.1 and end in `_test`. Use a clean local checkout without provider credentials. The harness clears hosted storage settings and writes screenshots under `test-results/screenshots`. Set `UI_SCREENSHOT_DIR` for a different location. The separate recording screenshots task accepts `AB18_SHOT_DIR`. Some UI cases stub network responses. The recording cases exercise the application API and database.

## Capture a result

Use the existing Audio Book OS Work item. Record the date, source commit, environment, database scope, mock/live mode, test counts, skipped or failed cases, first failed step and the next owner. Include the fix commit and an independent retest on the same build when available. A local verified fix still needs integration and release tracking.

## Hosted preview

The Vercel build command applies migrations before compiling. Check the Preview database identity, migration history and public/private store bindings against Production in the platform console before triggering a new deployment. Record redacted identities and the exact deployment URL, then run the hosted family journey with two synthetic parent accounts. Keep private voice material out of public logs and tickets. Use the existing Phase A inventory and record Eason’s separate decisions for a paid live run, merge and release.

- [Phase A configuration and release gates](phase-a-release-candidate.md)
- [Capped listening test](voices/live-test-plan.md)
- [Audio Book OS](https://app.notion.com/p/401f569f891e8044b3b9e9b038fa82b8)
