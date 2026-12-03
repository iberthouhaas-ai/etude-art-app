# Étude: a Duolingo-style app for learning to read paintings

A prototype that builds a personalized learning path about art: what the elements in a painting symbolize, plus the artists and movements behind them.

## Run it
It's one static file with no build step. Open `index.html` in a browser, or serve the folder (`python3 -m http.server`). Progress is saved in `localStorage` under the key `etude-v2`.

## Where things are in index.html
Everything lives in one file, in sections marked with `/* ---------- name ---------- */` comments:
- **painting engine**: `SC` holds procedural "impressionist" scenes (lilies, sunrise, sea, garden, vanitas, arnolfini, stars, annunciation). `paint()` lays down the shapes, then covers them in brush strokes. Hotspots for tap questions are in `HS` (as fractions of the canvas); they must match the drawn objects.
- **sources**: `SRC` maps short keys to `[label, url]`.
- **concepts**: `C` holds each concept with `n` (name), `src` (source keys) and `q` (up to 3 questions, one per tier). Question helpers: `mc` (first option is correct), `tf`, `tap`, `mt` (match pairs).
- `UNITS`, `MOV` (movements), `ART` (artists), `WORKS`.
- **state / views / sheets / onboarding / lessons / events**: the app logic.

## Content rules (important)
1. **Use only official sources.** Every fact must come from an official museum or institution page (e.g. National Gallery, MoMA, the Met, Tate, Musée d'Orsay, Marmottan, Orangerie, Fondation Monet, Mauritshuis, Prado, Van Gogh Museum, SMK, NGA). Add the URL to `SRC` and reference it in the concept's `src`. If no official source supports a claim, leave it out.
2. **Never re-teach a mastered concept.** Mastery is stored in `S.m[conceptId]` as the highest tier answered correctly (0–3).
   - A lesson for tier `t` includes only concepts where `lv(id) < t`.
   - Each concept's next question is always one tier deeper.
   - Concepts can be shared across units (e.g. `first-exh`). Once mastered in one unit, they are skipped in the others.
   - A wrong answer is retried once at the end of the lesson. Until it's answered correctly, the concept stays unmastered.
3. Tiers go Foundations, then Go deeper, then Expert. A deeper tier must add new knowledge, not rephrase the previous question.

## Personalization
In onboarding, the user picks paintings (`PICKS`), and each pick carries tags. The picks build a taste profile that orders `UNITS` and ranks `WORKS`. The user's level (`new` / `some` / `deep`) changes the number of answer options.

## Design
Elegant, minimalist branding inspired by impressionism: a warm stone background, charcoal ink, and Monet pastels (lavender, ice blue, blush, sage). Type is Cormorant Garamond in light, widely spaced capitals for display, with Jost for body text. Keep light and dark themes working, and test at 400px width.

## Ideas for next steps
- Replace the procedural paintings with public-domain open-access images (Met, Rijksmuseum, SMK, NGA open access). The hotspots would need re-mapping.
- Move content into JSON files and add a script that checks every concept has a source.
- Spaced review of mastered concepts at the *next* tier only (never re-asking the same tier).
- Backend accounts so progress syncs across devices.
