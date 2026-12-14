# CalPT

CalPT is a mobile calorie and nutrition tracker. Point your phone's camera at a
meal to log it, keep a running daily total, and sync your calories with Apple
Health. Built with Expo and React Native, it runs on iOS, Android and the web
from a single codebase.

> Interface and prompts are in European Portuguese.

## Features

- Scan meals with the camera to log food quickly
- Daily calorie tracking with a running total
- Apple Health sync (read and write calories)
- Accounts and sign-in (Supabase)
- Local persistence with Drizzle ORM and secure storage
- Light and dark mode, haptics, and localized UI

## Tech stack

- [Expo](https://expo.dev/) ~52 and [React Native](https://reactnative.dev/) 0.76 (TypeScript)
- [Expo Router](https://docs.expo.dev/router/introduction/) for navigation (typed routes)
- [Supabase](https://supabase.com/) for auth and backend
- [Drizzle ORM](https://orm.drizzle.team/) for data
- [Zustand](https://github.com/pmndrs/zustand) for state
- `expo-camera`, `expo-image-picker`, `expo-secure-store`, `expo-notifications`

## Getting started

Requirements: [Node.js](https://nodejs.org/) 18+ and the Expo tooling.

```bash
# install dependencies
npm install

# start the dev server
npm start
```

Then run on a platform:

```bash
npm run ios       # iOS simulator
npm run android   # Android emulator
npm run web       # web browser
```

### Environment variables

CalPT talks to Supabase, so you need a project URL and anon key. Create a
`.env` file (and never commit it):

```
EXPO_PUBLIC_SUPABASE_URL=your-project-url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

## Project structure

```
app/          screens and routes (expo-router): auth, scan, tabs, paywall
components/   reusable UI components
constants/    colors, config and shared constants
lib/          Supabase client, database and helpers
store/        Zustand state stores
```

## Scripts

- `npm start` - start the Expo dev server
- `npm run ios` / `npm run android` / `npm run web` - run on a platform
- `npm run lint` - run ESLint
- `npm run typecheck` - run the TypeScript compiler with no emit

## Contributing

Contributions are welcome. Open an issue to discuss a change, or send a pull
request. Please run `npm run lint` and `npm run typecheck` before submitting.

## License

Released under the [MIT License](LICENSE).
