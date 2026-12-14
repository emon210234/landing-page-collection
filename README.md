# Landing Page Collection

Landing pages I built by hand from design mockups, to practise turning a design into a working page.

**Live gallery: https://emon210234.github.io/landing-page-collection/**

| | |
|---|---|
| [![Developer Portfolio](screenshots/developer_portfolio.jpg)](https://emon210234.github.io/landing-page-collection/developer_portfolio/)<br>**Developer Portfolio** | [![Tea House](screenshots/tea_house.jpg)](https://emon210234.github.io/landing-page-collection/tea_house/)<br>**Tea House** |
| [![Penguin Fashion](screenshots/penguin_fashion.jpg)](https://emon210234.github.io/landing-page-collection/penguin_fashion/)<br>**Penguin Fashion** | [![Odin Landing Page](screenshots/odin_landing_page.jpg)](https://emon210234.github.io/landing-page-collection/odin_landing_page/)<br>**Odin Landing Page** |
| [![Biker Zone](screenshots/biker_zone.jpg)](https://emon210234.github.io/landing-page-collection/tailwind_pages/using_CDN/biker_zone/)<br>**Biker Zone** | |

## Pages and stack

| Page | Folder | Stack | Layout |
|---|---|---|---|
| Developer Portfolio | `developer_portfolio/` | HTML, CSS, Font Awesome (CDN) | Desktop |
| Tea House | `tea_house/` | HTML, CSS, Font Awesome (CDN) | Desktop |
| Penguin Fashion | `penguin_fashion/` | HTML, CSS, Font Awesome (CDN) | Desktop |
| Odin Landing Page | `odin_landing_page/` | HTML, CSS (Flexbox, media queries) | Responsive |
| Biker Zone | `tailwind_pages/using_CDN/biker_zone/` | Tailwind CSS v4 (browser CDN), daisyUI 5 | Responsive |

The gallery page (`index.html`) is plain HTML and CSS.

## In progress

These folders are started but not finished, so the gallery doesn't list them yet:

- `fitness_portfolio/`: navigation bar only.
- `tailwind_pages/using_CDN/online_grocery_shop/`: hero section only (Tailwind CSS CDN).

## Run locally

No build step. Open any `index.html` in a browser, or serve the folder:

```
python -m http.server
```

Then go to http://localhost:8000. Tailwind, daisyUI and Font Awesome load from CDNs, so you need an internet connection.

## Credits

- Odin Landing Page: design from The Odin Project landing-page assignment.
- Tea House: design by UIDesign.to, as credited in the page footer.
- Developer Portfolio, Penguin Fashion, Biker Zone: design from course mockups.
- Images in every page come from the course mockups. They belong to their owners and are not covered by the licence below.
- Icons: [Font Awesome](https://fontawesome.com/). UI components in Biker Zone: [daisyUI](https://daisyui.com/).

## Licence

The code is under the [MIT License](LICENSE).
