# Minyan Zayit

![Minyan Zayit Logotype](/src/assets/mz_logo.png)

<!-- badges: start -->

[![Deploy to GitHub Pages](https://github.com/minyan-zayit/minyan-zayit.github.io/actions/workflows/deploy.yml/badge.svg)](https://github.com/minyan-zayit/minyan-zayit.github.io/actions/workflows/deploy.yml) [![Project Status: Active – The project has reached a stable, usable state and is being actively developed.](https://www.repostatus.org/badges/latest/active.svg)](https://www.repostatus.org/badges/latest/active.svg) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
<!-- badges: end -->

Site for Minyan Zayit, built using Astro, and deployed to GitHub Pages. Minyan Zayit...

> is an anti-Zionist traditional egalitarian community based in Cambridge and Somerville, Massachusetts. We seek to be a welcoming space for Jews who oppose Israel's occupation of Palestinian lands, policies of apartheid, and ongoing genocide.

## Development

To launch development server...

```sh
npm run dev
```

The site pulls events from a Proton calendar---point to this in `calendar.ics` in `data/config.json`. Site is rebuilt automatically at 2:17 AM (UTC) every night to accommodate calendar changes.
