# CLAUDE.md — WITHAHN Korean Word Game

## Project Overview

**WITHAHN** is a single-page, browser-based Korean vocabulary game for children. It is a self-contained `index.html` with no build step, no package manager, and no external backend. Everything runs in the browser.

## Repository Structure

```
WITHAHN/
├── index.html   # Entire application (HTML + CSS + JS, all-in-one)
└── CLAUDE.md    # This file
```

## Architecture

The app is a **vanilla JS SPA** embedded in a single HTML file:

| Layer | Description |
|-------|-------------|
| **CSS** | Embedded `<style>` block — custom properties, keyframe animations, responsive grid layout |
| **HTML** | Static shell with `id`-anchored elements that JS mutates |
| **JS** | Inline `<script>` block — pure vanilla JS, no frameworks |

### Key JS Sections (in order)

1. **`wordData`** — Master word database: 6 categories (`animals`, `food`, `colors`, `numbers`, `family`, `greetings`), each with an array of word objects.
2. **`state`** — Flat object holding game state (`questions`, `currentIndex`, `score`, `streak`, `answered`, `totalQuestions`).
3. **`init()`** — Builds the category-select screen from `wordData` on page load.
4. **`startGame(categoryKey)`** — Picks and shuffles up to 10 questions from the chosen category (or all).
5. **`renderQuestion()`** — Renders the current question card (emoji, hint, choices).
6. **`generateChoices(correctWord)`** — Returns 1 correct + 3 random wrong answers, shuffled.
7. **`checkAnswer(btn, selected, correct)`** — Validates answer, updates score/streak, triggers feedback and sound.
8. **`nextQuestion()`** — Advances index or calls `showResult()`.
9. **`showResult()`** — Shows final score screen with star rating.
10. **`playSound(type)`** — Web Audio API tones for correct/wrong feedback.
11. **`spawnConfetti(count)`** — CSS-animated confetti on high streaks and good scores.

## Word Data Format

Each word entry follows this shape:

```js
{
  korean: '강아지',          // Korean word (displayed as answer option)
  romanization: 'gang-a-ji', // Pronunciation guide shown under each option
  emoji: '🐶',              // Visual hint shown as large emoji
  hint: 'Dog',              // English meaning shown as text hint
  // category is injected at runtime when pulling from wordData
}
```

## Game Rules

- **10 questions** per round (configurable via `state.totalQuestions`)
- **4 multiple-choice options** per question (1 correct, 3 random from full word pool)
- **+10 points** per correct answer
- **+5 bonus points** if on a streak of 3 or more
- Streak resets on any wrong answer
- Star rating: ≥90% → 3 stars, ≥70% → 2 stars, ≥50% → 1 star

## Development Conventions

### Editing the Word Database
- Add new words directly to the `wordData` object.
- Each category needs: `name` (Korean display name), `emoji` (category icon), `words` (array of word objects).
- New words appear automatically in category selection and the "all" pool.

### Styling
- All styles are in the single `<style>` block. No external CSS.
- Color palette: purple gradient (`#667eea` → `#764ba2`) for background; `#10b981` (emerald) for correct; `#ef4444` (red) for wrong.
- Animations use `@keyframes` — `pop`, `shake`, `bounce`, `confettiFall`.
- Mobile-first: default single-column grid; `md:grid-cols-2` for wider screens (relies on inline Tailwind-compatible class names — but **Tailwind CDN is NOT included** in the current build; all responsive classes must be replicated in custom CSS if needed).

> **Note:** The current build does NOT use Tailwind. All styles are hand-written. Do not add the Tailwind CDN without auditing for conflicts.

### No Build Step
- There is no `npm`, `vite`, `webpack`, or any bundler.
- To test: open `index.html` directly in a browser, or serve with `python3 -m http.server`.

### Accessing DOM
- The app uses `document.getElementById` exclusively — no query selectors on class names for state-bearing elements.
- Game screen switching is done by toggling `.hidden` class and `.visible` class, and `style.display`.

## Branching & Deployment

- **Primary branch for AI development:** `claude/korean-word-game-kids-HEJqD`
- **Main branch:** `master` / `main`
- The app is purely static — any static host (GitHub Pages, Netlify, Vercel) can serve it directly.

## Common Tasks

| Task | How |
|------|-----|
| Add a new word | Append to the relevant `wordData[category].words` array in `index.html` |
| Add a new category | Add a new key to `wordData` with `{ name, emoji, words: [...] }` |
| Change questions per round | Edit `state.totalQuestions` (default: `10`) |
| Change scoring | Edit `checkAnswer()` — `+10` base, `+5` streak bonus |
| Adjust star thresholds | Edit the `pct` comparisons in `showResult()` |
