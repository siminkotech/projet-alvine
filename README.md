# Alika – Maison de thé (Cotonou, Bénin)

Site statique prêt pour **Cloudflare Pages** (aucune étape de build).

## Déploiement sur Cloudflare Pages
1. Cloudflare → Workers & Pages → Create → Pages → Connect to Git (ou « Upload assets »).
2. Framework preset : **None** · Build command : *(vide)* · Build output directory : **/** (la racine du dépôt).
3. Ajoutez votre domaine dans Pages → Custom domains.
4. Le fichier `_headers` applique automatiquement la sécurité (CSP, HSTS…) et le cache.

## Notes
- Cloudflare Pages sert `/boutique.html` en `/boutique` : tous les liens, canonicals et le sitemap utilisent donc des URL **sans `.html`**.
- Remplacez le domaine `https://alika-the.com` (canonical, sitemap, robots, og:url) par le vôtre si besoin.
- Aucun avis ni note client n'est affiché sur le site.
- Après modification de `styles.*.css`, `app.*.js` ou `catalog.*.json`, changez leur nom (nouvelle empreinte) pour éviter le cache de 1 an.
