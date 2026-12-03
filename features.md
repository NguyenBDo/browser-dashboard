# Dashboard – Features

## Search
- Web search using a configurable search engine.
- Local link filtering/search across link names, domains, and category names.
- Switch between web search and local-link mode.
- Optional `-ai` toggle (search-bar button and settings) that appends `-ai` to web searches to exclude AI results.
- Configurable search engines, including custom engines using `%s` as the query placeholder.
- Keyboard navigation through matching links and search-engine choices.
- Configurable keyboard shortcuts (up to three keys per action).

## Links and categories
- Add, edit, and remove links.
- Add, rename, remove, collapse, and reorder categories.
- Drag links between categories and reorder links within a category while in Edit mode.
- Optional website favicons, with Google or DuckDuckGo as the icon source.
- Optional opening links in a new tab.

## Appearance and settings
- Light/dark theme, with system theme used when no preference is saved.
- Setting to focus the search bar automatically when the page opens (enabled by default).
- Dashboard version displayed at the bottom of Settings.

## Backup and import
- Export the dashboard data as JSON.
- Clean import: replace current categories and links with the imported categories and links.
- Merge import: match category names case-insensitively, add incoming links to matching categories, create missing categories, and skip URLs already present in the target category.
- Undo toast after an import.
- Reset to the embedded defaults.

## Data and privacy
- Data is stored locally in the browser's local storage for this dashboard file.
- No backend is required.
- Website icons are fetched from the selected favicon service when enabled.

## Bundled defaults
- The standalone dashboard starts with the embedded **Template** categories.
- If the embedded template is missing or invalid, the dashboard starts with an empty link list.
- Additional import-ready JSON presets are provided for Social Media, LLMs, Shopping, Dev R&D, Web Development, and Games.
