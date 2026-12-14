# autoskola-d.cz

Web Autoškoly D. Statický web generovaný [Hugem](https://gohugo.io/) z Markdownu, hostovaný na GitHub Pages.

**Náhled webu (GitHub Pages): <https://autoskola-d.github.io/web/>**

**Návod k úpravám obsahu: [NAVOD.md](NAVOD.md)**

## Struktura

```
content/            obsah, jeden .md soubor = jedna stránka
  _index.md         úvodní text hlavní stránky
  kurz-b.md         ┐ karty na hlavní stránce (frontmatter `uvod: N` = pořadí,
  kondicni-jizdy.md │ text nad <!--more--> = obsah karty)
  vraceni-ridicaku.md┘
  kontakt.md        text nad <!--more--> = adresa na hlavní stránce a v patičce
layouts/            šablony (baseof, home, page, partials, render hooks)
assets/css/         styl, jeden soubor, bez preprocesoru
static/             obrázky a dokumenty kopírované beze změny
hugo.toml           konfigurace a hlavní menu
```

Žádné téma, žádné npm, žádný JavaScript. Jedinou závislostí je binárka Hugo ve verzi zamčené ve workflow.

## Lokální náhled

```
hugo server
```

Vyžaduje Hugo ≥ 0.146 (nová struktura `layouts/`). Verze pro produkci je v `.github/workflows/deploy.yml`.

## Nasazení

Push do `main` spustí workflow, které web sestaví a nasadí na GitHub Pages. V nastavení repozitáře musí být **Settings → Pages → Source: GitHub Actions**.

Vlastní doména: **Settings → Pages → Custom domain** = `autoskola-d.cz`, v DNS pak záznamy podle [dokumentace GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Autorská práva

© Autoškola D. Obsah webu (texty, logo, fotografie) nesmí být bez souhlasu použit jinde.
