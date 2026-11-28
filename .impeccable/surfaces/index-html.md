---
version: 1
slug: "site-index-html"
primary_target: "index.html"
related_targets: []
---

# Vitrine CoachPlanning (index.html)

Mode : Persuade. Public : d'abord les coachs (c'est eux qu'il faut séduire, demande de l'utilisateur), puis les coachés invités par leur coach (lien WhatsApp, surtout sur téléphone). La section coach vient juste après l'accueil. Action : rejoindre son coach avec son code (champ dans l'accueil) ou créer son espace coach. Preuve : l'app elle-même, écrans dessinés à l'échelle ; aucun avis, chiffre ou tarif inventé.
Contraintes : sobre (demande explicite), inspiré de securicity.net (site de l'utilisateur) ; principe produit « le coach accompagne, il ne surveille pas » ; textes en français, tutoiement, peu de mots.
Moment mémorable : le téléphone dont les écrans glissent tout seuls, puis la série qu'on valide en deux gestes.

## Direction contract

THESIS: Le programme du coach, validé série par série, dans la main du coaché. L'accueil le montre en marche (un téléphone dont les écrans défilent seuls) au lieu de l'affirmer ; la page refuse le cliché salle de sport (fond noir, néon, photos de corps musclés) et le hero coupé en deux avec badges.

OWN-WORLD: Le monde clair « Studio » de l'app : fond #FAFAF8 et surfaces blanches, encre #121212, filets #E3E3DE ; orange #FF5B1F réservé à ce qui est en cours (série active, point actif, action), bleu #3B5BFF pour les séances avec le coach. Archivo 800 serré pour les titres, Archivo 400 pour le texte. Écrans de l'app dessinés en HTML à leurs vraies proportions, coque de téléphone noire. Une seule bande encre à la fin.

STORY: Le visiteur comprend : le coach prépare le programme, je valide chaque série, mon coach voit mes séances et si j'atteins mes objectifs, pas mes repas ; je rejoins mon coach avec son code. Le coach comprend : après inscription, un espace web pour les programmes, l'agenda, les messages et les réglages de chaque coaché.

FIRST VIEWPORT: Bureau : à gauche (environ 58 %), logo en haut, titre en deux phrases posées chacune sur ses propres lignes, la seconde en orange (« Le programme de ton coach. » puis « Validé série par série. », quatre lignes au plus), juste dessous le champ « Code de ton coach » et le bouton Rejoindre (action principale), puis trois notifications de l'app qui tombent une à une au défilement. À droite, le téléphone 272 × 560 dont cinq écrans glissent toutes les 3,5 s, points sous le téléphone. Mobile : titre, champ et bouton, puis le téléphone centré.

FORM: Page d'accueil sur le modèle de securicity.net, épinglée par l'utilisateur ; seed: none (pinned) « fais plus sobre ; inspire-toi de https://securicity.net où tu me mets un téléphone avec l'app et les écrans : feature qui slide automatiquement de manière smooth et aussi la partie pour le coach après inscription ». Interaction signature : le téléphone qui défile seul (pause au survol, clic pour avancer, points), puis la scène « valider une série » jouée quand elle entre à l'écran. Grammaire de mouvement : glissements longs et doux (cubic-bezier(.16,1,.3,1), 0,8 s), rien ne clignote ; pas de bouton Pause (choix de l'utilisateur : défilement continu), la bande s'arrête au survol, et rien ne bouge si l'utilisateur demande moins d'animations. Écrans de l'app en Liquid Glass d'iOS 26 (barre d'onglets en capsule de verre, boutons en capsule).

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
