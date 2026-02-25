# 🌿 Ferme Saveur Nature — Site Web Production-Ready

Site web moderne pour ferme avicole, construit avec **Next.js 14 App Router**, **TypeScript strict** et **Tailwind CSS**.

## ✨ Fonctionnalités

- ✅ Next.js 14 App Router + TypeScript strict
- ✅ Design africain moderne premium (Vert #1F7A63, Jaune #F5C518, Rouge #C0392B)
- ✅ Navbar sticky avec transitions transparentes
- ✅ Animations scroll (IntersectionObserver)
- ✅ Hero immersif avec statistiques
- ✅ Bouton WhatsApp flottant animé
- ✅ Pages: Accueil, Produits, Restauration, Services, Galerie, Contact
- ✅ Formulaire de contact → WhatsApp direct
- ✅ SEO metadata par page
- ✅ Composants réutilisables
- ✅ 100% responsive mobile
- ✅ 404 page personnalisée

---

## 🚀 Installation & Démarrage

### Prérequis
- Node.js 18.17+ 
- npm ou yarn ou pnpm

### 1. Cloner / extraire le projet
```bash
cd ferme-saveur-nature
```

### 2. Installer les dépendances
```bash
npm install
# ou
yarn install
# ou
pnpm install
```

### 3. Lancer en développement
```bash
npm run dev
```
Ouvrir [http://localhost:3000](http://localhost:3000)

### 4. Build production
```bash
npm run build
npm start
```

---

## 📁 Structure du Projet

```
ferme-saveur-nature/
├── src/
│   ├── app/
│   │   ├── layout.tsx          # Root layout + metadata globales
│   │   ├── page.tsx            # Page d'accueil
│   │   ├── loading.tsx         # Loading state
│   │   ├── not-found.tsx       # Page 404
│   │   ├── produits/
│   │   │   └── page.tsx        # Catalogue produits
│   │   ├── restauration/
│   │   │   └── page.tsx        # Menu restaurant
│   │   ├── services/
│   │   │   └── page.tsx        # Services d'élevage
│   │   ├── galerie/
│   │   │   └── page.tsx        # Galerie photos
│   │   └── contact/
│   │       ├── page.tsx        # Page contact
│   │       └── ContactForm.tsx  # Formulaire client
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Navbar.tsx      # Navigation sticky
│   │   │   └── Footer.tsx      # Pied de page
│   │   ├── sections/
│   │   │   ├── Hero.tsx        # Hero immersif accueil
│   │   │   ├── About.tsx       # Section présentation
│   │   │   ├── FeaturedProducts.tsx # Produits vedettes
│   │   │   ├── Testimonials.tsx    # Avis clients
│   │   │   └── CTAWhatsApp.tsx     # CTA WhatsApp
│   │   └── ui/
│   │       ├── AnimateOnScroll.tsx # Hook animation scroll
│   │       ├── Badge.tsx           # Badge coloré
│   │       ├── SectionHeader.tsx   # En-tête de section
│   │       ├── StarRating.tsx      # Étoiles notation
│   │       └── WhatsAppFloat.tsx   # Bouton flottant
│   └── lib/
│       ├── constants.ts        # Données, config, contenus
│       └── utils.ts            # Fonctions utilitaires
├── tailwind.config.ts          # Config Tailwind + couleurs custom
├── next.config.mjs             # Config Next.js
└── package.json
```

---

## ⚙️ Configuration

### Personnaliser les informations de la ferme
Modifier `src/lib/constants.ts`:

```typescript
export const SITE_CONFIG = {
  name: 'Ferme Saveur Nature',
  phone: '+225 07 00 00 00 00',    // ← Votre numéro
  whatsapp: '22507000000',          // ← Sans le +
  email: 'contact@saveur-nature.ci',
  address: 'Abidjan, Côte d\'Ivoire',
}
```

### Personnaliser les produits et menus
Modifier les tableaux `PRODUCTS`, `MENUS`, `SERVICES` dans `src/lib/constants.ts`.

### Images
Les images utilisent Unsplash. Pour la production, remplacer par vos propres photos dans chaque composant.

---

## 🛠️ Tech Stack

| Technologie | Version | Usage |
|-------------|---------|-------|
| Next.js | 14.2.5 | Framework React + App Router |
| TypeScript | 5.x | Typage strict |
| Tailwind CSS | 3.4.x | Styles utilitaires |
| Lucide React | 0.400 | Icônes |
| clsx | 2.x | Classes conditionnelles |

---

## 📱 Déploiement

### Vercel (recommandé)
```bash
npm i -g vercel
vercel
```

### Build statique
```bash
npm run build
# Deploy .next/ folder
```

---

## 🎨 Palette de couleurs

| Nom | Hex | Usage |
|-----|-----|-------|
| Vert | `#1F7A63` | Couleur principale, CTA |
| Jaune | `#F5C518` | Accents, badges, prix |
| Rouge | `#C0392B` | Restauration, alertes |
| Terre | `#8B6230` | Textes, backgrounds |

