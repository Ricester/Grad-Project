# CLAUDE.md — AI Assistant Guide for Grad-Project

## Project Overview

This is a **web accessibility evaluation tool** built as a graduation project by Erika Imanaka Yu (2024). It analyzes websites for WCAG (Web Content Accessibility Guidelines) compliance and generates detailed reports of accessibility issues.

**Stack:** Python + Flask (backend), Jinja2 (templates), HTML/CSS/Vanilla JS (frontend), BeautifulSoup4 (HTML parsing), Requests (HTTP client)

---

## Repository Structure

```
Grad-Project/
├── app.py              # Flask application entry point (routes only)
├── main.py             # Core accessibility assessment logic (~500 lines)
├── templates/
│   ├── index.html      # Home page with URL input form
│   └── report.html     # Accessibility report display (tabbed UI)
├── static/
│   ├── styling.css     # Application stylesheet
│   └── welcome.png     # Homepage image
├── README.md           # Minimal project description
└── CLAUDE.md           # This file
```

---

## Running the Application

**Install dependencies (no requirements.txt exists):**
```bash
pip install flask beautifulsoup4 requests
```

**Start the development server:**
```bash
python app.py
```

The server starts at `http://localhost:5000/` by default (Flask development mode).

**No build step is required** — Flask serves templates and static files directly.

---

## Application Flow

### Routes (`app.py`)

| Route | Method | Description |
|-------|--------|-------------|
| `/` | GET | Renders `index.html` (home/input form) |
| `/report` | GET | Accepts `?url=<URL>` query param, runs assessment, renders `report.html` |

### Data Flow

1. User enters a URL on the homepage
2. Client-side JS redirects to `/report?url=<URL>`
3. Flask calls `main.assess_accessibility(url)`
4. `assess_accessibility` fetches the page with `requests.get()`, parses with BeautifulSoup
5. An `AccessibilityReport` object is populated with metrics and inaccessible element lists
6. The report object is passed to `report.html` via Jinja2 for rendering

---

## Core Module: `main.py`

### `AccessibilityReport` class

Stores all assessment results. Key attributes:

| Attribute | Type | Description |
|-----------|------|-------------|
| `successful` | bool | Whether the target URL was successfully fetched |
| `url` | str | The assessed URL |
| `base_url` | str | Parsed netloc of the URL |
| `num_images_without_alt` | int | Images missing `alt` attribute |
| `num_images` | int | Total image count |
| `num_links` | int | Total link count |
| `num_links_with_valid_text` | int | Links with non-empty text |
| `num_links_without_valid_text` | int | Links with empty text |
| `num_insufficient_contrast_elements` | int | Elements flagged for contrast |
| `num_elements_without_valid_role` | int | Elements missing `role` attribute |
| `num_elements_without_valid_tabindex` | int | Elements missing `tabindex` |
| `num_elements_without_valid_form_label` | int | Elements missing `aria-label` (used as form label proxy) |
| `num_elements_without_valid_language_attribute` | int | Elements missing `lang` attribute |
| `num_links_without_valid_title_attribute` | int | Links missing `title` attribute |
| `num_elements_without_aria_label` | int | Semantic elements missing `aria-label` |
| `all_issues` | int | Aggregated total of all accessibility violations |
| `visual_hierarchy` | bool | Whether page has more than one heading tag |
| `has_valid_heading_structure` | bool | Whether page has at least one H1 |
| `inaccessible_elements_*` | list[dict] | Per-category lists of inaccessible element dicts |

### Helper Functions

| Function | Purpose | Notes |
|----------|---------|-------|
| `assess_accessibility(url)` | Main entry point — orchestrates the full assessment | Returns `AccessibilityReport` |
| `has_sufficient_contrast(element)` | Checks inline color/background-color attributes | **Bug:** logic is inverted — returns `True` when contrast is insufficient |
| `has_valid_heading_structure(soup)` | Checks for presence of H1 | Works correctly |
| `has_valid_link_text(element)` | Checks link text is non-empty | Works correctly |
| `num_links_has_valid_link_text(soup)` | Counts links with valid text | Works correctly |
| `num_links_without_valid_text(soup)` | Counts links without valid text | Works correctly |
| `has_valid_role(element)` | Checks for `role` attribute | Note: any `role` value passes |
| `has_valid_tabindex(element)` | Checks for `tabindex` attribute | **Bug:** references `self` in a module-level function; never returns `True` |
| `has_valid_form_label(element)` | Checks for `aria-label` attribute | Works as a proxy |
| `has_valid_language_attribute(element)` | Checks for `lang` attribute | **Bug:** function has no `return` statement — always returns `None` (falsy) |
| `has_valid_title_attribute(element)` | Checks for `title` attribute | Works correctly |
| `has_descriptive_label(element)` | Checks for `aria-label` attribute | Works correctly |
| `calculate_contrast_ratio(color1, color2)` | Stub — always returns 5.0 | Not fully implemented |
| `parse_inaccessible_elements_*(report, soup)` | Populate `report.inaccessible_elements_*` lists | Called at end of `assess_accessibility` |

### Inaccessible Element Dict Format

Each entry in `report.inaccessible_elements_*` lists is a dict:
```python
{
    'tag': str,          # HTML tag name
    'text': str,         # Stripped text content
    'class': list|None,  # CSS class list
    'id': str|None,      # Element ID
    'attributes': dict   # All element attributes
}
```
Link-specific entries also include `'href'`. Image-specific entries use `'src'` instead of `'text'`.

---

## Known Bugs and Limitations

These are documented here for awareness — do not silently "fix" them without understanding the intended behavior:

1. **`has_sufficient_contrast` logic inversion** (`main.py:57-60`): Returns `True` when contrast ratio < 4.5 (insufficient) and `False` when contrast is sufficient. The contrast check is a stub that reads inline CSS attributes only (not computed styles).

2. **`has_valid_tabindex` uses `self`** (`main.py:126`): References `self.has_valid_tabindex` in a module-level function, causing a `NameError`. The function effectively always returns `False` (via the `else` branch).

3. **`has_valid_language_attribute` missing return** (`main.py:142-143`): The function retrieves `lang` but never returns it — always returns `None`, so every element is flagged as missing a language attribute.

4. **Module-level BeautifulSoup instance** (`main.py:36`): A `soup` variable is created at import time. This is unused but imported with the module.

5. **Error string formatting** (`main.py:162`): `"Error: Cannot retrieve the web page: {e}"` uses a regular string instead of an f-string — the exception is not included in the output.

6. **No timeout on `requests.get()`**: The application can hang indefinitely on slow or unresponsive URLs.

7. **No input validation on the URL**: Malformed URLs or non-HTTP schemes will cause unhandled exceptions.

8. **`role` check flags all elements without `role`**: Most HTML elements don't need explicit `role` attributes (they have implicit ARIA roles). This results in very high false-positive counts.

---

## Template Variables

### `report.html` expects these attributes on the `report` object:

- `report.successful` — bool, controls whether results or an error are shown
- `report.url` — string, displayed as the assessed URL
- `report.num_images`, `report.num_images_without_alt`
- `report.num_links`, `report.num_links_with_valid_text`, `report.num_links_without_valid_text`
- `report.num_insufficient_contrast_elements`
- `report.has_valid_heading_structure`, `report.visual_hierarchy`
- `report.num_elements_without_valid_role`
- `report.num_elements_without_valid_tabindex`
- `report.num_elements_without_valid_form_label`
- `report.num_elements_without_valid_language_attribute`
- `report.num_links_without_valid_title_attribute`
- `report.num_elements_without_aria_label`
- `report.all_issues`
- `report.inaccessible_elements_image` — list of image dicts
- `report.inaccessible_elements_contrast` — list of element dicts
- `report.inaccessible_elements_role` — list of element dicts
- `report.inaccessible_elements_tabindex` — list of element dicts
- `report.inaccessible_elements_form_label` — list of element dicts
- `report.inaccessible_elements_language_attribute` — list of element dicts
- `report.inaccessible_elements_title_attribute` — list of link dicts
- `report.inaccessible_links_text` — list of link dicts
- `report.inaccessible_elements_aria` — list of semantic element dicts

---

## Development Conventions

- **No test suite exists.** Manual testing via browser at `http://localhost:5000/` is the current approach.
- **No requirements.txt exists.** Dependencies must be installed manually: `pip install flask beautifulsoup4 requests`.
- **No CI/CD pipeline exists.**
- **Debugging uses `print()` statements** — the codebase does not use Python's `logging` module.
- **Flask runs in development mode** (`app.run()` with no arguments). Do not use this in production.
- All accessibility checks operate on static HTML only — no JavaScript rendering is performed.
- The project targets WCAG 2.x compliance as a reference, but is not a complete or certified checker.

---

## Git Workflow

- **Main development branch:** `master`
- **Active AI-assisted branch:** `claude/add-claude-documentation-3pDJh`
- Remote: `http://local_proxy@127.0.0.1:43225/git/Ricester/Grad-Project`
- Commit messages in history are informal (student project style)

---

## What Not to Do

- Do not add a database or session storage without explicit instruction — the app is intentionally stateless.
- Do not refactor the entire `main.py` at once; the file has incremental student-style development history.
- Do not add authentication — the tool is intended to be publicly accessible.
- Do not upgrade Flask to async without understanding the implications for `requests` (synchronous HTTP client).
