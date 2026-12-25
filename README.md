# Nourish

A personal, responsive weekly meal planner with a soft pastel visual style.

## MVP features

- Weekly meal board for breakfast, lunch, snack and dinner
- Drag a recipe onto a day/meal slot, or use the add controls
- Personal recipe library: add, edit, search and delete
- Shopping list generated from ingredients in the selected week
- Mark shopping items as completed
- Export and restore a JSON backup
- Saves in the current browser using localStorage

## Run locally

No build step or package installation is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

## Deploy with GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select **main** and **/(root)**, then save.
5. Wait for GitHub Pages to publish the site. The published URL will appear in the Pages section.

## Data and privacy

Meal plans and recipes are stored locally in the browser on the device where the app is used. They do not automatically sync between phone and iPad. Use **Backup** on one device and **Restore** on the other to transfer your data. Keep backup files somewhere private.

Clearing browser site data can erase the locally saved planner, so export a backup periodically.

## Notes

- Protein per serving is optional and intentionally left blank unless you enter a value.
- Ingredient aggregation is a simple shopping reminder; it does not calculate quantities or consolidate different names for the same ingredient.
- Nourish is a meal-planning tool, not medical or individualized nutrition advice.
