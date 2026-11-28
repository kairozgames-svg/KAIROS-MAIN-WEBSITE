# KAIROS GLOBAL

Institutional portal for the KAIROS technology ecosystem.

## Languages
- / and /pt-br/: Brazilian Portuguese
- /en/: English
- /es/: Spanish

## Technology
Semantic HTML5, responsive CSS3 and vanilla JavaScript. This is a static website. No database, server-side runtime or build command is required for the institutional portal.

## Project structure
- index.html: Portuguese homepage
- pt-br/index.html, en/index.html, es/index.html: localized pages
- assets/css/global.css: midnight navy, electric blue and neon cyan design system
- assets/js/global.js: mobile navigation, language selector and dynamic year
- robots.txt, sitemap.xml, _headers: crawler and response-header configuration

## Local preview
Serve the repository root using any static HTTP server.

## Deployment boundary
The site must be deployed as an independent static preview. Do not point this repository at the existing sparkling-tooth-1103 production Worker. Do not modify the KAIROS SEO Intelligence service, its integrations, databases, DNS or other KAIROS projects.

## Before production
Review all portfolio entries, official contact channels and legal links. Run accessibility, link, SEO and mobile checks against the preview. Obtain explicit approval before changing the production domain or Worker.
