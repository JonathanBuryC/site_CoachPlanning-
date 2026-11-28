# Site CoachPlanning (statique)

| Fichier | Contenu |
|---|---|
| `index.html` | Vitrine : téléphone dont les écrans défilent, fonctions, « valider une série », messagerie, ce que le coach voit, espace coach |
| `connexion.html` | Connexion / inscription (même compte que l'app). Reçoit `?code=XXXXXX` depuis la vitrine, ou `?role=coach`. Un coach connecté part vers son espace |
| `espace.html` | **Espace coach** : coachés (suivi, courbe de poids, nutrition 7 jours, séances série par série, réglages, note privée, programme), messages, éditeur de programmes, agenda. Mêmes règles que l'app : jamais les repas |
| `config.js` | URL et clé *anon* du projet Supabase (les mêmes que dans `app/.env`) |
| `polices/`, `images/`, `vendor/` | Police Archivo auto-hébergée, logo, bibliothèque Supabase (copiée, aucun service tiers) |

## Mettre en ligne

Aucun outil de construction : le dossier se publie tel quel (Netlify, Vercel, GitHub Pages, OVH…).
Remplis `config.js` pour activer la connexion ; sans lui, la page de connexion l'indique et bloque l'envoi.

Pour tester en local : `python -m http.server 8080` dans ce dossier, puis http://localhost:8080.
Ajoute `?calme` à l'adresse pour figer les animations (comme le réglage « réduire les animations »).

## À compléter avant la mise en ligne

- Contact, mentions légales, politique de confidentialité (pied de page) : obligatoires en France.
- Liens App Store / Google Play quand l'app sera publiée.
