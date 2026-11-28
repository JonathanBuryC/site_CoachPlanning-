# Site CoachPlanning (statique)

| Fichier | Contenu |
|---|---|
| `index.html` | Vitrine : téléphone dont les écrans défilent, fonctions, « valider une série », messagerie, ce que le coach voit, espace coach |
| `connexion.html` | Connexion / inscription (même compte que l'app). Reçoit `?code=XXXXXX` depuis la vitrine, ou `?role=coach`. Un coach connecté part vers son espace |
| `espace.html` | **Espace coach** : coachés (suivi, courbe de poids, nutrition 7 jours, séances série par série, réglages, note privée, programme), messages, éditeur de programmes, agenda. Mêmes règles que l'app : jamais les repas |
| `confidentialite.html`, `mentions-legales.html` | Pages légales (style commun `texte.css`). L'identité de l'éditeur et l'hébergeur sont à compléter |
| `config.js` | URL et clé *anon* du projet Supabase (les mêmes que dans `app/.env`) |
| `polices/`, `images/`, `vendor/` | Police Archivo auto-hébergée, logo, bibliothèque Supabase (copiée, aucun service tiers) |

## Mettre en ligne

Aucun outil de construction : le dossier se publie tel quel (Netlify, Vercel, GitHub Pages, OVH…).
Remplis `config.js` pour activer la connexion ; sans lui, la page de connexion l'indique et bloque l'envoi.

Pour tester en local : `python -m http.server 8080` dans ce dossier, puis http://localhost:8080.
Ajoute `?calme` à l'adresse pour figer les animations (comme le réglage « réduire les animations »).

## À compléter avant la mise en ligne

- Les champs [À COMPLÉTER] des mentions légales et de la confidentialité (éditeur, adresse, contact, hébergeur), et le contact du pied de page.
- Faire relire la confidentialité (données de santé : poids, alimentation) avant l'ouverture au public.
- Liens App Store / Google Play quand l'app sera publiée.
