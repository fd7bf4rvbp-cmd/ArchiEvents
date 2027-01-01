# ArchiEvents — instance indépendante

Ce dépôt contient **ArchiEvents**, une application autonome utilisant un projet Supabase distinct de celui d’EventBoard.

## Ressources
- Projet Supabase dédié : `toqnidczajixnrgpqpda` (région `eu-west-1`).
- Hébergement cible : `https://fd7bf4rvbp-cmd.github.io/ArchiEvents/`.
- Dépôt cible : `fd7bf4rvbp-cmd/ArchiEvents`.
- Les clés `sb_publishable_...` dans `index.html` sont publiques ; ne jamais y mettre de clé secrète `service_role`.
- Le site fonctionne avec `index.html`, `formats.js`, `mobile.css`, `manifest.webmanifest`, `icon.svg`, `icon-180.png`.

## Publication GitHub Pages
L'application et son workflow de publication sont déjà sur la branche `main`.

**Activation unique nécessaire :**
1. Ouvrir [GitHub → Settings → Pages](https://github.com/fd7bf4rvbp-cmd/ArchiEvents/settings/pages).
2. Sous **Build and deployment**, sélectionner **Source = GitHub Actions**.
3. Enregistrer si demandé, puis ouvrir [Actions → Publish ArchiEvents](https://github.com/fd7bf4rvbp-cmd/ArchiEvents/actions/workflows/pages.yml).
4. Relancer le workflow en échec (**Re-run jobs**) ou utiliser **Run workflow**.
5. Le site sera alors accessible sur `https://fd7bf4rvbp-cmd.github.io/ArchiEvents/`.

Le workflow `.github/workflows/pages.yml` publie automatiquement les changements envoyés sur `main`. Il ne peut pas activer initialement GitHub Pages avec le jeton automatique fourni par GitHub.

## Authentification indépendante
1. Dans Supabase, ouvrir le projet **ArchiEvents** (`toqnidczajixnrgpqpda`) > **Authentication > URL Configuration**.
2. Renseigner Site URL = `https://fd7bf4rvbp-cmd.github.io/ArchiEvents/`.
3. Ajouter exactement cette adresse aux **Redirect URLs**.
4. Dans **Authentication > Users**, choisir **Add user > Send invitation** pour la première adresse administrateur préautorisée.
5. Après vérification de l'adresse invitée, le compte obtient le rôle **Administrateur** dans la nouvelle base. Le mot de passe et Authenticator sont ensuite configurés dans cette nouvelle application.
6. Les éditeurs sont ensuite invités depuis l'onglet Administration de l'application.

L'ancienne connexion EventBoard ne permet pas de se connecter ici. Le mot de passe du nouveau compte doit être défini lors de l'invitation.

## Projets et données
La nouvelle base est vide et ne contient aucune table EventBoard. L'ancien projet ArchiEvents identifié dans le projet Supabase partagé est un synoptique vierge ; il reste inchangé dans l'ancien projet. Vous pouvez l'exporter en JSON, puis l'importer sur ce site si nécessaire.

Ne pas supprimer l'ancien dossier `EventsOutils/ae` ni modifier le projet Supabase EventBoard. L'ancien site reste une solution de repli pendant la transition.

## Sécurité
- RLS sur toutes les tables `archi_*`.
- Authenticator obligatoire pour les administrateurs, facultatif pour les éditeurs.
- Chaque utilisateur ne voit que ses projets et ceux explicitement partagés.
- Partages lecture seule ou modification, révocables par le propriétaire.
- Fonctions `archi-admin` et `archi-share` déployées dans le nouveau projet.
