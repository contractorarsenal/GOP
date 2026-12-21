# Golden Oak Painting
Static site (GitHub Pages-ready). Files split into pages + shared CSS/JS.

## Blog

The blog index is `blog.html` (served at `/blog`); each article is `blog/<slug>.html` (served at `/blog/<slug>`).

How to add an article:

1. Copy `blog/_template.html` to `blog/<slug>.html` (lowercase words joined by hyphens, for example `blog/cabinet-painting-process.html`).
2. Replace every `[[...]]` placeholder: `<title>` (65 characters or fewer), meta description (70 to 160 characters), canonical and `og:url` (`https://www.goldenoakpainting.com/blog/<slug>`), Open Graph and Twitter text, the two JSON-LD blocks (headline, description, dates, URLs), the breadcrumb, the date line and the body (`<h2>` sections). Change `robots` to `index, follow` and delete the template comment at the top.
3. Keep one quote box (`<aside class="blog-cta">`) near the middle of the article and remove the Sources block if there are none.
4. Add a card for it at the top of the list in `blog.html` and a line for it in the `blogPost` list in that page's JSON-LD.
5. Add the URL to `sitemap.xml`.
6. Copy rules: no dashes, no hashtags, no claims that are not verified, quote links go to `/contact`.

`blog/_template.html` is listed in `.assetsignore`, so it is never uploaded or served.
