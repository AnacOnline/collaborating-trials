# Collaborating Trials — freeCodeCamp Survey Form

A responsive survey form built as a freeCodeCamp certification project, redesigned with a modern dark glassmorphism UI.

**Live demo:** https://anaconline.github.io/collaborating-trials/

## Features

- Accessible, semantic HTML5 form (labels, fieldsets, legends, ARIA attributes)
- Text, email, number, select, radio, checkbox and textarea controls
- Native HTML validation (`required`, `min` / `max` on the age field)
- Custom-styled inputs, radio buttons, checkboxes and select dropdowns (no JavaScript)
- Dark theme with glassmorphism card, gradient background and responsive layout
- `Plus Jakarta Sans` typography loaded from Google Fonts

## Form fields

| Field | Type | Notes |
| --- | --- | --- |
| Name | Text | Required |
| Email | Email | Required |
| Age | Number | Optional, between 10 and 99 |
| Current role | Select | Required |
| Would you recommend freeCodeCamp? | Radio | Definitely / Maybe / Not sure |
| Favorite feature | Select | Challenges / Projects / Community / Open Source |
| Improvements | Checkboxes | Multiple selections allowed |
| Comments | Textarea | Optional |

## Tech stack

- HTML5
- CSS3 (custom properties, Flexbox, CSS Grid, responsive media queries)

## Project structure

```text
.
├── index.html   # Survey form markup
├── style.css    # Theme, layout and component styles
└── images/      # Static assets
```

## Run locally

No build step or dependencies are required. Open `index.html` in a browser, or serve the folder locally:

```bash
# Python 3
python -m http.server 5500
# then open http://localhost:5500
```

## Customization

Colors, radii, shadows, fonts and transitions are defined as CSS custom properties at the top of `style.css` under `:root`, so the theme can be changed in one place.

## Deployment

The site is published with GitHub Pages from the `main` branch.

## Credits

- Project brief: [freeCodeCamp — Build a Survey Form](https://www.freecodecamp.org/learn/2022/responsive-web-design/build-a-survey-form-project/build-a-survey-form)
