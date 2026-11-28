# Product

<!-- impeccable:product-schema 1 -->

## Platform

web (site vitrine + espace coach) · l'app mobile CoachPlanning (Expo, `app/`) est le produit principal, iOS/Android

## Stack

Site : HTML/CSS statique (choix de l'utilisateur), dans `site/`. Authentification via Supabase JS (même projet Supabase que l'app). App : Expo SDK 58 + Supabase.

## Users

- **Futurs coachés** : pratiquants de musculation suivis par un coach. Ils arrivent sur le site par un lien du coach (WhatsApp, réseaux), surtout sur téléphone, et s'inscrivent avec le code de leur coach.
- **Coachs** : coachs en musculation qui utilisent CoachPlanning pour accompagner leurs coachés. Plusieurs coachs sur la plateforme (confirmé).
- Coachs et coachés se connectent depuis le site avec le même compte que dans l'app.

## Site : deux rôles (confirmé par l'utilisateur)

1. **Vitrine** : présente l'app (téléphone dont les écrans défilent tout seuls, en douceur) et la partie coach après inscription. Sobre, sur le modèle de securicity.net (site de l'utilisateur).
2. **Outil web du coach** : après connexion, le coach suit et règle ses coachés (maquette « Espace coach » validée par l'utilisateur).

## Product Purpose

CoachPlanning aide un coaché à bien suivre le programme de son coach : il valide chaque série (poids, reps) pendant la séance. Le coach prépare le programme, le modifie quand il veut (le coaché le voit tout de suite), planifie les séances qu'ils font ensemble et échange des messages simples (conseils). Le coaché suit aussi ses calories et protéines avec l'IA, pour lui.

## Positioning

**Le coach accompagne, il ne surveille pas** (principe posé par l'utilisateur : « ce n'est pas un policier »).
- Partagé avec le coach : les séances (série par série), si les objectifs du jour sont atteints (calories, protéines), le poids, les messages et les photos post-séance que le coaché choisit d'envoyer.
- Jamais partagé : le détail des repas et leurs photos.

## Operating Context

- Lien du site envoyé par WhatsApp : beaucoup de visites sur téléphone.
- Inscription coaché avec le code d'invitation à 6 caractères de son coach.
- Séance en salle, téléphone à la main entre deux séries : gros boutons − / +, la perf de la dernière fois en gris.
- Données chez Supabase (région Paris), IA Mistral (France) appelée côté serveur.

## Capabilities and Constraints

- App (dans `app/`) : programme par jours de la semaine avec reps visées série par série ; séance en cours (validation série par série, minuteur de repos, glisser pour supprimer, glisser-déposer pour réordonner) ; calendrier (séances prévues, faites, avec le coach) ; messagerie coach ↔ coaché avec photo post-séance ; nutrition privée avec IA (photo ou texte) ; objectifs calculés (Mifflin-St Jeor) ou réglés par le coach ; poids ; agenda du coach ; note privée du coach ; suppression de compte.
- Pas encore : notifications push, paiement, images d'exercices (licence à vérifier).
- L'app n'est pas encore publiée : aucun lien App Store / Play Store réel.

## Brand Commitments

- Nom : **CoachPlanning** (ex-FORGE).
- Thèmes de l'app validés : clair « Studio » (encre #121212, orange #FF5B1F) et sombre « Volt » (noir #101113, vert citron #D4FF3A).
- Vitrine : **sobre** (demande explicite), inspirée de securicity.net.
- Ton : tutoiement, direct, français, peu de texte.

## Evidence on Hand

- **Aucun** avis client, chiffre d'usage, tarif, photo de coach, nom de coach, ville ou contact réel : `[À COMPLÉTER]`, jamais inventés.

## Product Principles

1. Le coach accompagne, il ne surveille pas : on partage des résultats, pas la vie privée.
2. La séance d'abord : valider ses séries doit être plus rapide que de les noter sur papier.
3. Ne rien inventer : chaque chiffre affiché est calculé, saisi, ou un exemple marqué comme tel.
4. Mobile d'abord, peu de mots.
5. Un seul compte pour le site et l'app.

## Accessibility & Inclusion

WCAG 2.2 AA : contrastes, navigation clavier, formulaires étiquetés, mouvements réduits respectés.
