AnarcosyndicalismeBOOK is a self-hosted, federated digital library CMS designed for sharing activist libertarian documents in 42 languages.

### Core Features

- **Federated Peer Libraries (OAI-PMH 2.0)**: Built-in OAI-PMH provider and decentralized harvester (`MoissonOai`) to interconnect peer libraries, with dedicated human review queue in administration and a public partner catalog (`/bibliotheques-amies.php`).
- **Online Reading**: PDF and EPUB reader with full-screen mode and offline support.
- **File Upload and Management**: TXT, PDF and EPUB support with bulk drag-and-drop import.
- **Calibre, Wikisource, Ghost & RSS/Atom Import**: Import from Calibre (`metadata.db` or OPDS), Wikisource, Ghost CMS or any RSS/Atom feed with item-by-item error handling and automatic remote PDF linking.
- **Search & Organization**: Full-text search by title, author and content, thematic categories, favorites and personal reading list.
- **PWA & Offline Mode**: Installable Progressive Web App with strict offline HTML sanitization and zero external CDN dependencies.
- **Accessibility Widget**: Dyslexia-friendly mode, high contrast and text resizing.
- **Multilingual (42 languages)**: Complete interface and integrated documentation translated across 42 languages.
- **CAP Captcha (0.1.62)**: Privacy-hardened proof-of-work captcha widget with format 2 instrumentation.
- **Signed & Dual-Channel Updates**: Ed25519 cryptographically signed one-click updates with isolated Stable/LTS and Beta channels.
- **Syndication & Sharing**: RSS feed, dynamic XML sitemap and social sharing (Mastodon, Bluesky, etc.).
- **Security Hardening**: Anti-SSRF and anti-XXE protection on the OAI harvester, strict UTF-8 cleaning, `data-call` allowlist and immediate admin session invalidation on password reset.
