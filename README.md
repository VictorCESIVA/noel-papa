# 🎄 Papa, j’ai fait un site — Noël 2026

La liste de cadeaux de Noël de l’enfant, envoyée à son père : c’est Papa qui choisit et qui paye, les cadeaux sont pour l’enfant. Le tout avec un panier interactif, un compte à rebours et une « option nucléaire » à déverrouiller.

**En ligne :** https://victorcesiva.github.io/noel-papa/

## Ce qu’il y a dedans

- 7 cartes cadeaux avec prix, liens vers les boutiques et photos produits.
- Un panier qui se met à jour quand on clique sur « Je prends celui-là ».
- Un récapitulatif façon ticket de caisse, copiable en un clic.
- Une carte Bose avec le code BLACKFRIDAY expliqué (79,95 € au lieu de 99,95 €, et un bonus nouveau compte à ≈ 71,96 €).
- Un sac Tote Label SIV à 59 €.
- Un cadeau irréalisable (PS5 Pro + GTA 6, 979,98 €) pour la blague.
- Une option nucléaire (Tom Ford à 271 €) verrouillée derrière une modale de confirmation.
- Un compte à rebours jusqu’au 25 décembre 2026.
- Des confettis, de la neige, un certificat de Papa de l’année et un œuf de Pâques (en avance).

## Modifier le site

Tout est dans `index.html`.

- **Prix, noms et liens** : les cartes sont écrites en HTML, et le panier utilise le tableau `GIFTS` dans le script en bas de page. Si tu changes un prix, change-le aux deux endroits.
- **Date du compte à rebours** : cherche `new Date('2026-12-25T00:00:00+01:00')`.
- **Nom** : remplace `Papa` par le prénom voulu (attention aux majuscules dans les titres).
- **Images** : remplace les fichiers dans `assets/` en gardant les mêmes noms (`.webp` + `.png`).
- **Sélection** : elle est sauvegardée dans le `localStorage` du navigateur, rien n’est envoyé sur un serveur.

## Déployer

Le site est statique : aucun build, aucune dépendance.

- GitHub Pages est configuré sur la branche `main`, à la racine.
- N’importe quel hébergeur statique fonctionne aussi (Netlify Drop, Vercel, Cloudflare Pages…).

## Notes

- Les prix ont été relevés le 27 novembre 2026 et peuvent changer.
- Le site n’est affilié à aucune des marques citées.
- `robots.txt` et la balise `noindex` empêchent l’indexation dans les moteurs de recherche.

Fait main avec du CSS, du café et beaucoup trop d’amour.
