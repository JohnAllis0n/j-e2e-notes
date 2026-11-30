# j-e2e-notes

A sticky-note board in the browser, built with React, TypeScript, Vite and Material UI. You can drag notes around, resize them, colour them, label them, pin them and attach images. All data stays in your browser's `localStorage`.

## Features

- **Draggable, resizable notes** on a free-form board (via `react-rnd` / `re-resizable`)
- **Note editing:** title, content and an optional attached image
- **Custom colours** for each note, with a colour picker (`react-colorful`)
- **Labels:** create labels, then tag notes with them
- **Pin** important notes
- **Archive and delete** notes, each with its own view (`/archived`, `/deleted`)
- **User profile:** username, avatar, notification settings, archive retention period and a light/dark mode toggle
- **Bulk actions:** delete all notes or all labels from the profile page
- **Toast notifications** you can turn off and set a display time for
- **Cloudflare Turnstile** bot check on the login page

## Tech stack

| Area      | Library                                        |
| --------- | ---------------------------------------------- |
| UI        | React 19, MUI 9, Emotion                       |
| Routing   | React Router 7                                 |
| Build     | Vite 8, TypeScript                             |
| State     | `usehooks-ts` (`useLocalStorage`)              |
| Testing   | Jest, React Testing Library                    |

## Getting started

### Prerequisites

- Node.js (a current LTS release)
- npm

### Install

```bash
git clone https://github.com/JohnAllis0n/j-e2e-notes.git
cd j-e2e-notes
npm install
```

### Environment variables

The login page needs a Cloudflare Turnstile site key. Create a `.env` file in the project root:

```env
VITE_TURNSTILE_SITE_KEY=your-turnstile-site-key
```

For local development you can use one of Cloudflare's [test site keys](https://developers.cloudflare.com/turnstile/troubleshooting/testing/), such as `1x00000000000000000000AA`.

### Scripts

| Command           | Description                            |
| ----------------- | -------------------------------------- |
| `npm run dev`     | Start the Vite dev server              |
| `npm run build`   | Build for production into `dist/`      |
| `npm run preview` | Serve the production build locally     |
| `npm test`        | Run the Jest test suite                |

## Project structure

```
src/
├── components/   Reusable UI (DraggableNote, modals, notifications, menus)
├── pages/        Route-level views (Login, NotesBoard, UserProfile, Archived/Deleted, Error)
├── interfaces/   TypeScript models (Note, User, Label, Colour, Options, …)
├── props/        Prop type definitions for components and pages
├── enums/        Shared enums
├── helpers/      Utilities (random colour, theme provider, possessive formatting)
└── tests/        Jest tests
```

### Routes

| Path        | View                         |
| ----------- | ---------------------------- |
| `/`         | Login                        |
| `/notes`    | Notes board (auth required)  |
| `/profile`  | User profile (auth required) |
| `/archived` | Archived notes               |
| `/deleted`  | Deleted notes                |
| `*`         | Error page                   |

## Data storage

There is no backend. The user profile, notes, labels and settings are saved to `localStorage` under the `user` key. If you clear your browser storage, or reach the error page (which calls `localStorage.clear()`), all notes are removed.

## CI

- **Jest:** runs the test suite on every push (`.github/workflows/jest.yml`)
- **CodeQL:** static security analysis (`.github/workflows/codeql.yml`)
- **Dependabot:** automated dependency updates

## License

[MIT](LICENSE) © 2023 John Allison
