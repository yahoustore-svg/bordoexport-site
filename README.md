# Site vitrine Bordoexport

Site one-page issu de la maquette **Claude Design**, implémenté en HTML/CSS/JS statique. Conçu comme une machine à demandes de devis : tous les CTA mènent au formulaire ou à WhatsApp.

## Fichiers
- `index.html` — structure et contenu (maquette Claude Design)
- `styles.css` — charte graphique complète et responsive (polices Archivo + Hanken Grotesk)
- `image-slot.js` — composant Claude Design pour les images (affiche l'image `src` de secours hors éditeur)
- `assets/bordoexport-logo.png` — logo

## Lancer en local
Ouvrir `index.html` dans un navigateur. Aucune dépendance ni build.

## Fonctionnement des formulaires
- **Formulaire de devis** : le bouton « Recevoir mon devis » compile un message WhatsApp pré-rempli (type, destination, ramassage, nom, téléphone) et ouvre le chat. Zéro backend.
- **Suivi de colis** : ouvre WhatsApp avec la référence saisie.
- Numéro WhatsApp : `+33 6 15 58 47 76` (`33615584776`), centralisé dans la balise `<script>` de `index.html` (constante `WA_NUMBER`) et dans tous les liens `wa.me`.

## ⚠️ À AJUSTER (données business)
1. **Tarifs** — estimations « à partir de ~100 € / ~150 € » (marquées `[À CONFIRMER]` dans la base). À valider.
2. **Calendrier des départs** — dates en dur dans `index.html` (18 juin → 16 juil. 2026). À mettre à jour régulièrement.
3. **Témoignages** — 3 avis réalistes mais fictifs (Aïcha M., Koffi S., Patrick E.). À remplacer par de vrais avis.
4. **Statistique hero** — « +2 500 colis livrés » : à confirmer ou ajuster.
5. **Photos** — placeholders Unsplash via `image-slot`. À remplacer par les vraies photos Bordoexport (déposables directement dans l'éditeur Claude Design, ou en changeant l'attribut `src`).
6. **Email / entrepôt** — `contact@bordoexport.fr` et « entrepôt Bruges (33520) » : à confirmer.
7. **Instagram** — `instagram.com/bordoexport` à vérifier.

## Déploiement
- Repo GitHub : `yahoustore-svg/bordoexport-site`
- En ligne (GitHub Pages) : https://yahoustore-svg.github.io/bordoexport-site/
- Pour Netlify : importer le repo `bordoexport-site` depuis le dashboard Netlify (Add new site → Import from Git).
- Toute modif poussée sur le repo redéploie automatiquement.
