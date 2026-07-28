# fintrk-ui

A React Native component library built with Expo, showcased through Storybook. This project serves as a portfolio piece demonstrating reusable UI components, clean architecture, and modern React Native tooling.

## Overview

`fintrk-ui` is a collection of reusable, themeable UI components for React Native applications, developed and documented using [Storybook](https://storybook.js.org/) for React Native. The goal is to provide a consistent, well-tested component library that can be showcased independently of any specific app.

## Tech Stack

- **[Expo](https://expo.dev/)** – React Native framework and tooling
- **[Expo Router](https://docs.expo.dev/router/introduction/)** – file-based navigation with typed routes
- **[Storybook](https://storybook.js.org/)** – isolated component development and documentation
- **TypeScript** – static typing across the codebase
- **React Compiler** – enabled as an experimental optimization

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- Xcode (for iOS builds) and/or Android Studio (for Android builds)
- An iOS/Android device or simulator

### Installation

```bash
npm install
```

### Running the app

Build and run a development client on your device or simulator:

```bash
npm run ios       # builds and runs on iOS
npm run android   # builds and runs on Android
```

Once the development build is installed, start the Metro bundler for day-to-day development:

```bash
npm start
```

You can also run the project in a browser:

```bash
npm run web
```

## Project Structure