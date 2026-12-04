TeamPilot – prototype 1

CONTENU
- index.html : interface
- app.js : logique et stockage IndexedDB
- manifest.webmanifest : installation PWA
- sw.js : cache hors connexion
- icon-192.png / icon-512.png : icônes

DÉMARRAGE
1. Décompresser ce dossier.
2. Héberger les fichiers sur un hébergement statique HTTPS gratuit (par exemple GitHub Pages).
3. Ouvrir l'adresse publiée dans Safari sur iPhone.
4. Attendre le premier chargement avec Internet.
5. Dans Safari : bouton Partager > Sur l'écran d'accueil > Ajouter.
6. Ouvrir TeamPilot depuis l'écran d'accueil. Après le premier chargement, l'interface peut être mise en cache pour le hors-ligne.

IMPORTANT
- Ce prototype est une première version de test, pas un produit sécurisé pour des données RH confidentielles.
- Les données sont stockées dans IndexedDB du navigateur/app web sur l'appareil.
- Exporter régulièrement une sauvegarde JSON depuis Réglages.
- Le calcul actuel : points positifs / (points positifs + points négatifs) × 100. Les actions neutres ne comptent pas.
- La suppression d'un collaborateur n'est pas proposée ; l'archivage conserve l'historique.
- Pour iPhone, le mode hors connexion PWA nécessite une première publication sur une origine HTTPS et un premier chargement en ligne.
