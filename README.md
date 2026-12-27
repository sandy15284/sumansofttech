# Suman Software Technologies

Corporate website for Suman Software Technologies, the parent technology brand behind PreRisk AI and CyberConnect. This repository contains the public, static company website, built with HTML, CSS, and vanilla JavaScript.

## Repository purpose

Maintain the company website and its public information, including company pages, product summaries, contact details, and website policies. The site has no build step, backend, database, or runtime package dependencies.

## Branching strategy

- `main` is the stable production branch.
- `dev` is the active development branch and the starting point for future work.
- Changes reach `main` through reviewed pull requests from `dev`.
- Keep `main` stable; do not push development work directly to it.

## Development workflow

1. Check out and update `dev` before starting work.
2. Make and review changes on `dev`.
3. Open a pull request from `dev` to `main` when changes are ready for production review.
4. Merge the reviewed pull request to update `main`.

## Local preview

Open `index.html` directly in a browser, or run a static server from this directory:

```sh
python -m http.server 8000
```

Visit `http://localhost:8000`. The Python server is for local preview only and is not required in production.

## Deployment

Copy the site files and `assets/` directory to `/var/www/suman-corporate`, then configure the existing Nginx site to use that directory as its document root. Serve `index.html` at `/` and the `.html` pages directly. Include `robots.txt`, `sitemap.xml`, and `assets/`. Configure the domain and TLS through the server's existing deployment process.

This repository does not change Nginx or perform a VPS deployment.

## Pages

- `index.html` — Home
- `about.html` — Company overview
- `products.html` — PreRisk AI and CyberConnect
- `contact.html` — Business enquiry email
- `privacy.html` and `terms.html` — Corporate website policies

Product links lead to their independently operated websites. Hero artwork is optimized WebP in `assets/images/`; supplied product screenshots are PNG files in the same directory. Supplied navy-and-saffron brand lockups are in `assets/brand/`, with the matching multi-size favicon set in `assets/favicons/`.
