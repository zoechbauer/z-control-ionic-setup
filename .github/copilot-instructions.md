# z-control IONIC Setup Repository Instructions

## Project summary

This is the reusable Ionic + Angular frontend template for z-control applications. It provides tab navigation, settings accordions, Firebase authentication and data access, quota/statistics views, offline handling, localization, and Android packaging.

The shared Cloud Functions and backend code live in the separate [z-control Backend Functions](https://github.com/zoechbauer/z-control-backend-functions) repository. Do not add or assume backend implementation belongs in this repository.

## Technology and versions

- Angular 20 with standalone components and `bootstrapApplication`
- Ionic 8 and Ionic standalone components
- TypeScript 5.9 in strict mode
- RxJS 7 for state and event flows
- Firebase 11 through `@angular/fire`
- Ionic Storage/LocalForage for local persistence
- ngx-translate for English/German localization
- Capacitor 8 for Android
- Karma 6 + Jasmine 6 for frontend unit tests
- Angular CLI and SCSS

## Important source locations

- `src/main.ts`: application bootstrap and global Ionicon registration
- `src/app/app.component.ts`: application startup, native platform setup, storage initialization, and Firebase initialization
- `src/app/app.config.ts`: Angular providers, routing, Firebase, HTTP, translation, emulator setup
- `src/app/app-routes.ts`: root lazy-route configuration
- `src/app/tabs/tabs-routes.ts`: Main and Settings routes
- `src/app/main/`, `src/app/settings/`: primary pages
- `src/app/feature/`: feature-specific UI and behavior
- `src/app/ui/components/`: reusable UI components and settings accordions
- `src/app/services/`: injected application, Firebase, storage, connectivity, and platform services
- `src/app/shared/`: enums, constants, and interfaces
- `src/environments/`: generated Angular environment configuration
- `src/assets/i18n/`: translation resources
- `android/`: generated Capacitor Android project
- `tools/generate-env.js`: generates environment files from `.env.local` and process variables
- `docs/`: implementation, build, Firebase, Android, and testing documentation

## Architecture rules

- Use Angular standalone components. Do not introduce a root `AppModule`.
- Prefer `inject()` and `ApplicationConfig` providers over constructor-based DI or NgModule provider patterns.
- Keep route-level and feature-level code lazy-loaded where the existing structure does.
- Keep components focused on presentation and lifecycle coordination.
- Put reusable state, persistence, platform integration, Firebase, network, and formatting behavior in services.
- Use `BehaviorSubject`/RxJS observables for shared UI state and unsubscribe all subscriptions on component destruction.
- Use `runInInjectionContext()` for async Angular Fire calls when Angular injection context requirements apply.
- Preserve web and native behavior separately. The native app and browser app have different authentication and storage assumptions.

## Code conventions

- Follow the existing strict TypeScript configuration.
- Use PascalCase for classes, components, interfaces, and type aliases.
- Use camelCase for variables, methods, properties, and functions.
- Use ALL_CAPS for constants.
- Use semantic HTML elements and Ionic components already used by the project.
- Prefer `const`, arrow functions, template literals, and modern ES2022 syntax.
- Use meaningful names and small functions with one responsibility.
- Add error handling and contextual `console.error` messages for input, network, storage, and Firebase failures.
- Do not add `as any` unless an existing boundary requires it; prefer types and Angular Fire wrappers.
- Keep comments limited to non-obvious intent, lifecycle, or external-service behavior.
- Follow existing formatting and the 120-character lint limit.

## Firebase and environment configuration

- Environment settings come from `src/environments/environment.ts` and `environment.prod.ts`.
- These files are generated and ignored by Git. Update `.env.local.template` and `tools/generate-env.js` when adding a configuration variable.
- Run `npm run generate-env` after changing `.env.local`.
- `FirebaseCredentials.getFirebaseCredentials()` selects production or staging Firebase credentials.
- Production/native builds must not connect to localhost or `127.0.0.1` Firebase emulators.
- Emulator host selection belongs only in development/web contexts. Preserve the native-platform guard in `app.config.ts`.
- Firestore and callable Functions initialization belong in `app.config.ts`.
- Authentication and Firestore orchestration belong in `FirebaseFirestoreService` and its dedicated wrapper/util services.
- Do not expose real `.env.local` values or secrets in documentation or generated diffs.

## Local storage

- Use `LocalStorageService` instead of direct storage access in application code.
- Wait for `Storage.create()` before the first get/set operation.
- Preserve the service's fallback behavior and language/display-mode defaults.
- Add unit tests whenever storage initialization or persisted-state behavior changes.

## Testing

Frontend tests use Karma and Jasmine.

```bash
npm test
npm test -- --watch=false
npm run test:coverage
npm test -- --watch=false --include='src/app/path/to/changed.spec.ts'
npm run lint
npm run build
```

Use `npm test -- --watch=false --include='src/app/path/to/changed.spec.ts'` as a template and replace the path with the spec that covers the changed code. Run the relevant focused spec, or the full suite when the change affects shared behavior. Run `npm run build` for frontend production configuration changes. Follow Arrange-Act-Assert and test independent, repeatable behavior. Do not modify tests only to make an implementation pass.

The backend has its own Vitest suite in the separate backend repository.

## Build workflow

```bash
npm install
npm run generate-env
npm run lint
npm run build
npx cap sync android
npx cap open android
```

For local emulator work, start the Firebase emulators from the backend repository, then run the frontend with `ionic serve` or `npm start`.

Before Android release work:
- regenerate and verify the environment files
- ensure `USE_FIREBASE_EMULATOR=false` for production
- run `npm run build`
- run `npx cap sync android`
- open the Android project in Android Studio and use the documented signed-release workflow

## Commit messages

Use the Conventional Commit structure for commit messages:

```text
<type>[optional scope]: <imperative summary>

- <changed behavior or implemented improvement>
- <second change>
- <third change>
- <validation result>
```

Rules:
- Use one lowercase type such as `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`, `build`, or `ci`.
- Add an optional scope when it identifies the affected area, for example `feat(firebase): ...` or `fix(storage): ...`.
- Keep the summary concise, imperative, and without a trailing period.
- Separate the summary and commit body with a blank line.
- Use a hyphen and a leading capital for each bullet.
- Describe observable outcomes, not implementation trivia alone.
- Preserve existing user-authored changes and do not create a commit unless the user asks.

## Generated and sensitive files

- Do not hand-edit `www/` or generated Android web assets.
- Do not commit `.env`, `.env.local`, generated environment files, keystores, or Android signing properties.
- Use npm to change dependencies and commit `package-lock.json` together with the dependency manifest.
- Preserve existing Android Gradle and Capacitor configuration unless the task explicitly requires a platform upgrade.

## Documentation

- Put project guides in `docs/`.
- Update `docs/README.md` when adding or moving a guide.
- Update the root `README.md` for project-wide setup or architecture changes.
- Keep Markdown factual, concise, and in present tense.
- Use active voice, direct commands, working relative links, and current package names.
- Verify every documented command against `package.json` or a named external repository.
- Do not document `.env.local` values or Firebase credentials.

## Change checklist

Before completing a code change:
- identify the smallest relevant test and run it
- run `npm run build` for frontend production configuration changes
- run `npm run lint` for TypeScript or template changes
- run `npx cap sync android` for web asset or Capacitor plugin changes
- check native and web behavior when Firebase, authentication, storage, routing, or platform code changes
- verify no secrets or generated environment files are included
- update directly related documentation
