# Slidev Instructions

## Project layout

- **`slides.md`** (at project root) — default deck. Use `npm run dev` to run it.
- **`my_slides/`** — folder for your own slide decks (e.g. `bcv.md`, `xyz.md`). Run these with `npx slidev ...`.

---

## Running presentations

### Default deck (root `slides.md`)

```bash
npm run dev
```

This starts the dev server and opens **`slides.md`** in the browser. Use this for the default / sample deck.

### Your slides in `my_slides/`

To run a specific deck inside `my_slides/`:

```bash
npx slidev my_slides/bcv.md --open
```

For a new deck (e.g. `xyz.md`):

```bash
npx slidev my_slides/xyz.md --open
```

**Other useful commands** (replace `my_slides/bcv.md` with your file):

- `npx slidev my_slides/bcv.md` — dev server, no auto-open
- `npx slidev build my_slides/bcv.md` — build static site
- `npx slidev export my_slides/bcv.md` — export to PDF

---

## Creating new slides (Markdown)

1. **Create or edit a `.md` file**  
   Default deck: edit `slides.md`. Your decks: add or edit files in `my_slides/` (e.g. `my_slides/xyz.md`).

2. **Add frontmatter at the top** (optional, for deck-wide settings):
   ```yaml
   ---
   theme: default
   title: Your Presentation Title
   ---
   ```

3. **Separate slides with `---`**  
   Everything between two `---` is one slide. Example:
   ```markdown
   # Slide Title
   Your content here.

   ---

   # Next Slide
   More content.
   ```

4. **Use normal Markdown:**
   - `#` and `##` for headings
   - `-` or `*` for lists
   - **bold**, *italic*
   - `[link](url)` for links
   - Code blocks with triple backticks

5. **Cover slide with image** (optional):
   ```yaml
   ---
   layout: cover
   background: https://example.com/image.jpg
   backgroundSize: cover
   ---

   # Title
   ## Subtitle
   ```

6. **Per-slide options** (optional): add a `---` block before a slide to set layout, background, etc.

---

## Quick reference

| Action              | Command / Syntax                    |
|---------------------|-------------------------------------|
| New slide           | `---` (between slides)              |
| Run default deck    | `npm run dev`                       |
| Run a deck in `my_slides/` | `npx slidev my_slides/<file>.md --open` |
