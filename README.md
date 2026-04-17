# HeartBirthday - Edit Guide

This project is a single-page birthday website.
Main file to edit: `index.html`.

## Quick Start

1. Open the project folder in your editor.
2. Open `index.html`.
3. Edit text values you want to customize.
4. Save the file.
5. Refresh the browser page.

## Run Locally

Use any local server (recommended) so all assets load correctly.

Example with VS Code Live Server:
- Right click `index.html`
- Click **Open with Live Server**

## What To Edit

### 1) Couple names in code section
In `index.html`, locate:

```html
const us = {
  her: "her",
  me: "aavi",
  status: "TogetherForever"
};
```

Update `her` and `me` values as needed.

### 2) Message text
Search in `index.html` for these sections and replace text:
- `B'day beautiful gurl`
- `So glad to be one of the ppl...`
- `Happy Birthday`
- Signature line (for example: `- Aavi`)

### 3) Date/relationship timer
Find:

```javascript
together.setFullYear(2018, 10, 5);
together.setHours(15);
together.setMinutes(0);
together.setSeconds(0);
```

Change these values to your own special date and time.

Note: JavaScript month index is zero-based:
- `0 = January`
- `10 = November`

### 4) Instagram/profile links
Search for `href="https://www.instagram.com/..."`
and replace all links with your own profile URLs.

## Optional Customization

- Page title: edit the `<title>` in `index.html`
- Colors/fonts: edit styles in `css/default.css`
- Heart/firework behavior: edit JavaScript in `index.html`

## Common Mistakes

- Forgetting to save file before refresh
- Editing only one name occurrence while the same name appears in multiple places
- Wrong month value in `setFullYear` (remember zero-based month)

## File Structure

- `index.html` - main page content and scripts
- `css/default.css` - styles
- `js/jquery.js` - jQuery library
- `js/garden.js` - heart animation logic
- `js/functions.js` - timer/typewriter and helper effects
- `digital.ttf` - custom font
