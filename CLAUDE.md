# Tremple — notes pour Claude

- Le projet s'appelle Tremple. L'ancien nom ne doit plus apparaître nulle part.
- Activité : accompagner les entreprises dans l'intelligence artificielle (diagnostic, formation des équipes, automatisations, outils et logiciels IA sur mesure). La création de sites internet n'est plus l'offre.
- Attention : au 22/12/2026, la version en ligne sur tremple.fr (offre IA) est plus récente que le code de ce dépôt, qui contient encore l'ancien site. Ne pas déployer ce code sans l'accord de Manoa : il remplacerait le nouveau site par l'ancien.
- Netlify est relié à la branche `main` : chaque push sur `main` reconstruit et met en ligne le site (`npm run build` → `dist/`).
- Avant de pousser : `npm run typecheck` et `npm run build` doivent passer.
- Coordonnées, formulaire et mentions légales : `src/config/site.ts`. Textes : `src/content/home.ts`.
- Conserver l'identité visuelle décrite dans le README (section « Identité visuelle »).
- Positionnement : studio local basé à Toulouse, clientèle d'Occitanie, rendez-vous en personne possibles. Chaque texte doit rester cohérent avec cet ancrage local (pas de « partout en France »). Lieu central : `site.location` dans `src/config/site.ts`.
