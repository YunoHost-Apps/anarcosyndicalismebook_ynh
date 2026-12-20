AnarcosyndicalismeBOOK est un CMS de bibliothèque numérique fédérée et auto-hébergée, conçu pour le partage de documents militants libertaires dans 42 langues.

### Fonctionnalités principales

- **Fédération de bibliothèques amies (OAI-PMH 2.0)** : Fournisseur OAI-PMH intégré et moissonneur décentralisé (`MoissonOai`) permettant d'interconnecter d'autres bibliothèques, avec file de relecture humaine en administration et page publique des bibliothèques amies (`/bibliotheques-amies.php`).
- **Lecture en ligne** : Liseuse PDF et EPUB avec mode plein écran et prise en charge hors-ligne.
- **Upload et gestion** : Prise en charge des fichiers TXT, PDF et EPUB avec import en masse par glisser-déposer.
- **Imports Calibre, Wikisource, Ghost et RSS/Atom** : Import depuis Calibre (`metadata.db` ou serveur OPDS), Wikisource, Ghost CMS ou tout flux RSS/Atom, avec gestion d'erreur par article et téléchargement/liaison automatique des PDF distants.
- **Recherche et organisation** : Recherche par titre, auteur et contenu, catégories thématiques, favoris et liste de lecture personnelle.
- **PWA et mode hors-ligne** : Application web progressive installable avec assainissement strict du HTML hors-ligne et zéro dépendance CDN externe.
- **Widget d'accessibilité** : Mode dyslexie, contrastes élevés et ajustement de la taille des textes.
- **Multilingue (42 langues)** : Interface complète et documentation intégrée traduites dans 42 langues.
- **Captcha CAP (0.1.62)** : Widget de preuve de travail respectueux de la vie privée avec instrumentation format 2.
- **Mises à jour signées et bicanales** : Mises à jour en un clic signées en Ed25519 avec canaux Stable/LTS et Bêta isolés.
- **Syndication et partage** : Flux RSS, sitemap XML dynamique et partage social (Mastodon, Bluesky, etc.).
- **Durcissement de sécurité** : Protection anti-SSRF et anti-XXE sur le moissonneur OAI, nettoyage UTF-8 intégral, liste blanche `data-call` et invalidation immédiate des sessions administrateurs lors de la réinitialisation de mot de passe.
