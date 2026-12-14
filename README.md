# ailab2.com

The AILab2 product studio and its in-development product showcases.

## Local preview

From this directory run `python -m http.server 8000` and open http://localhost:8000/. No package install or build is required. Cross-site links use the production domains.

## Production

GitHub Pages, branch `main`, folder `/ (root)`. The custom domain is `ailab2.com`. Pages serves the committed HTML and CSS directly. Preserve the CNAME file when editing. Configure HTTPS in repository Settings › Pages after certificate issuance.

## Page structure

- `index.html` — studio introduction, product grid and about.
- `assets/site.css` — responsive layout, typography and brand tokens.
- `products/callmilo/index.html` and `products/project-2026/index.html` — product showcases.
- `assets/*.jpg` — web exports of the Forward Pulse artwork in the approved AILab2 Word template.
- To add a product, create a sibling product directory, adapt a showcase page and add its linked article to the homepage grid. Update its metadata and canonical URL.

## Brand

Inter for headings and Source Sans 3 for body copy, with system fallbacks. Crimson #8B0E23, cobalt #0A4DFF, carbon #0B0B0D, ivory #F9F8F6, silver #C7C9CC, warm gray #6B625C and pale blue #EAF1FF. Cobalt leads the studio identity.
