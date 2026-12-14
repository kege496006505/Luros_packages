# kege496006505/Luros_packages

An APT source for jailbroken iOS, published with Luros.

Add `https://kege496006505.github.io/Luros_packages/` in Irisin.

## How it works

- Packages are the `.deb` files in `debs/`, named
  `<Package>_<Version>_<Architecture>.deb`. Luros's Distribute… page
  publishes a release build here; a `.deb` pushed by hand works the same.
- On every push to `main`, `.github/workflows/update-repository.yml` runs
  `scripts/update-repository.sh`, which indexes `debs/` into `Packages`,
  `Packages.xz` and `Release`, and publishes the site to GitHub Pages.
  Never commit those indexes or `_site/`.
- `depictions/<package id>/` holds a package's depiction, icon and
  banner; `images/` holds package icons pushed from Luros's distribution
  page. `sileo-featured.json` lists the banners Irisin shows at the top
  of the source; `CydiaIcon.png`, when present, is the source's icon.

Pages may serve the previous index for up to ten minutes after a push.
