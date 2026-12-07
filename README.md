# Drops.

A local-first home espresso companion and dial-in log built with **Kotlin Multiplatform**, **Compose**, **SQLDelight**, and **Ktor** — [robinrehbein.de/work/drops](https://robinrehbein.de/work/drops).

Bought a bean again after a year? Your recipe and grind setting are right there. Drops keeps track of your beans with roast date and freshness, logs dial-in attempts, saves the winning recipe per bean, tracks machine care & water filter reminders, and explores cafés and roasters on a map — working fully offline without an account, with optional self-hosted sync.

| Daily Home | Café & Roaster Map |
|---|---|
| ![Drops Daily Home](store-assets/screenshots/03-daily-home.png) | ![Drops Explore Map](store-assets/screenshots/04-explore-map.png) |

## Architecture (Kotlin Multiplatform + Ktor)

- **`core/`** — Shared models, domain logic (roast freshness, care plans, dial-in advice, palate profile, map projections), and sync protocol (JVM, iOS).
- **`data/`** — SQLite persistence via SQLDelight, `DropsRepository`, optional `SyncClient`, and sample data (Android, JVM tests, iOS `DropsKit.framework`).
- **`androidApp/`** — Native Jetpack Compose Android app (`./gradlew :androidApp:installDebug`).
- **`server/`** — Optional Ktor sync server with SQLite (`./gradlew :server:run`).
- **`iosApp/`** — Placeholder for the SwiftUI iOS client.

Run native unit tests across core, data, and server:

```bash
./gradlew :core:jvmTest :server:test :data:jvmTest
```

See [`docs/native-app.md`](docs/native-app.md) for full server configuration, Coolify deployment, Google Play setup, and feature details.

## Legacy Expo / React Native App

> **Being replaced:** The earlier React Native / Expo implementation in `app/` and `src/` is kept for reference while the Kotlin Multiplatform app takes over.

```bash
npm install
npm run db:prepare
npx expo start
```

### Scripts

- `npm test` — unit + DB + state-machine tests
- `npm run test:coverage` — coverage report (`src/domain/**` enforced at 100%)
- `npm run typecheck` — TypeScript strict check
- `npm run lint` — ESLint
- `npm run e2e:ios` / `npm run e2e:android` — Maestro flows (release build required)
- `npm run db:generate` — regenerate Drizzle migration from `src/db/schema.ts`
- `npm run db:bundle` — combine generated migrations into `src/db/migrations/bundle.json` for the runtime
- `npm run db:prepare` — `db:generate && db:bundle`

### Legacy Stack

Expo SDK 54 · Expo Router · TypeScript strict · Drizzle ORM + expo-sqlite · Zustand · TanStack Query · react-native-reanimated · @shopify/react-native-skia · zod · date-fns · react-i18next · @sentry/react-native · jest@^29 + @testing-library/react-native · Maestro.

## Design

See [`docs/superpowers/specs/2026-05-08-drop-design.md`](docs/superpowers/specs/2026-05-08-drop-design.md) for the v1 design spec, and [`docs/superpowers/plans/2026-05-08-drop-v1.md`](docs/superpowers/plans/2026-05-08-drop-v1.md) for the implementation plan.

## License

[MIT](LICENSE)
