# SOPAC Burundi SARL — Site & Identité de marque

Site vitrine premium et identité de marque pour **SOPAC Burundi SARL**, premier fabricant burundais de consommables médicaux et biomédicaux (tubes de laboratoire, tubes EDTA, tubes de prélèvement, tubes de centrifugation, seringues stériles).

> *« La précision médicale, fabriquée au Burundi. »*

## Contenu

- [`index.html`](index.html) — Site one-page production-grade (HTML/CSS/JS, sans build, 100 % responsive, SEO + Schema.org).
- [`brand-guidelines.md`](brand-guidelines.md) — Stratégie de marque, benchmark MedTech, concepts de logo, brand kit (palette HEX/RGB/CMYK, typographie), plan SEO.
- [`assets/logo-mark.svg`](assets/logo-mark.svg) — Logo vectoriel.

## Déploiement

Site statique — déployé sur **Vercel**. Aucune étape de build requise.

```bash
vercel --prod
```

## Stack design

- Polices : Clash Display · Satoshi · IBM Plex Mono
- Palette : Sopac Teal `#0E8A7D` · Midnight Navy `#0A1F2C` · Vital Red `#E63946` · Burundi Gold `#F2B23E`
- Design system en variables CSS → portable vers Next.js + Tailwind.
