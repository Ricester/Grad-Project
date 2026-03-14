# CLAUDE.md — AI Assistant Guide for Grad-Project

## Project Overview

This is a **web accessibility evaluation tool** that crawls a given URL, parses its HTML, and generates a WCAG-oriented accessibility report. It is a Flask web application backed by a Python analysis module.

## Repository Structure

```
Grad-Project/
├── app.py                      # Flask entry point — routes and server setup
├── main.py                     # Core accessibility analysis logic
├── templates/
│   ├── index.html              # Home page — URL input form
│   └── report.html             # Accessibility report results page
├── static/
│   ├── styling.css             # Application stylesheet (dark slate-blue theme)
│   └── welcome.png             # Welcome banner image
├── about.html                  # Standalone about page (not routed via Flask)
├── README.md                   # Brief usage instructions
└── Grad Project.code-workspace # VS Code workspace config
```

## Tech Stack

| Layer      | Technology                        |
|------------|-----------------------------------|
| Language   | Python 3.11+                      |
| Framework  | Flask                             |
| HTML Parse | BeautifulSoup4 (`bs4`)            |
| HTTP       | `requests`                        |
| Templates  | Jinja2 (via Flask)                |
| Frontend   | Vanilla HTML5, CSS3, JavaScript   |

## Running the Application

### Web Interface (primary mode)
```bash
python app.py
```
Starts the Flask development server. Open `http://127.0.0.1:5000` in a browser, enter a URL, and click Evaluate.

### CLI Mode
```bash
python main.py
```
Prompts for a URL in the terminal and prints the accessibility assessment results directly.

## Installing Dependencies

There is no `requirements.txt`. Install dependencies manually:
```bash
pip install flask requests beautifulsoup4
```

## Key Source Files

### `app.py`
- Minimal Flask app with two routes:
  - `GET /` — renders `index.html`
  - `GET /report?url=<url>` — calls `main.assess_accessibility(url)` and renders `report.html` with the result object

### `main.py`

#### `AccessibilityReport` class
A plain data object initialized with a URL. All check results are stored as attributes on this object and passed to the Jinja2 template.

Key attributes:
- `successful` — whether the page was fetched successfully
- `num_images_without_alt` — count of `<img>` missing `alt`
- `num_images` — total image count
- `num_links` — total link count
- `num_links_with_valid_text` / `num_links_without_valid_text`
- `num_insufficient_contrast_elements`
- `num_elements_without_valid_role`
- `num_elements_without_valid_tabindex`
- `num_elements_without_valid_form_label`
- `num_elements_without_valid_language_attribute`
- `num_links_without_valid_title_attribute`
- `num_elements_without_aria_label`
- `visual_hierarchy` — bool, True if more than one heading exists
- `all_issues` — sum of all issue counts
- `inaccessible_elements_*` — lists of dicts with element details for each issue category

#### Core Functions

| Function | Description |
|---|---|
| `assess_accessibility(url)` | Main entry point. Fetches URL, parses HTML, runs all checks, returns `AccessibilityReport` |
| `calculate_contrast_ratio(color1, color2)` | Stub — always returns `5.0`. Not yet implemented. |
| `has_sufficient_contrast(element)` | Reads inline `color`/`background-color` attrs; calls `calculate_contrast_ratio` |
| `has_descriptive_label(element)` | Checks for `aria-label` attribute |
| `has_valid_heading_structure(soup)` | Checks for at least one `<h1>` |
| `has_valid_link_text(element)` | Checks link text is non-empty |
| `has_valid_role(element)` | Checks for `role` attribute |
| `has_valid_tabindex(element)` | Checks for `tabindex` attribute |
| `has_valid_form_label(element)` | Checks for `aria-label` on element |
| `has_valid_language_attribute(element)` | Checks for `lang` attribute |
| `has_valid_title_attribute(element)` | Checks for `title` attribute on links |
| `num_links_has_valid_link_text(soup)` | Counts links with non-empty text |
| `num_links_without_valid_text(soup)` | Counts links missing text |
| `parse_inaccessible_elements_image(report, soup)` | Populates `report.inaccessible_elements_image` |
| `parse_inaccessible_element_contrast(report, soup)` | Populates `report.inaccessible_elements_contrast` |
| `parse_inaccessible_elements_role(report, soup)` | Populates `report.inaccessible_elements_role` |
| `parse_inaccessible_elements_tabindex(report, soup)` | Populates `report.inaccessible_elements_tabindex` |
| `parse_inaccessible_elements_form_label(report, soup)` | Populates `report.inaccessible_elements_form_label` |
| `parse_inaccessible_elements_language_attribute(report, soup)` | Populates `report.inaccessible_elements_language_attribute` |
| `parse_inaccessible_elements_title_attribute(report, soup)` | Populates `report.inaccessible_elements_title_attribute` |
| `parse_inaccessible_links_text(report, soup)` | Populates `report.inaccessible_links_text` |
| `parse_inaccessible_elements_aria(report, soup)` | Populates `report.inaccessible_elements_aria` |

## Known Bugs and Incomplete Implementations

These are documented here to avoid treating them as correct behavior:

1. **`calculate_contrast_ratio()`** — stub; always returns `5.0`. Real luminance calculation is not implemented.
2. **`has_sufficient_contrast()`** — logic is inverted: returns `True` when contrast is insufficient (below 4.5), and `False` when sufficient.
3. **`has_valid_tabindex()`** — references `self.has_valid_tabindex` (undefined in module scope), causing a `NameError` at runtime.
4. **`has_valid_language_attribute()`** — missing `return` statement; always returns `None`.
5. **`assess_accessibility()`** line 162 — f-string missing `f` prefix: `"Error: Cannot retrieve the web page: {e}"` will not interpolate.
6. **`assess_accessibility()`** line 177 — same issue: `"Number of images without alt attribute: {num_images_without_alt}"` is not an f-string.
7. **`AccessibilityReport.__init__`** does not define `num_images` — it is set dynamically in `assess_accessibility()`, which works but is inconsistent.
8. **Global `soup`** at module level (line 36 of `main.py`) — a BeautifulSoup object is created at import time. This is unused but runs on every import.
9. **No input validation** — `assess_accessibility()` does not validate that the URL is well-formed before attempting a request.
10. **All elements checked for role/tabindex/form-label** — semantically meaningless for most HTML elements (e.g., `<html>`, `<head>`, `<script>`), leading to inflated counts.

## Development Conventions

- **No test suite** — there are no automated tests. Manual testing via the web UI or CLI is the current approach.
- **No linting or formatting config** — no `flake8`, `black`, `ruff`, or similar tools configured.
- **No `.gitignore`** — `__pycache__/` is currently tracked in git.
- **No environment variables** — all configuration is hardcoded.
- **No CI/CD** — no GitHub Actions or other pipeline configured.
- **String formatting** — the codebase mixes f-strings and `.format()`-style strings inconsistently.

## Templates and Rendering

The `report.html` Jinja2 template accesses `report` attributes directly. Any new attributes added to `AccessibilityReport` must also be exposed in the template to be displayed. The `index.html` template submits a form with `?url=<value>` to `/report`.

## Git Workflow

- Main development branch: `master`
- Feature branches follow the pattern: `claude/<description>-<id>`
- No pull request process or branch protection is currently configured.

## Accessibility Standards Targeted

The tool evaluates pages against a subset of WCAG 2.x criteria:

| Check | WCAG Criterion |
|---|---|
| Alt text on images | 1.1.1 Non-text Content |
| Color contrast | 1.4.3 Contrast (Minimum) |
| Link text quality | 2.4.4 Link Purpose |
| Heading structure | 1.3.1 Info and Relationships |
| Language attribute | 3.1.1 Language of Page |
| ARIA roles | 4.1.2 Name, Role, Value |
| Form labels | 1.3.1 / 4.1.2 |
| Title attributes on links | 2.4.6 Headings and Labels |
| ARIA labels | 4.1.2 Name, Role, Value |
| Visual hierarchy | 1.3.1 Info and Relationships |
