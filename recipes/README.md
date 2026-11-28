# Recipes

Live at https://gmpadmavakya.github.io/recipes/

All recipes live in `recipes.json`. Add a recipe by appending an object:

- `slug`, `title`, `tagline`, `servings` (default yield), `servingLabel` (e.g. "pav"), `time`, `tags`, `notes`
- `ingredients`: `{ id, name, short, qty, unit, density }`
  - `unit`: `g` or `ml` (converted for US), `pc` for counts, or any text unit (tsp, pinch) shown as written
  - `density` (g per ml) lets grams show as cups/tbsp/tsp in US mode
- `steps`: `{ title, text, timer }` (timer in seconds). Inline tokens in `text`:
  - `{i:id}` scaled ingredient amount + short name
  - `{n:12}` scaled count, `{w:65}` fixed weight, `{v:240}` fixed volume, `{t:180}` oven temp in °C
