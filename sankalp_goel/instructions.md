# 8 Ball Pool: Online Gaming Website

**Category:** Web Development

---

## Context

This project is a browser-based online gaming website built around the classic **8 Ball Pool** experience. It is being built for "CueNova Studios", a small indie gaming portal that wants a marketing-ready destination where casual players can register, view their stats, climb a leaderboard, and drop into a game room in a single click. The audience is everyday mobile and desktop players aged 16–40 who play in short sessions during breaks, so the site must feel fast, friendly, and instantly familiar, like the lobby of a dedicated 8 Ball Pool app rather than a corporate landing page.

This milestone covers the **website shell that hosts and presents the 8 Ball Pool experience**: the homepage and lobby, registration and login, the game room, the leaderboard, and the player profile. It is **NOT** a build of the pool physics engine or the actual ball-simulation gameplay; the playable table is treated as an embedded module (placeholder / iframe panel). The deployment target is the modern web browser (desktop + mobile responsive), served as a static front-end with no backend.

---

## Project Information

| Field | Details |
|---|---|
| Category | Web Development |
| Project Type | Online Gaming Website (Front-end portal for 8 Ball Pool) |
| Client / Brand | CueNova Studios |
| Platform / Medium | Web, browser-based, responsive |
| Deliverable Type | Source code (HTML / CSS / JS or JSX) + `/data` JSON + built `dist/` + README |
| Primary Goal | Deliver a fast, responsive 8 Ball Pool portal with lobby, registration/login, game room, leaderboard, and player profile. |

---

## Main Goal

Build a complete, responsive web application that serves as the front-facing home for an online 8 Ball Pool game. The site must let a visitor land on a themed lobby, register or log in against mock data, view a populated leaderboard, open a player profile with stats, and enter a game room, all driven by static/mock data, with no real backend. The deliverable is a production-ready front-end consisting of these five core screen areas:

1. **Homepage / Lobby**: navigation, hero, three game-mode cards, online-player count, top-players strip.
2. **Registration & Login**: two validated forms working against mock data.
3. **Game Room**: an embed / iframe-ready table container, scoreboard, and in-room controls.
4. **Leaderboard**: sortable ranking of the top 50 players.
5. **Player Profile**: avatar, stats, win/loss record, recent matches.

A sixth requirement, responsive behavior down to 320 px, applies across all screens.

---

## About CueNova Studios
*(Client-facing context.)*

CueNova Studios is a 4-person indie studio (founded 2024) that publishes lightweight, casual browser games. They currently have a basic logo and a single brand green, but **no defined color palette, no typography system, and no component library**. This project will establish the visual language for the 8 Ball Pool product line and serve as the reference build for future titles.

**Brand tone:** competitive, sleek, energetic, casual
**Brand line / tagline:** `Rack 'Em Up.`

---

## Requirements

The freelancer will build a responsive, multi-screen 8 Ball Pool gaming portal using static mock data, covering the homepage/lobby, registration and login, the game room, the leaderboard, and the player profile.

### Core Functionality

1. The app must run entirely in the browser with **no backend**; all dynamic content is sourced from static JSON files in `/data`.
2. Client-side routing must support these routes: `/` (homepage/lobby), `/register`, `/login`, `/game` (game room), `/leaderboard`, `/profile`, and `/profile/:id`.
3. A persistent top navigation bar 72 px high must appear on every screen, fixed on scroll, showing the logo, the nav links Lobby, Leaderboard, and Profile, a live "Players Online" counter, and the Login and Sign Up buttons.
4. The "Players Online" counter must read a value from mock data and animate a count-up from 0 to that value over 1200 ms on first load.
5. Mock session state (logged-in user) must persist across route changes within a session using in-memory state or `localStorage`.
6. All interactive elements must have a visible `:hover` and `:focus-visible` state and be operable by keyboard.

### Homepage / Lobby

- A hero band 480 px high on desktop and 360 px on mobile, carrying the H1 title (with the tagline `Rack 'Em Up.`) and a primary **"Play Now"** button sized `220 × 56 px`.
- A row of **3 game-mode cards** (*Ranked 1v1*, *Casual*, and *Practice*), each `320 × 200 px` on desktop, full-width stacked on mobile, each with an icon, a title, a one-line description, and a mock estimated wait time.
- A "Top Players" strip showing the top 5 leaderboard entries as compact cards, linking to the full leaderboard.

### Registration & Login

- Two views, **Register** and **Login**, reached at `/register` and `/login`.
- The Register form validates Username of 3 to 20 characters using letters, numbers, and underscore; Email against an RFC 5322 pattern; Password of at least 8 characters with at least one letter and one number; and a Confirm Password that must match.
- The Login form validates an email or username and a password.
- Validation runs on blur and on submit, and each invalid field shows an inline message in Pool Red `#E23B3B` directly below the field.
- A successful mock submit stores the user in client state and redirects to `/profile`.
- The form container is `420 px` wide on desktop and full width minus `32 px` gutters on mobile, with `48 px` input height.
- No real authentication, password hashing, or server call is used.

### Game Room

- The route `/game` presents a central table container sized `960 × 540 px` (16:9) on desktop that is **embed / iframe-ready**, accepting the game module via an `<iframe>` or a mounted `<div>` without breaking layout, and scaling to `100%` width on mobile while preserving the ratio.
- Until the module is supplied, the container shows a styled placeholder labeled **"Game Module Loads Here"**.
- A scoreboard above the table shows both players' avatars, names, and assigned ball groups (Solids / Stripes), with the active turn highlighted in Felt Green `#2E7D32`.
- In-room controls below the table: a working **"Forfeit"** button, a working **"Rematch"** button, and a non-functional aim/power placeholder bar.
- A turn-timer ring counts down from `30 s` as a visual demonstration only.

### Leaderboard

- The route `/leaderboard` presents a table of the **top 50 players**, read from `leaderboard.json`, with columns: Rank, Avatar, Player Name, Wins, Losses, Win Rate %, and Coins.
- Client-side sorting on **Wins** and **Rank** (toggle ascending/descending; show a sort-direction indicator).
- The top 3 ranks must be visually distinguished with gold / silver / bronze badges.
- Row height is `56 px`; on viewports below `480 px` the table scrolls horizontally inside its container with no page-level horizontal scroll.

### Player Profile

- The routes `/profile` and `/profile/:id` read `user.json` and `matches.json`.
- Header with circular avatar `128 × 128 px`, display name, level badge, and country label.
- A stats grid showing: Total Matches, Wins, Losses, Win Rate %, Current Streak, and Coins.
- A win/loss record shown as a horizontal bar (Wins in Felt Green `#2E7D32`, Losses in Pool Red `#E23B3B`) with numeric labels.
- A "Recent Matches" list of the last 10 results (Win/Loss tag, opponent name, mode, date).

### Responsive Design

- Fully responsive from `320 px` to `1920 px` with **no horizontal page scroll at any width ≥ 320 px**.
- Breakpoints: Mobile `≤ 480 px`, Tablet `481–1024 px`, Desktop `≥ 1025 px`.
- All mobile tap targets are at least `44 × 44 px`, and navigation collapses to a hamburger menu at `≤ 768 px`.

> **Rule for this section:** Every requirement must be testable. Replace fuzzy words with concrete values (pixel sizes, hex codes, counts, durations, file formats).

---

## Visual & Technical Specs

### Dimensions / Sizing

- **Design canvas (desktop):** `1440 px` wide reference; content max-width `1200 px`, centered.
- **Responsive breakpoints:** Mobile `≤ 480 px`, Tablet `481–1024 px`, Desktop `≥ 1025 px`.
- **Minimum supported width:** `320 px` (no horizontal scroll at any width ≥ 320 px).
- **Game table area:** `960 × 540 px` (16:9) desktop; scales to `100%` width with preserved aspect ratio on mobile.
- **Spacing system:** 8 px base unit (all paddings/margins are multiples of 8: 8, 16, 24, 32, 48, 64).
- **Border radius:** Cards `16 px`, buttons `12 px`, badges/chips `999 px` (pill).
- **Color mode:** sRGB.

### Typography

| Usage | Font | Notes |
|---|---|---|
| Headings | **Rajdhani** SemiBold (600) / Bold (700) | H1 `48 px`, H2 `32 px`, H3 `24 px`; line-height 1.2 |
| Body | **Inter** Regular (400) / Medium (500) | Body `16 px`, small `14 px`; line-height 1.5 |
| Numerals / Stats | **Inter** SemiBold (600), tabular figures | Use `font-variant-numeric: tabular-nums` for tables |

**Font loading.** Fonts load through Google Fonts or self-hosted `woff2`. Script, handwriting, and decorative display fonts are not allowed, and system-default fonts must not be the primary face.



### Colors

| Purpose | Color name | Hex |
|---|---|---|
| Primary base / Background | Deep Black | `#0D0D0D` |
| Accent / Active / Positive | Felt Green | `#2E7D32` |
| Primary text / Highlight | Chalk White | `#F5F5F5` |
| Primary CTA buttons | Golden Yellow | `#F5A623` |
| Background panels / Cards | Dark Charcoal | `#1A1A2E` |
| Errors / Negative | Pool Red | `#E23B3B` |

**Color rules:**
1. The dark theme (`#0D0D0D` background) is the single shipped theme; no light-mode toggle is required.
2. Golden Yellow (`#F5A623`) is reserved for the primary CTA on a screen. Do not use it for body text or large fills.
3. Maintain a minimum text contrast ratio of **4.5:1** against the background (WCAG AA).
4. Gradients are permitted only on the homepage hero and the rank badges; all other surfaces use flat fills.
5. All colors are written as six-digit uppercase hex in sRGB.

---

## Technical Requirements

- **Markup / Styling:** HTML5 and CSS3.
- **Scripting:** Vanilla JavaScript (ES2020+) **or** React.js 18.
- **Platform / Target:** Web, mobile responsive ≥ 320 px.
- **Backend:** None; static mock data via JSON files.
- **State / Persistence:** In-memory state or `localStorage` only (mock session).
- **Build output:** Static files deployable to any static host (Netlify, Vercel, GitHub Pages) with no server.
- **Animation:** 60 FPS for all transitions.
- **Browser support:** Latest versions of Chrome, Firefox, Edge, and Safari (desktop + mobile).
- **Code quality:** Commented, organized by feature; no unused files; passes the production build with no errors.

### Allowed Tech Stack
1. Plain HTML5 + CSS3 + vanilla JavaScript (ES modules).
2. React.js 18 (with a build tool such as Vite and a client-side router).
3. Free, open-source UI/icon and animation libraries (e.g., Heroicons, Lucide, Phosphor Icons, Framer Motion).

### Not Allowed
- Any backend server, REST/GraphQL API, or database.
- Real authentication, password hashing, or persistence beyond mock state and `localStorage`.
- Real-money transactions, payments, or real multiplayer / matchmaking servers / websockets.
- Paid plugins, paid component libraries, or licensed premium themes.
- jQuery or any deprecated framework.

### Mock Data Files

The following static JSON files must be created inside a `/data` folder at the project root. File names and object structures are fixed.

- **`leaderboard.json`**: an array of exactly **50** player objects, each with the fields: `id` (integer), `rank` (integer), `name` (string), `avatar` (string, URL or relative path), `wins` (integer), `losses` (integer), `winRate` (number, percentage to one decimal place), `coins` (integer).
- **`user.json`**: a single player profile object with the fields: `id`, `name`, `avatar`, `level` (integer), `country` (string), `totalMatches`, `wins`, `losses`, `winRate`, `currentStreak` (integer), `coins`.
- **`matches.json`**: an array of exactly **10** recent match result objects, each with the fields: `result` (Win or Loss), `opponent` (string), `mode` (Ranked 1v1, Casual, or Practice), and `date` (ISO 8601 string).

No other data source, network API call, or backend is permitted.

---

## Design Direction

The look is a dark gaming aesthetic influenced by the green felt of a pool table. The site ships in a single dark theme.

**Do:**
- Lean into a dark "pool hall at night" aesthetic with felt-green accents and the golden-yellow CTA.
- Use generous spacing on the 8 px grid, rounded cards, and subtle elevation.
- Use smooth micro-interactions (hover lifts, count-up numbers, sort/active-turn states).
- Keep the layout grid-based and consistent across screens.

**Do not:**
- Use stock corporate-blue SaaS styling or a plain white background.
- Add casino-style flashing, autoplay audio, or aggressive animation.
- Use skeuomorphic wood textures or photoreal 3D renders for UI chrome.
- Introduce colors outside the approved palette.

**Icons.** Use a free open-source icon set: Heroicons, Lucide, or Phosphor Icons. Required icons are: Home, Trophy, User, Menu (hamburger), Close, Arrow Up, Arrow Down, Clock, Coin, Flag (forfeit), and Refresh (rematch). All icons are `24 × 24 px`, stroke style, Chalk White `#F5F5F5` as the default colour, and Felt Green `#2E7D32` for active states.

---

## Reference Materials

The client provides one read-only input for this work.

| Asset | File |
|---|---|
| Reference mockup | `reference_image.png` |

`reference_image.png` is a lossless PNG in sRGB, `864 px` wide, showing a composed mockup of four screens (Homepage, Game Room, Leaderboard, and Player Profile) with the applied palette, typography, and layout.

**How to use this reference:** Build to match it. No separate asset file is supplied; the full palette, typography, icon set, spacing, border-radius rules, and component sizing are all defined in this document. Where the reference image and this document disagree, this document governs. Source avatars and any other placeholder imagery from free, license-clear sets.

---

## Deliverables

The freelancer builds the website and submits the items below. The reference image is a provided input, not a deliverable.

| # | Item | Format | Notes |
|---|---|---|---|
| 1 | HTML pages or SPA entry | `.html` | Valid HTML5 markup for all five screen areas; no hardcoded data that belongs in the JSON files |
| 2 | Stylesheets | `.css` | All styling per the Visual & Technical Specs and Design Direction |
| 3 | Script source | `.js` / `.jsx` | Vanilla JavaScript or React 18 logic: routing, validation, sorting, count-up, game-room controls; React components in PascalCase |
| 4 | `data/leaderboard.json` | `.json` | 50 player objects per the schema above |
| 5 | `data/user.json` | `.json` | One player profile object per the schema above |
| 6 | `data/matches.json` | `.json` | 10 recent match objects per the schema above |
| 7 | Production build | `dist/` | Runnable static build that opens and works from any static host with no server |
| 8 | README.md | `.md` | Dependency install, local run, production build, folder structure, mock-data location, and how to mount the external game module into the game-room container |

### File Naming Convention

- The project is delivered inside one folder named in **first_last** format, shown here as the placeholder `[your_name]` (e.g., `jane_doe`).
- Data files are named exactly `leaderboard.json`, `user.json`, and `matches.json`, inside `/data`.
- Source files use lowercase kebab-case for plain files; React component files use `PascalCase`.
- No spaces; UTF-8 encoding for all text and source files.
- Images use PNG for raster UI, SVG for icons, and JPG at 85% quality or higher for photographic content only.

### Folder Structure

```
[your_name]/
  src/
    components/
    pages/
    (App entry, e.g., index.html / main.js / App.jsx)
  data/
    leaderboard.json
    user.json
    matches.json
  dist/
  README.md
```

---

## Scope Boundaries

### DO
- Build the five complete, responsive screen areas described above.
- Use static JSON mock data to populate all dynamic content.
- Implement client-side routing, form validation, leaderboard sorting, the count-up animation, and the game-room controls.
- Embed the game area as a styled placeholder panel that is iframe-ready.
- Use only free, open-source libraries and assets.

### DO NOT
- Build the actual 8 Ball Pool physics, ball simulation, or playable gameplay (it is mounted externally).
- Implement a backend, database, REST/GraphQL API, or server-side rendering.
- Implement real authentication, password hashing, or persistence beyond mock state and `localStorage`.
- Implement real multiplayer, matchmaking servers, or websockets.
- Add payments, coin purchases, or ads.
- Add a light-mode theme or any screen not listed in this document.

---

## Tool Requirements

- **Required tools:** A modern code editor (VS Code recommended); Node.js 18+ and npm if React.js is used.
- **Acceptable alternatives:** Yarn or pnpm in place of npm; any editor.
- **Forbidden:** Paid component libraries, premium UI kits, AI website builders that emit uneditable output, and no-code page builders.

---

## Acceptance Checklist

1. [ ] All routes (`/`, `/register`, `/login`, `/game`, `/leaderboard`, `/profile`, `/profile/:id`) render and are reachable from the nav.
2. [ ] The site is fully responsive with no horizontal page scroll from `320 px` to `1920 px`, and nav collapses to a hamburger at `≤ 768 px`.
3. [ ] The homepage shows the hero, the Players Online count-up, the 3 game-mode cards, and the top-5 players strip.
4. [ ] The registration form enforces the username, email, password, and confirm-password rules and blocks submit on any invalid field.
5. [ ] The login form validates inputs and, on a successful mock submit, redirects to the profile page.
6. [ ] The game room exposes an embed/iframe-ready `960 × 540 px` (16:9) container that scales to full width on mobile without breaking layout.
7. [ ] The game room shows the scoreboard with the active-turn highlight and working Forfeit and Rematch buttons.
8. [ ] The leaderboard reads `leaderboard.json`, lists the top 50 players, and sorts correctly by Wins and by Rank with a visible sort-direction indicator.
9. [ ] The top 3 leaderboard ranks show gold/silver/bronze badges.
10. [ ] The player profile reads `user.json` and `matches.json` and shows the `128 px` avatar, the stats grid, the win/loss bar, and the last 10 matches.
11. [ ] The three JSON files exist in `/data` with the exact names and field structures.
12. [ ] The palette (`#0D0D0D`, `#2E7D32`, `#F5F5F5`, `#F5A623`, `#1A1A2E`, `#E23B3B`) and fonts (Rajdhani headings, Inter body) are applied as specified.
13. [ ] Body text contrast is ≥ `4.5:1` and all interactive elements have visible keyboard focus states.
14. [ ] All dynamic content loads from the JSON files, with no backend, database, or network API call.
15. [ ] The site loads with no console errors or warnings in all four supported browsers.

---

## Evaluation Criteria

The project will be evaluated against the following points:

- **Completeness:** All five screen areas present and functional with mock data.
- **Responsiveness:** Layout adapts across mobile, tablet, and desktop breakpoints with no horizontal scroll.
- **Visual fidelity:** Adherence to the palette, typography, spacing system, and dark theme.
- **Interaction quality:** Smooth, intentional transitions (count-up, validation, sorting, active-turn).
- **Accessibility:** Keyboard operability and AA contrast compliance.
- **Code quality:** Readable, componentized, commented code with folder organization by feature and a passing build.

---

## Developer's Choices

| Decision | Accepted Options |
|---|---|
| Stack | Vanilla HTML/CSS/JS or React.js 18 |
| Styling approach | CSS Modules, plain CSS, or a free utility framework (Tailwind) |
| Animation library | Framer Motion, CSS transitions, or none |
| Icon set | Heroicons, Lucide, or Phosphor Icons |
| Avatar source | Any free, license-clear placeholder set |
| Mock data volume | Anything meeting the stated minimums (50 leaderboard entries, 10 recent matches) |

---

## Final Goal

Success looks like a visitor opening the live URL on either a phone or a laptop and immediately understanding they have arrived at a dedicated 8 Ball Pool destination: they land on a sleek dark lobby, register or log in, inspect a competitive 50-player leaderboard, review a rich player profile, and enter a game room with the table area ready to host the embedded game, all feeling fast, responsive, and cohesive. The end result is a marketing-ready, deployable front-end that convincingly presents the 8 Ball Pool experience and establishes CueNova Studios' visual language, without requiring a single line of backend code to run.
