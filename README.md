# LAB-EYE

A React Native mobile app for scanning lab reports with your phone camera and getting plain-English interpretations of your biomarker results — powered by multimodal AI.

Built by **Olawhyte**.

> **Disclaimer:** LAB-EYE is for informational purposes only. It is not a medical device and is not a substitute for professional medical advice, diagnosis, or treatment. Always consult a licensed healthcare provider about your lab results.

---

## Features

- **Camera & gallery capture** — take a photo of a lab report or import an existing image
- **AI-powered extraction** — biomarkers, values, and reference ranges parsed from the image
- **Plain-English summaries** — overall status (good / watch / attention) and per-biomarker explanations
- **History** — every scan saved locally and browsable
- **Personal profile** — name, age, sex, state, contact info
- **Dark mode** — system-default with manual override (System / Light / Dark)
- **Offline detection** — friendly banners when there's no network
- **Privacy controls** — toggle data sharing, export your data as JSON, or wipe everything
- **Local storage** — all data persists on-device via AsyncStorage

## Screens

Home · Capture · Processing · Results · Biomarker Detail · History · Profile · Edit Profile · Privacy & Data · About · Help & Support · Settings

## Tech stack

- **React Native** (Expo SDK 54, React 19)
- **TypeScript**
- **React Navigation** — bottom tabs + native stack
- **Zustand** — state management with AsyncStorage persistence
- **Expo Image Picker** — camera and gallery access
- **Expo Image Manipulator** — image compression before upload
- **Expo File System / Sharing** — JSON data export
- **NetInfo** — network status detection
- **Jest + jest-expo** — unit and integration tests (39 tests across 8 suites)

## Architecture

```
src/
├── components/        # Shared UI (ErrorBoundary, etc.)
├── constants/         # Colors, typography, spacing, status config
├── context/           # ThemeProvider — dark mode handling
├── hooks/             # useNetworkStatus, useStoreHydration
├── navigation/        # Stack + tab configuration
├── screens/           # 12 screens
├── services/          # LabApiService interface + mock + real impls
├── store/             # Zustand stores (results, user, scan, preferences)
├── types/             # Shared TypeScript types
├── utils/             # Helpers (date formatting, image compression, etc.)
└── __tests__/         # Test suites
```

The app talks to AI through a swappable `LabApiService` interface (`src/services/api.ts`). Today there's a mock implementation for local development and a real one calling a multimodal LLM API. Swapping providers is a one-line change in `src/services/index.ts`.

## Getting started

### Prerequisites

- **Node.js** ≥ 20
- **npm** ≥ 10 (or yarn / pnpm)
- **Expo Go** app on your phone (iOS App Store / Google Play), or an iOS Simulator / Android Emulator
- An API key for the AI provider (see below)

### Setup

1. **Clone and install**
   ```bash
   git clone https://github.com/YOUR-USERNAME/lab-eye.git
   cd lab-eye
   npm install
   ```

2. **Configure your API key**

   Copy `.env.example` to `.env` and fill in your key:
   ```bash
   cp .env.example .env
   ```
   Then open `.env` and set the value. **Do not commit `.env`** — it's gitignored on purpose.

3. **Start the dev server**
   ```bash
   npm start
   ```
   Then press `i` for iOS simulator, `a` for Android emulator, or scan the QR code with the Expo Go app on your phone.

### Other commands

```bash
npm test              # run the test suite
npm run test:watch    # watch mode
npm run test:coverage # coverage report
npm run ios           # start and open iOS simulator
npm run android       # start and open Android emulator
```

## Configuration

The app reads its API key from `src/config.ts`. The current implementation expects you to drop your key into that file (or wire it through environment variables — see `.env.example`).

When you swap providers, the only file that needs to change is `src/services/index.ts` — it picks which implementation of `LabApiService` is used.

## Roadmap

- [x] App skeleton, navigation, design system
- [x] Data layer (Zustand stores, persistence)
- [x] Camera and image capture
- [x] Wire all screens to live data
- [x] Profile editing, privacy controls, dark mode
- [x] Error handling, offline detection, validation
- [x] Test suite (39 tests)
- [x] Image compression
- [x] Initial AI integration
- [ ] Switch AI provider to OpenRouter (free models)
- [ ] Ground reference ranges to printed values on report
- [ ] Inject user demographics into prompts for personalized interpretation
- [ ] Confidence flags for low-quality extractions
- [ ] Multi-page report capture
- [ ] Sentry crash reporting

## Contributing

This is a personal project, but issues and PRs are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) — © Olawhyte

## Acknowledgements

- Designed and built by **Olawhyte**
- Design inspired by Uber's mobile UI patterns
- Icons by [Ionicons](https://ionic.io/ionicons)
- Built with [Expo](https://expo.dev)
