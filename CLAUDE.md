# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

LNReader is a React Native application for Android that serves as a light novel reader, similar to Tachiyomi. It's built with TypeScript and uses Expo for various native functionalities.

## Development Commands

### Essential Commands
- `npm start` - Start Metro bundler for development
- `npm run android` - Run app on connected Android device/emulator (must run after `npm start`)
- `npm run buildRelease` - Build production APK (output: `android/app/build/outputs/apk/release/`)
- `npm run lint` - Run ESLint on source code
- `npm run type-check` - Run TypeScript compiler without emitting files
- `npm run prettier` - Format code with Prettier

### Environment & Build Commands
- `npm run prestart` - Sets up debug environment variables (runs automatically before `npm run android`)
- `npm run rebuild` - Full clean rebuild (removes node_modules, Android build dirs, clears Metro cache)

### Prerequisites
- Node.js >= 20
- Java SDK >= 17
- Android SDK
- ADB (for device connection)

## Architecture

### Directory Structure
- `src/api/` - External API integrations (Google Drive, remote services)
- `src/components/` - Reusable UI components
- `src/database/` - SQLite database layer with tables and queries
- `src/hooks/` - Custom React hooks for state and logic
- `src/navigators/` - React Navigation stack and tab navigators
- `src/plugins/` - Plugin system for novel sources
- `src/screens/` - Screen components organized by feature
- `src/services/` - Background services (backup, download, epub, updates, etc.)
- `src/theme/` - Theme system and UI styling
- `src/utils/` - Utility functions and helpers
- `specs/` - React Native TurboModule specifications for native bridge

### Key Technologies
- **React Native 0.79** with **React 19**
- **Expo SDK 53** for native modules (file system, SQLite, notifications, etc.)
- **React Navigation 7** for navigation
- **React Native Paper** for Material Design components
- **SQLite** (via expo-sqlite) for local data storage
- **MMKV** for key-value storage and settings
- **React Native Reanimated** for animations
- **Cheerio** for HTML parsing (novel content extraction)

### Path Aliases (tsconfig.json)
The project uses extensive path aliases:
- `@components/*` → `src/components/*`
- `@database/*` → `src/database/*`
- `@hooks/*` → `src/hooks/*`
- `@screens/*` → `src/screens/*`
- `@services/*` → `src/services/*`
- `@theme/*` → `src/theme/*`
- `@utils/*` → `src/utils/*`
- `@plugins/*` → `src/plugins/*`
- `@navigators/*` → `src/navigators/*`
- `@api/*` → `src/api/*`

### Database Architecture
- Uses expo-sqlite for local data persistence
- Key tables: novels, chapters, categories, repositories
- Database initialization handled in `src/database/db.ts`
- Structured queries in `src/database/queries/`
- Table schemas in `src/database/tables/`

### Navigation Structure
- Main navigation starts in `src/navigators/Main.tsx`
- Bottom tab navigation via `BottomNavigator.tsx`
- Modal stacks for different app sections (More, Reader, etc.)
- Handles onboarding flow and app state management

### Plugin System
- Novel sources are implemented as plugins
- Plugin management in `src/plugins/`
- Allows adding new novel sources without core app changes

### Services Layer
- Background services for core functionality
- Download management, backup/restore, EPUB creation
- Update checking and library synchronization
- Tracker integrations (MAL, AniList)

## Development Notes

### Code Style
- TypeScript with strict typing
- ESLint configuration based on React Native standards  
- Prettier for code formatting
- Husky + lint-staged for pre-commit hooks

### Testing & Linting
Always run these commands before committing:
```bash
npm run lint
npm run type-check
```

### Android Development
- Requires physical device or emulator connected via ADB
- Use `adb devices` to verify connection
- Development builds use debug suffix for package ID
- Release builds require signing configuration

### State Management
- Custom hooks for persisted state (`useAppSettings`, `usePlugins`, `useTheme`)
- MMKV for settings and preferences
- Context providers for library and update management
- SQLite for novel/chapter data persistence