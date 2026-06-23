# Atlas Leather — E-commerce Premium

> Maroquinerie artisanale marocaine · Next.js 15 · Supabase · Stripe · PayPal · Framer Motion

---

## Stack technique

| Couche | Technologie |
|---|---|
| Framework | Next.js 15 (App Router, Turbopack) |
| Langage | TypeScript 5.7 strict |
| Style | Tailwind CSS 3.4 + design system custom |
| Animations | Framer Motion 11 |
| Base de données | Supabase (PostgreSQL + Auth + Storage) |
| Paiements | Stripe · PayPal · COD (à la livraison) |
| État global | Zustand (panier + wishlist, persistés localStorage) |
| Formulaires | React Hook Form + Zod |
| Fonts | Fraunces (serif) + Inter (sans) via Google Fonts |
| Déploiement | Vercel |

---

## Installation locale

### Prérequis

- Node.js ≥ 20
- npm ≥ 10
- Compte Supabase (gratuit)
- Compte Stripe (mode test)
- Compte PayPal Developer (sandbox)

### 1. Cloner et installer

```bash
git clone <votre-repo>
cd atlas-leather
npm install
```

### 2. Variables d'environnement

```bash
cp .env.example .env.local
```

Ouvrez `.env.local` et remplissez **toutes** les variables :

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# PayPal
NEXT_PUBLIC_PAYPAL_CLIENT_ID=...
PAYPAL_CLIENT_SECRET=...
PAYPAL_ENV=sandbox

# Site
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

### 3. Base de données Supabase

Dans votre dashboard Supabase → **SQL Editor**, exécutez dans l'ordre :

```
supabase/migrations/001_initial_schema.sql
supabase/migrations/002_rls_policies.sql
supabase/migrations/003_seed_data.sql
```

> Ou avec la CLI Supabase :
> ```bash
> supabase db push
> ```

### 4. Lancer en développement

```bash
npm run dev
```

Accédez à [http://localhost:3000](http://localhost:3000)

---

## Architecture du projet

```
atlas-leather/
├── src/
│   ├── app/
│   │   ├── (shop)/
│   │   │   ├── boutique/          ← Page boutique avec filtres
│   │   │   ├── produit/[slug]/    ← Fiche produit
│   │   │   ├── panier/            ← Panier
│   │   │   ├── paiement/          ← Checkout (Stripe / PayPal / COD)
│   │   │   └── commande-confirmee/
│   │   ├── (marketing)/
│   │   │   ├── histoire/          ← Page storytelling
│   │   │   ├── blog/              ← Liste articles
│   │   │   ├── blog/[slug]/       ← Article
│   │   │   └── contact/
│   │   ├── (account)/
│   │   │   └── compte/            ← Dashboard client, commandes, wishlist
│   │   ├── (auth)/
│   │   │   ├── connexion/
│   │   │   └── inscription/
│   │   └── api/
│   │       ├── checkout/stripe/   ← Création session Stripe
│   │       ├── checkout/paypal/   ← Création commande PayPal
│   │       ├── checkout/cod/      ← Paiement à la livraison
│   │       ├── webhooks/stripe/   ← Réception événements Stripe
│   │       ├── auth/signout/
│   │       ├── newsletter/
│   │       ├── contact/
│   │       └── products/
│   ├── components/
│   │   ├── layout/               ← Header, Footer
│   │   ├── home/                 ← Hero, Catégories, FeaturedProducts, etc.
│   │   ├── shop/                 ← Filtres boutique
│   │   ├── product/              ← ProductDetail, RelatedProducts
│   │   ├── cart/                 ← CartDrawer
│   │   └── shared/               ← ProductCard (réutilisable)
│   ├── lib/
│   │   ├── supabase/             ← client.ts (navigateur) + server.ts
│   │   └── utils.ts              ← cn, formatPrice, calculateShipping…
│   ├── store/
│   │   ├── cart.store.ts         ← Zustand panier
│   │   └── wishlist.store.ts     ← Zustand wishlist
│   ├── types/
│   │   └── index.ts              ← Types métier (Product, Order, etc.)
│   ├── data/
│   │   └── products.ts           ← Données demo (fallback sans DB)
│   └── middleware.ts             ← Protection routes + refresh session
├── supabase/
│   └── migrations/               ← SQL (schéma, RLS, seed)
├── public/
│   └── images/                   ← Placeholders (remplacer par vos photos)
├── tailwind.config.ts            ← Design system complet
├── next.config.js
└── .env.example
```

---

## Déploiement sur Vercel

### Étape 1 — Push sur GitHub

```bash
git init
git add .
git commit -m "feat: init Atlas Leather e-commerce"
git remote add origin https://github.com/votre-compte/atlas-leather.git
git push -u origin main
```

### Étape 2 — Créer le projet sur Vercel

1. Aller sur [vercel.com/new](https://vercel.com/new)
2. Importer le dépôt GitHub
3. Framework : **Next.js** (détecté automatiquement)
4. Cliquer **Deploy** — un premier build s'exécutera (il échouera si les variables ne sont pas configurées)

### Étape 3 — Variables d'environnement sur Vercel

Dans **Vercel → Settings → Environment Variables**, ajoutez toutes les variables de `.env.example` avec vos valeurs de production :

| Variable | Valeur |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Votre URL Supabase |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Clé publique Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | ⚠️ Secret — ne jamais exposer côté client |
| `STRIPE_SECRET_KEY` | `sk_live_...` (production) |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | `pk_live_...` |
| `STRIPE_WEBHOOK_SECRET` | Généré à l'étape suivante |
| `NEXT_PUBLIC_PAYPAL_CLIENT_ID` | Client ID PayPal Live |
| `PAYPAL_CLIENT_SECRET` | ⚠️ Secret PayPal |
| `PAYPAL_ENV` | `production` |
| `NEXT_PUBLIC_SITE_URL` | `https://atlasleather.ma` |

### Étape 4 — Configurer le webhook Stripe

1. Dans Stripe Dashboard → **Webhooks → Add endpoint**
2. URL : `https://atlasleather.ma/api/webhooks/stripe`
3. Événements : `checkout.session.completed`
4. Copier le **Signing Secret** → renseigner dans `STRIPE_WEBHOOK_SECRET` sur Vercel

### Étape 5 — Domaine personnalisé

Dans Vercel → **Settings → Domains** → Ajouter `atlasleather.ma`

Configurer les DNS chez votre registrar :
```
Type A     @    76.76.21.21
Type CNAME www  cname.vercel-dns.com
```

### Étape 6 — Redéployer

```bash
git commit --allow-empty -m "trigger: redeploy with env vars"
git push
```

---

## Ajouter vos photos de produits

Remplacez les URLs Unsplash dans `src/data/products.ts` par vos vraies images :

1. Uploadez vos photos dans **Supabase Storage → Bucket `products`** (public)
2. L'URL sera `https://xxxx.supabase.co/storage/v1/object/public/products/nom-fichier.jpg`
3. Mettez à jour les champs `images` dans `products.ts` ou directement en DB via Supabase Studio

---

## Passage en production Stripe

1. Remplacer les clés `pk_test_` / `sk_test_` par `pk_live_` / `sk_live_`
2. Recréer le webhook avec l'URL de production
3. Changer `PAYPAL_ENV=production`

---

## Commandes utiles

```bash
npm run dev          # Développement avec Turbopack
npm run build        # Build de production
npm run start        # Serveur de production
npm run type-check   # Vérification TypeScript sans compilation
npm run lint         # ESLint
npm run db:types     # Régénère les types TypeScript depuis Supabase
```

---

## Personnalisation rapide

### Couleurs
Modifier `tailwind.config.ts` → section `colors` → ajuster `cream`, `leather`, `gold`.

### Typographie
Modifier `src/app/layout.tsx` → remplacer `Fraunces` par une autre Google Font serif.

### Produits
- **Mode démo** : éditer `src/data/products.ts`
- **Mode production** : insérer via Supabase Studio ou l'API → `POST /api/products`

### Frais de livraison
Modifier `src/lib/utils.ts` → fonction `calculateShipping`.

---

## Support

- Documentation Next.js : [nextjs.org/docs](https://nextjs.org/docs)
- Documentation Supabase : [supabase.com/docs](https://supabase.com/docs)
- Documentation Stripe : [stripe.com/docs](https://stripe.com/docs)
- Documentation Framer Motion : [motion.dev](https://motion.dev)

---

*Atlas Leather — Façonné à Casablanca, livré dans le monde entier.*
