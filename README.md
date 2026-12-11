<p align="center">
  <img src="docs/assets/logo.svg" alt="Logo de Dodojo : une case à cocher rouge en pixel art, avec une coche dorée qui sort du cadre" width="120">
</p>

<p align="center">
  <a href="https://github.com/ouro84/dodojo/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/ouro84/dodojo/ci.yml?event=pull_request&label=CI" alt="CI, dernière exécution sur une pull request"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/licence-PolyForm%20Noncommercial-blue" alt="Licence PolyForm Noncommercial 1.0.0"></a>
  <img src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white" alt="Supabase">
</p>

# Dodojo

Dodojo est une app de to-do du jour en pixel art, façon borne d'arcade 16 bits. Chaque tâche que tu ajoutes nourrit le Boss du jour, chaque tâche que tu coches lui inflige des dégâts : une récompense immédiate pour s'attaquer à ce qui traîne. Elle est pensée pour les personnes que les micro-tâches et la charge mentale écrasent.

L'app est en ligne sur [dodojo.vercel.app](https://dodojo.vercel.app), en français, gratuite, et pensée d'abord pour le mobile. Le projet s'appelait « Boss de la Journée » : certains documents du repo gardent ce nom.

## Ce que fait Dodojo

Le Boss du jour représente ce qui traîne encore dans ta tête. Il a autant de HP que tes tâches : 20 par tâche, 10 par sous-tâche (deux niveaux au maximum). Ajouter une tâche le soigne d'autant, cocher une tâche lui inflige ces dégâts. Toi aussi tu as des HP, 100 en tout, et tu n'en perds qu'en laissant traîner : 20 pour un reste reporté, 10 pour une deadline horaire ratée.

- L'Arène : la boucle de combat quotidienne. Tâches et sous-tâches, dictée vocale, drag & drop, deadlines horaires, combo, animations façon écran de versus (héros contre Boss). Le Réveil reprend les restes des jours passés, « Terminer la journée » clôt la journée, et tu peux préparer Demain à l'avance.
- Progression : XP et niveaux, séries de victoires, succès, un roster de 27 Boss qui se renouvellent chaque jour.
- Le Marché Noir : des héros à débloquer (sept à ce jour) et leurs tenues, avec l'or gagné en combat.
- Le Vestiaire : ton profil, le réglage du ton (Volume Intérieur, de doux à brut), le Mode Entraînement (tâches récurrentes), le Tableau de Chasse (tes statistiques), Le Guide (les articles d'aide), Les Artisans (les crédits des assets), l'export et la suppression de ton compte.
- Intégrations : PWA installable, notifications push, Siri et un serveur MCP pour Gemini (détail plus bas).

Le [CHANGELOG](CHANGELOG.md) donne le détail complet.

## Créer un compte

Tout le monde peut s'inscrire sur [dodojo.vercel.app](https://dodojo.vercel.app) avec une adresse e-mail et un mot de passe de 8 caractères au moins. Le code ne prévoit ni invitation ni liste d'attente, et l'inscription n'attend aucune confirmation par mail : tu arrives directement sur le choix du pseudo et du héros.

Tes données sont stockées dans Supabase. Tu peux les exporter et supprimer ton compte toi-même depuis ton profil. Tu peux aussi l'installer à l'écran d'accueil : Chrome sur Android propose un bouton « Installer Dodojo » dans Le Vestiaire, et sur iPhone c'est Safari, Partager puis « Sur l'écran d'accueil ».

## Intégrations

- PWA : Dodojo s'installe comme une app, avec une page hors ligne, et propose une mise à jour quand une nouvelle version est prête.
- Notifications push : un rappel à 17h30 (heure locale) si ton Boss est encore vivant et ta journée pas clôturée, et des rappels avant l'heure limite d'une tâche, réglables. Les envois passent par Web Push et sont planifiés avec Inngest.
- Siri : un raccourci iOS envoie la tâche que tu dictes à un webhook de Dodojo, avec un token personnel que tu génères dans Le Vestiaire. Seul son hash est stocké.
- Gemini, par un serveur MCP : Dodojo expose un serveur MCP (`/api/mcp`) protégé par son propre serveur OAuth 2.1, avec PKCE obligatoire et des droits (scopes) affichés avant que tu autorises. Un assistant IA connecté peut lire tes tâches, ton Boss, ta série et ta progression, ajouter ou cocher des tâches, poser une deadline, déplacer une tâche à demain et changer de héros. Il ne peut pas dépenser ton or. Gemini était le client visé. D'après l'issue #104 (voir [docs/INCIDENTS.md](docs/INCIDENTS.md)), sa connexion n'était pas disponible dans l'EEE, côté Google.

[Atrium](https://github.com/ouro84/atrium), un autre projet perso (un gestionnaire de projets en cartes à collectionner), se connecte à Dodojo par ce même OAuth. D'après son README, il envoie une quête vers Dodojo depuis une fiche et récupère les coches chaque soir.

## Démarrage

Il te faut Node.js 22 ou plus récent (la CI et Vercel tournent sur Node 24), npm, et un projet [Supabase](https://supabase.com).

```bash
git clone https://github.com/ouro84/dodojo.git
cd dodojo
npm install
cp .env.example .env.local
```

1. Crée un projet Supabase et renseigne `NEXT_PUBLIC_SUPABASE_URL` et `NEXT_PUBLIC_KEY_SUPABASE` dans `.env.local` (Project Settings, API).
2. Applique les migrations de `supabase/migrations/` à ton projet avec le CLI Supabase : `npx supabase link --project-ref <ref>` puis `npx supabase db push`.
3. Dans les réglages Auth de ton projet Supabase, désactive « Confirm email » : l'inscription crée la session directement, sans mail de confirmation.
4. Lance l'app.

```bash
npm run dev
```

Ouvre [http://localhost:3000](http://localhost:3000).

Les variables d'environnement sont toutes décrites dans `.env.example`. Les deux premières suffisent pour construire l'app (c'est ce que fait la CI). Les autres servent à une fonctionnalité précise :

| Variable | Rôle |
|----------|------|
| `NEXT_PRIVATE_KEY_SUPABASE` | clé service-role, côté serveur seulement : webhook Siri, serveur MCP et OAuth, rappels push, suppression de compte |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` | notifications push (clés générées avec `npx web-push generate-vapid-keys`) |
| `INNGEST_APP_ID`, `INNGEST_SIGNING_KEY`, `INNGEST_EVENT_KEY` | planification des rappels avec Inngest ; la clé de signature est obligatoire en production |
| `NOTION_TOKEN` | optionnelle : synchronise Le Guide depuis Notion au build. Sans elle, les articles déjà présents dans `content/guide/` sont conservés |
| `E2E_*` | comptes des tests e2e (voir [CONTRIBUTING.md](CONTRIBUTING.md)) |

Commandes utiles :

```bash
npm run test    # Vitest
npm run lint    # ESLint
npm run build   # build de production
npm run e2e     # Playwright
```

Playwright démarre lui-même un serveur de production. Il lui faut un backend Supabase réel et un `.env.local` avec les comptes e2e : la procédure complète, avec les vérifications à passer avant une pull request, est dans [CONTRIBUTING.md](CONTRIBUTING.md).

## Stack

- Next.js 16 (App Router), React 19, TypeScript en mode strict
- Supabase : PostgreSQL, Auth, politiques RLS
- Tailwind CSS v4
- Serwist pour le service worker (PWA), Web Push, Inngest pour la planification
- dnd-kit pour le drag & drop, Embla pour le carrousel de tenues
- Vitest et Playwright pour les tests
- Vercel pour l'hébergement, avec déploiement automatique sur `main`

## Documentation

| Fichier | Contenu |
|---------|---------|
| [CHANGELOG.md](CHANGELOG.md) | les changements par version |
| [CONTRIBUTING.md](CONTRIBUTING.md) | la procédure de contribution : vérifications locales, CI, format des commits |
| [SPECS_FONCTIONNELLES.md](SPECS_FONCTIONNELLES.md) | les User Stories et les règles métier |
| [ADR.md](ADR.md) | les choix technologiques |
| [PRODUCT.md](PRODUCT.md) | le contexte produit : public visé, ton, principes de design |
| [DESIGN.md](DESIGN.md) | le système de design |
| [PARCOURS_UTILISATEURS.md](PARCOURS_UTILISATEURS.md) | la carte des écrans et les parcours testés en e2e |
| [ASSETS.md](ASSETS.md) | les packs d'assets tiers et leurs licences |
| [docs/INCIDENTS.md](docs/INCIDENTS.md) | les post-mortems clos |
| [CLAUDE.md](CLAUDE.md), [AGENTS.md](AGENTS.md) | les consignes de l'agent de code (Claude Code) qui aide à développer le projet : contexte, conventions, pièges connus. Ils servent aussi de mémoire technique |

## Assets tiers

Les sprites des héros et des Boss, les décors, les icônes de l'interface et la police viennent de packs de tiers (CraftPix, Raven Fantasy Icons, BoldPixels, des auteurs non identifiés). La licence du code ne les couvre pas : chaque pack garde ses propres conditions. [ASSETS.md](ASSETS.md) les recense et la page Les Artisans de l'app les crédite. Plusieurs packs n'ont pas de licence documentée dans le repo, et ASSETS.md comme `lib/credits.ts` recommandent de vérifier leurs conditions avant tout usage commercial. Si tu réutilises le code, contrôle ou remplace les fichiers de `public/sprites`, `public/backgrounds`, `public/icons/ui` et `public/fonts`.

## Avertissement

Dodojo est un projet perso, fourni tel quel : sa disponibilité continue n'est pas garantie (voir les CGU dans l'app). L'or gagné en jouant n'a aucune valeur réelle et aucun paiement n'existe dans l'app à ce jour.

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE.md) : tu peux utiliser, modifier et partager le code à des fins non commerciales. Toute utilisation commerciale est interdite. Les assets tiers suivent leurs propres licences (voir plus haut).
