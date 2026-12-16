XENYX INFINYX PRIME — SCAFFOLD DYNAMIQUE
========================================

Technologies
- React + TypeScript + Vite (interface dynamique)
- Cloudflare Worker (API serveur)
- Supabase (Postgres, Auth et stockage à configurer)
- CSS animé, responsive, univers robot/vaisseaux/hologrammes
- Pages dans l'application : Accueil, Boutique, Premium, Contact, Espace client

PRÉREQUIS
Node.js LTS, un compte Cloudflare et un projet Supabase.

1) SUPABASE
- Ouvrir le projet Supabase.
- Aller dans SQL Editor, coller puis exécuter migrations/001_schema.sql.
- Dans Project Settings > API, copier l'URL du projet et la clé publishable (ou anon).
- Créer le fichier .env à partir de .env.example et remplir VITE_SUPABASE_ANON_KEY.
- Activer Email dans Authentication > Providers si nécessaire.
- Créer un bucket Storage nommé product-images si vous voulez ajouter l'import de photos ensuite.

2) INSTALLER ET TESTER
npm install
npm run dev

3) CONFIGURER CLOUDFLARE
- Garder wrangler.toml à la racine du dépôt.
- Ajouter les secrets Worker (Dashboard > Worker > Settings > Variables and Secrets) :
  SUPABASE_SERVICE_ROLE_KEY = clé service_role Supabase (SECRET, jamais dans le frontend)
  ADMIN_PASSWORD = mot de passe administrateur fort (SECRET)
- Ne jamais mettre la service_role dans .env côté navigateur ni dans GitHub.
- Déployer : npm run deploy

4) ADMIN / PRODUITS
L'API de lecture publique GET /api/products est câblée.
L'API d'administration accepte :
POST /api/admin/login { "password": "..." }
POST /api/admin/products (Authorization: Bearer <token>) avec name, description, price, category, image_url, is_active
PUT /api/admin/products?id=<uuid>
DELETE /api/admin/products?id=<uuid>

LIMITES À LIRE
- Ceci est un socle dynamique fonctionnel à configurer, pas une boutique prête à encaisser des paiements.
- Le jeton admin simplifié reprend le secret administrateur comme bearer token : à durcir avant une mise en production (sessions signées/expiration, limitation de tentatives, journalisation).
- L'interface d'administration graphique, panier persistant, commandes, paiement, envoi d'e-mails, import Storage des photos et règles complètes de sécurité sont des étapes suivantes.
- Les pages clients utilisent Supabase Auth. Pour les commandes, ajouter des politiques RLS et vérifier les utilisateurs côté serveur.
- Le sélecteur de langues propose plusieurs langues; les traductions de l'interface sont intégrées pour français, anglais, espagnol et créole haïtien. Les autres choix nécessitent l'ajout des traductions correspondantes.
- Les animations sont CSS/éléments visuels. Le robot illustratif est un emoji provisoire; remplacer par un modèle 3D GLB pour une animation 3D réelle.
