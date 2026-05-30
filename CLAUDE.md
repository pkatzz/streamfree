# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

StreamFree is a single-page application that helps users find which streaming platforms offer movies and TV shows for free. It is a zero-dependency, no-build-step frontend app: everything lives in `index.html` (HTML + embedded CSS + embedded JavaScript).

## Running the App

Open `index.html` directly in a browser — there is no server, build step, or package manager required.

```bash
# Quick local server if needed
python3 -m http.server 8080
# then visit http://localhost:8080
```

There are no lint, test, or build commands — none are configured.

## Architecture

**Single file:** All application code is in `index.html` (~692 lines), structured in three embedded sections:

1. **CSS (lines 1–445):** Design system using CSS custom properties. Key tokens:
   - `--accent: #00e5a0` (green — free with ads)
   - `--accent-secondary: #ff6b35` (orange — rent/buy)
   - Subscription badges use `#5555aa`
   - Fonts: Bebas Neue (headings) via Google Fonts, DM Sans (body)

2. **HTML (lines 447–493):** Search input, filter pills (All / Free Only / Movies / TV Shows), popular-search chips, results grid, footer.

3. **JavaScript (lines 495–690):**
   - `MOCK_DB` — hardcoded array of title objects, each with `title`, `type` (`movie`|`tv`), and `platforms` array
   - Each platform entry has `name`, `type` (`free`|`subscription`|`rent`), and `note`
   - `searchTitles()` — filters `MOCK_DB` against current query + active filter pill; simulates 900 ms API latency
   - `renderResults()` — builds card DOM from results; applies staggered fade-in animations
   - Filter pill state is tracked via `.active` class on `<button>` elements

**`index.html.save`** is a stale backup from the "added platform selector" commit — it can be ignored or deleted.

## Environment & Future API Integration

`.env` contains a `RAPIDAPI_KEY` for a real streaming-availability API (not yet wired up). The intended integration is the "Streaming Availability by Movieofthenight" RapidAPI endpoint to replace `MOCK_DB` with live data. The `.env` file is **not** read by the current frontend code.

## Key Conventions

- **No framework:** Keep the codebase as vanilla JS/HTML/CSS unless a deliberate decision is made to introduce a build tool.
- **Platform availability types** must be one of `free`, `subscription`, or `rent` — the badge rendering and "Free Only" filter depend on this exact string.
- **Filter pills** use a single `.active` class toggled among sibling `<button>` elements; the JS reads `document.querySelector('.filter-btn.active').dataset.filter` to determine the current filter.
- Simulated latency (900 ms `setTimeout`) exists to mimic a real API call — remove or replace it when real API calls are added.
