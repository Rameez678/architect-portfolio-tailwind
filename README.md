# Architectural Portfolio (Tailwind Edition)

A three-page brutalist-style portfolio built with **Tailwind CSS (Play CDN)**. The structure and layout follow the provided wireframes. The content, images and colour theme are my own: it presents my work as a trainee software tester, including my internship at HOO.

- `index.html`: Home
- `projects.html`: My Projects
- `contact.html`: Contact

## Screenshot

![Home page](screenshots/home.png)

## Custom colours with the `@theme` block

Each page loads the Tailwind Play CDN in the `<head>` and has a `<style type="text/tailwindcss">` block. Inside it I defined my own colour palette in `@theme`:

```html
<style type="text/tailwindcss">
  @theme {
    --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
    --color-ink: #111111;       /* main text, borders, dark buttons */
    --color-charcoal: #1c1c1c;  /* project card hover background */
    --color-sand: #f3f3f3;      /* page background */
    --color-stone: #e4e4e4;     /* panels, tags, footer */
    --color-ash: #5f5f5f;       /* secondary text */
  }
</style>
```

Any variable that starts with `--color-` becomes a normal Tailwind utility, so I can write `bg-sand`, `text-ash`, `border-ink` or `hover:bg-charcoal`. Opacity modifiers work too, such as `border-ink/15`.

The brief asks for a monochromatic brutalist look, so my palette is black, white and my own chosen shades of grey. I also used Tailwind's `grayscale` filter on the photos so they match. Because every colour is defined in one place, I can change a shade once and the whole site updates.

## A challenge solved with CSS Grid

On the Home page, the featured "Software Testing at HOO" card has its title, description and "View Project" link sitting **on top of** the photo. The usual way to do this is to give the text `position: absolute`, but the brief does not allow absolute positioning for layout.

Instead, I made the card a one-cell grid and put both the image and the text block in the same cell (`col-start-1 row-start-1`). The image fills the cell. The text block uses `self-end` to sit at the bottom, and a gradient behind it keeps the text readable. One problem came up: the image's `grayscale` filter made the browser paint it above the text, so the text disappeared. Adding `z-10` to the text block fixed this, because grid items can be layered with `z-index` without being positioned.

Grid is also used for:
- the asymmetric hero (`lg:grid-cols-12`, with the title in 7 columns and the intro text starting at column 9)
- the 4-column statistics row (`md:grid-cols-4` with `divide-x` for clean dividers)
- the Current Projects list, where each row is a 12-column grid so the numbers, names, types and tags line up vertically
- the project gallery (`grid-cols-1 md:grid-cols-2 lg:grid-cols-3`)

## Interactions

- Every button and link has a hover state with `transition-colors` or `transition-transform`.
- Project cards on `projects.html` use `group` / `group-hover`. On hover, the card turns dark charcoal, the image zooms in slightly and returns to colour, and the ID tag and hashtags lighten.
- The featured card on the Home page zooms its image, and the arrow slides along on hover.

## Credits

Images in the `images` folder are my own choices. The project card for this website uses a screenshot of the site itself.
