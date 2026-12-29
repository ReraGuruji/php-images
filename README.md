# php-images

PHP 8.2 server images for the ReraGuruji sites, with **GD** (FreeType, JPEG, WebP) so the portal can draw pictures (batch cards, staff pictures, link previews).

- `ghcr.io/reraguruji/php:8.2-fpm-nginx-gd` — partner portal (app, testapp)
- `ghcr.io/reraguruji/php:8.2-fpm-apache-gd` — website and student portal (site, student)

Built by GitHub Actions on every change and every Monday. No code, keys or passwords here.

**Site check** (`.github/workflows/site-check.yml`): opens our sites from outside our server every 10 minutes; a failed run means a site is down, and GitHub emails the owner. GitHub switches scheduled runs off after 60 days without a commit here: press "Enable workflow" when it writes about that.
