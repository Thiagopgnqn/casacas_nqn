# Arquitectura del proyecto

Documento técnico para comprender la estructura, contratos, flujos de negocio, despliegue y deuda técnica de esta tienda online de venta mayorista y minorista de calzado, sin necesidad de acceder al código fuente.

> **Nota de privacidad:** Este documento omite deliberadamente claves, secretos, contraseñas, teléfonos, direcciones físicas, correos electrónicos y usuarios de redes sociales (tanto reales como de prueba). Donde corresponde, se indica el archivo o variable de entorno donde se configuran.

---

## 1. Visión general y arquitectura de alto nivel

El proyecto es un **monorepo ligero en ES Modules (`"type": "module"`)**, sin workspaces npm formales: los scripts en `package.json` de la raíz delegan en los paquetes internos mediante `npm --prefix frontend` y `npm --prefix backend`.

Se divide en tres bloques principales:

1. **`frontend/`**: Single Page Application (SPA) en React 18 + Vite + Tailwind CSS. Habla con la API REST mediante Axios (`frontend/src/api/client.js`). Si `VITE_DEMO_MODE=true`, reemplaza el transporte HTTP por un adaptador client-side (`frontend/src/api/demo/demoAdapter.js`) que simula todo el backend en el navegador con persistencia en `localStorage`.
2. **`backend/`**: API REST en Express 4 + Prisma 5 + PostgreSQL 16. Gestiona autenticación JWT (access + refresh), catálogo con variantes color × talle, motor de promociones/cupones, cotización autoritativa de carrito, creación transaccional de pedidos con enlace de WhatsApp, subida de imágenes a Cloudinary, newsletter y auditoría de precios/métricas.
3. **`packages/pricing-engine/`**: módulo puro en JavaScript ESM sin dependencias externas. Centraliza el cálculo de precios, precio mayorista, promociones, cupones, validación de historial de precios (30 días), estados/temas de campaña, secciones de portada y métricas de marketing.

### Sincronización del motor compartido
El código canónico vive en `packages/pricing-engine/index.js`. Para evitar problemas de resolución en despliegues separados, se mantienen dos copias sincronizadas mediante `scripts/sync-engine.js`:
- `frontend/src/pricing-engine/index.js`
- `backend/src/pricing-engine/index.js`

Comandos: `npm run sync:engine` (copia) y `npm run sync:engine:check` (verifica igualdad exacta y falla con código 1 si hay diferencias).

### Convenciones transversales
- **Moneda**: Pesos Argentinos (`ARS`), redondeados siempre a enteros sin centavos (`roundARS`).
- **Zona horaria de referencia**: `America/Argentina/Cordoba`.
- **Cierre de compra**: sin pasarela de pago online. El pedido se registra (PostgreSQL o `localStorage` en demo), descuenta stock y genera un enlace `https://wa.me/...` con el detalle formateado para coordinar pago y entrega por WhatsApp.

```text
[Navegador / SPA React]
        │
        ├── VITE_DEMO_MODE=true  ──► demoAdapter.js ──► localStorage + demo-data.json
        │                            (usa frontend/src/pricing-engine/index.js)
        │
        └── VITE_DEMO_MODE=false ──► HTTP (/api/*)  ──► Express (backend/src/index.js)
                                                          ├── backend/src/pricing-engine/index.js
                                                          ├── Prisma Client ──► PostgreSQL 16
                                                          ├── Cloudinary (subida de fotos)
                                                          ├── Meta CAPI (opcional, server-side)
                                                          └── Fallback lectura ──► catalog-snapshot.json
```

---

## 2. Stack tecnológico con versiones

Versiones tomadas directamente de `package.json`, `frontend/package.json`, `backend/package.json`, `packages/pricing-engine/package.json` y `docker-compose.yml`.

### Raíz (`package.json`)
| Dependencia | Versión | Rol |
|-------------|---------|-----|
| `vitest` | `^5.0.5` | Runner de tests unitarios y de integración |
| `jsdom` | `^30.1.3` | Entorno DOM para tests de frontend |

### Frontend (`frontend/package.json`)
| Tipo | Dependencia | Versión | Rol |
|------|-------------|---------|-----|
| Runtime | `react` | `^18.2.0` | Librería de UI |
| Runtime | `react-dom` | `^18.2.0` | Renderizado DOM |
| Runtime | `react-router-dom` | `^6.18.0` | Enrutado SPA |
| Runtime | `axios` | `^1.6.0` | Cliente HTTP e interceptor de refresh JWT / demo adapter |
| Runtime | `react-icons` | `^4.11.0` | Iconografía (`fi`, `fa`) |
| Runtime | `qrcode` | `^1.5.4` | Generación de QR para compartir campañas |
| Dev/Build | `vite` | `^4.4.5` | Servidor de desarrollo, proxy `/api` y bundler |
| Dev/Build | `@vitejs/plugin-react` | `^4.0.3` | Transformación JSX/Fast Refresh |
| Dev/Build | `tailwindcss` | `^3.3.5` | Estilos utilitarios |
| Dev/Build | `@tailwindcss/forms` | `^0.5.6` | Reset/estilos base de formularios |
| Dev/Build | `postcss` | `^8.4.31` | Pipeline CSS |
| Dev/Build | `autoprefixer` | `^10.4.16` | Prefijos CSS |
| Dev/Build | `sharp` | `^0.35.5` | Optimización de imágenes a WebP y generación de favicons/OG |
| Dev/Build | `eslint` | `^8.45.0` | Linter JS/JSX |
| Dev/Build | `eslint-plugin-react` | `^7.32.2` | Reglas ESLint para React |
| Dev/Build | `eslint-plugin-react-hooks` | `^4.6.0` | Reglas ESLint para hooks |
| Dev/Build | `eslint-plugin-react-refresh` | `^0.4.3` | Reglas para Fast Refresh |
| Dev/Build | `jsdom` | `^30.1.3` | Entorno DOM para tests |

### Backend (`backend/package.json`)
| Tipo | Dependencia | Versión | Rol |
|------|-------------|---------|-----|
| Runtime | `express` | `^4.18.3` | Servidor HTTP y enrutado REST |
| Runtime | `@prisma/client` | `^5.10.2` | ORM cliente para PostgreSQL |
| Runtime | `zod` | `^3.22.4` | Validación de payloads de entrada |
| Runtime | `jsonwebtoken` | `^9.0.2` | Firma y verificación de JWT access/refresh |
| Runtime | `bcryptjs` | `^2.4.3` | Hashing de contraseñas |
| Runtime | `helmet` | `^7.1.0` | Cabeceras HTTP de seguridad |
| Runtime | `cors` | `^2.8.5` | Control de orígenes CORS |
| Runtime | `morgan` | `^1.10.0` | Logging HTTP (`dev`) |
| Runtime | `express-rate-limit` | `^7.2.0` | Rate limiting en auth y cotización de carrito |
| Runtime | `dotenv` | `^16.4.5` | Carga de variables de entorno `.env` |
| Runtime | `multer` | `^1.4.5-lts.1` | Recepción de archivos multipart |
| Runtime | `cloudinary` | `^1.41.3` | SDK de almacenamiento de imágenes en la nube |
| Runtime | `multer-storage-cloudinary` | `^4.0.0` | Adaptador de almacenamiento de Multer hacia Cloudinary |
| Dev | `prisma` | `^5.10.2` | CLI de migraciones, generación de cliente y Studio |

### Motor compartido (`packages/pricing-engine/package.json`) y Base de datos
- `@paola-calzados/pricing-engine` `1.0.0`: JavaScript puro ESM, **sin dependencias de runtime**.
- Base de datos local (`docker-compose.yml`): imagen `postgres:16-alpine`.

---

## 3. Árbol de carpetas comentado

```text
./
├── .env.example                    # Plantilla de variables de entorno del backend
├── .gitignore                      # Exclusiones de git (incluye .env.* y node_modules)
├── AGENTS.md                       # Reglas de UI y diseño para agentes
├── ARQUITECTURA.md                 # Este documento
├── DESIGN.md                       # Guía visual y de sistema de diseño
├── IMAGENES-PENDIENTES.md          # Reporte autogenerado por npm run images:report
├── README.md                       # Documentación general (ver divergencias en sección 11)
├── REVISAR.md                      # Reporte autogenerado por npm run import:catalog
├── catalogo_demo.csv               # Catálogo de demostración (precios ficticios)
├── catalogo_paola.csv              # Plantilla base de catálogo principal (3 filas ejemplo)
├── docker-compose.yml              # Servicio PostgreSQL 16 local
├── package.json                    # Scripts raíz y dependencias de Vitest
├── scripts/
│   └── sync-engine.js              # Sincroniza packages/pricing-engine hacia frontend y backend
├── packages/
│   └── pricing-engine/
│       ├── index.js                # Motor canónico de precios, promos, cupones, campañas y métricas
│       ├── package.json            # Metadatos del paquete compartido
│       ├── campaign-portada.test.js
│       ├── marketing-admin.test.js
│       ├── metrics-utm-newsletter.test.js
│       ├── order-integrity.test.js
│       ├── phase2-footwear.test.js
│       ├── pricing-engine.test.js
│       ├── storefront-pricing.test.js
│       └── wholesale-pricing.test.js
├── images-source/                  # Fuentes originales de imágenes (antes de optimizar a WebP)
│   ├── brand/                      # Imágenes de marca opcionales (.gitkeep)
│   └── products/                   # Fotos por {sku_base}-{colorslug}.jpg (.gitkeep)
├── backend/
│   ├── package.json                # Dependencias y scripts Prisma/Node
│   ├── vercel.json                 # [INCOMPLETO] Rewrite SPA genérico (no apto para Express)
│   ├── uploads/                    # Carpeta creada y servida estáticamente en /uploads
│   ├── prisma/
│   │   ├── schema.prisma           # Esquema PostgreSQL (20 modelos)
│   │   ├── seed.js                 # Crea/actualiza usuario ADMIN desde variables de entorno
│   │   ├── catalog-snapshot.json   # Snapshot JSON usado como fallback de solo lectura
│   │   └── migrations/
│   │       ├── migration_lock.toml
│   │       ├── 20261022000000_init_paola/migration.sql
│   │       ├── 20261025000000_marketing_campaigns_pricing/migration.sql
│   │       ├── 20261026000000_campaign_portada_sections/migration.sql
│   │       ├── 20261026010000_metrics_utm_newsletter/migration.sql
│   │       ├── 20261026020000_store_settings/migration.sql
│   │       └── 20261124190000_phase2_footwear_variants/migration.sql
│   ├── scripts/
│   │   ├── catalogParser.js        # Parser CSV, expansión color × talle y validaciones
│   │   ├── import-catalog.js       # Genera snapshot/REVISAR.md y hace upsert en PostgreSQL
│   │   └── seed-price-history.js   # Siembra PriceHistory inicial para productos existentes
│   └── src/
│       ├── index.js                # Entrypoint Express, middlewares globales y montaje /api/*
│       ├── config/
│       │   └── env.js              # Lectura y validación de variables críticas en producción
│       ├── middleware/
│       │   ├── admin.js            # Verifica req.user.role === 'ADMIN'
│       │   ├── auth.js             # auth (obligatorio) y optionalAuth (Bearer JWT)
│       │   ├── errorHandler.js     # Manejador global de errores
│       │   ├── rateLimiter.js      # authLimiter y cartQuoteLimiter
│       │   └── validate.js         # Wrapper de validación Zod
│       ├── pricing-engine/
│       │   └── index.js            # Copia sincronizada de packages/pricing-engine/index.js
│       ├── routes/                 # 16 archivos *.routes.js (uno por recurso API)
│       │   ├── audit.routes.js
│       │   ├── auth.routes.js
│       │   ├── campaign.routes.js
│       │   ├── cart.routes.js
│       │   ├── category.routes.js
│       │   ├── collection.routes.js
│       │   ├── coupon.routes.js
│       │   ├── homeSection.routes.js
│       │   ├── newsletter.routes.js
│       │   ├── order.routes.js
│       │   ├── product.routes.js
│       │   ├── promotion.routes.js
│       │   ├── settings.routes.js  # [BUG CONOCIDO] imports inexistentes de auth.js
│       │   ├── tag.routes.js
│       │   ├── upload.routes.js
│       │   └── user.routes.js
│       ├── controllers/            # Controladores HTTP (15 archivos *.controller.js)
│       │   ├── audit.controller.js
│       │   ├── auth.controller.js
│       │   ├── campaign.controller.js
│       │   ├── cart.controller.js
│       │   ├── category.controller.js
│       │   ├── collection.controller.js
│       │   ├── coupon.controller.js
│       │   ├── homeSection.controller.js
│       │   ├── newsletter.controller.js
│       │   ├── order.controller.js
│       │   ├── product.controller.js
│       │   ├── promotion.controller.js
│       │   ├── settings.controller.js
│       │   ├── tag.controller.js
│       │   └── user.controller.js
│       ├── services/               # Lógica de negocio y acceso Prisma (17 archivos)
│       │   ├── audit.service.js
│       │   ├── auth.service.js
│       │   ├── campaign.service.js
│       │   ├── cart.service.js
│       │   ├── category.service.js
│       │   ├── collection.service.js
│       │   ├── coupon.service.js
│       │   ├── dbState.js          # Flag temporal (60 s) de BD caída para fallback de lectura
│       │   ├── homeSection.service.js
│       │   ├── meta.service.js     # Envío opcional Purchase a Meta CAPI
│       │   ├── newsletter.service.js
│       │   ├── order.service.js    # Transacción de stock, cotización autoritativa y WhatsApp
│       │   ├── product.service.js  # CRUD, filtros/facetas y stock derivado
│       │   ├── promotion.service.js
│       │   ├── settings.service.js # Defaults y persistencia StoreSettings
│       │   ├── tag.service.js
│       │   └── user.service.js
│       ├── validators/             # Esquemas Zod (12 archivos *.validator.js)
│       │   ├── auth.validator.js
│       │   ├── campaign.validator.js
│       │   ├── cart.validator.js
│       │   ├── category.validator.js
│       │   ├── collection.validator.js
│       │   ├── coupon.validator.js
│       │   ├── homeSection.validator.js
│       │   ├── newsletter.validator.js
│       │   ├── order.validator.js
│       │   ├── product.validator.js
│       │   ├── promotion.validator.js
│       │   └── tag.validator.js
│       └── utils/
│           ├── cloudinary.js       # Configuración SDK Cloudinary
│           ├── jwt.js              # Generación/verificación de access y refresh tokens
│           ├── orderNumber.js      # Formateo secuencial de número de pedido
│           └── whatsapp.js         # Constructor de mensaje y URL https://wa.me/...
└── frontend/
    ├── .env.example                # Plantilla de variables de entorno del frontend
    ├── .eslintrc.cjs               # Configuración ESLint
    ├── index.html                  # Documento base SPA
    ├── package.json                # Dependencias y scripts Vite/build/imágenes
    ├── postcss.config.js           # Config PostCSS
    ├── tailwind.config.js          # Tema y tokens de diseño Tailwind
    ├── vercel.json                 # Rewrite SPA hacia /index.html para Vercel
    ├── vite.config.js              # Proxy dev (/api, /uploads), chunks y plugin noindex en demo
    ├── public/
    │   ├── brand/                  # logo-horizontal.svg, logo-vertical.svg
    │   ├── images/brand/           # hero.webp, hero-mobile.webp, og-image.png
    │   ├── images/products/        # WebP optimizados (800px y -thumb 400px) generados
    │   ├── robots.txt              # Reglas SEO (sobrescrito con Disallow: / en build demo)
    │   ├── site.webmanifest        # Manifiesto PWA
    │   ├── sitemap.xml             # Mapa del sitio (eliminado en build demo)
    │   └── og-image.png            # + favicons e íconos android/apple en la misma carpeta
    ├── scripts/
    │   ├── build-brand-images.js   # Genera favicons, íconos PWA y og-image.png
    │   ├── build-demo-data.js      # Compila catalogo_demo.csv -> src/api/demo/demo-data.json
    │   ├── build-images.js         # Convierte images-source/ a WebP y actualiza images-manifest.json
    │   ├── imageFilenameUtils.js   # Normalización de nombres de archivo y dobles extensiones
    │   └── report-images.js        # Genera IMAGENES-PENDIENTES.md
    └── src/
        ├── App.jsx                 # Enrutador público y /admin (lazy loading)
        ├── index.css               # Variables CSS de tema y estilos globales
        ├── main.jsx                # Bootstrap ReactDOM
        ├── api/
        │   ├── client.js           # Axios + Bearer + auto-refresh JWT + switch a demoAdapter
        │   └── demo/
        │       ├── demoAdapter.js      # Backend simulado en navegador (localStorage)
        │       ├── demo-data.json      # Seed generado desde catalogo_demo.csv
        │       └── images-manifest.json # Registro de imágenes estáticas optimizadas
        ├── config/
        │   └── theme.js            # Marca, datos del local, líneas WhatsApp, FAQ, políticas y placeholders
        ├── context/
        │   ├── AuthContext.jsx     # Sesión, login/register/logout, isAdmin
        │   └── CartContext.jsx     # Carrito persistente, cupón, cotización reactiva, drawer y stockIssues
        ├── hooks/
        │   ├── useAuth.js
        │   ├── useCart.js
        │   ├── useProducts.js
        │   └── useSEO.js           # Metadatos dinámicos y noindex en demo
        ├── pricing-engine/
        │   └── index.js            # Copia sincronizada de packages/pricing-engine/index.js
        ├── pages/                  # 13 páginas públicas
        │   ├── CampaignLandingPage.jsx
        │   ├── CartPage.jsx
        │   ├── CatalogPage.jsx
        │   ├── CheckoutPage.jsx
        │   ├── HomePage.jsx
        │   ├── LegalPage.jsx
        │   ├── LoginPage.jsx
        │   ├── NotFoundPage.jsx
        │   ├── OffersPage.jsx
        │   ├── OrderConfirmationPage.jsx
        │   ├── ProductPage.jsx
        │   ├── RegisterPage.jsx
        │   ├── SizeGuidePage.jsx
        │   └── admin/              # 11 pantallas lazy-loaded del panel /admin
        │       ├── CampaignsPage.jsx
        │       ├── CategoriesPage.jsx
        │       ├── CollectionsPage.jsx
        │       ├── CouponsPage.jsx
        │       ├── DashboardPage.jsx
        │       ├── MarketingDashboardPage.jsx
        │       ├── OrdersPage.jsx
        │       ├── PortadaPage.jsx
        │       ├── ProductsPage.jsx
        │       ├── SettingsPage.jsx
        │       └── UsersPage.jsx
        ├── components/
        │   ├── ScrollToTop.jsx
        │   ├── admin/
        │   │   ├── AdminSidebar.jsx
        │   │   ├── InPageCameraDialog.jsx
        │   │   ├── OrderTable.jsx
        │   │   ├── PhotoConfirmDialog.jsx
        │   │   ├── ProductForm.jsx
        │   │   ├── ProductPhotosSection.jsx
        │   │   ├── ProductTable.jsx
        │   │   ├── UserForm.jsx
        │   │   ├── UserTable.jsx
        │   │   └── campaigns/
        │   │       ├── CampaignPresets.js
        │   │       ├── CampaignShareModal.jsx
        │   │       ├── CampaignWizardModal.jsx
        │   │       └── PromotionBuilder.jsx
        │   ├── auth/               # LoginForm.jsx, RegisterForm.jsx
        │   ├── campaign/           # CountdownTimer.jsx
        │   ├── cart/               # CartDrawer.jsx, CartItem.jsx, CartSummary.jsx, WholesaleNotice.jsx
        │   ├── catalog/            # FilterSidebar.jsx, ProductCard.jsx, ProductGrid.jsx, SearchBar.jsx
        │   ├── checkout/           # CheckoutForm.jsx
        │   ├── common/             # ErrorBoundary.jsx (alternativo/adicional)
        │   ├── home/               # DynamicSection.jsx
        │   ├── layout/             # AnnouncementBar.jsx, DemoBanner.jsx, ErrorBoundary.jsx, Footer.jsx, Header.jsx, Layout.jsx, WhatsAppFab.jsx
        │   ├── newsletter/         # NewsletterForm.jsx
        │   └── ui/                 # Badge, BrandLogo, Breadcrumb, Button, Input, Logo, Modal, ProductPlaceholder, Select, Skeleton, Spinner, Toast
        ├── utils/                  # Utilidades de dominio y navegador (13 archivos)
        │   ├── catalogFacets.js
        │   ├── colorSwatches.js
        │   ├── imageProcessor.js
        │   ├── metaPixel.js
        │   ├── orderNumber.js
        │   ├── photoDiagnostics.js
        │   ├── placeholders.js
        │   ├── productBadges.js
        │   ├── productDraft.js
        │   ├── productImages.js
        │   ├── storeSettings.js
        │   ├── utmTracker.js
        │   └── wholesale.js
        └── __tests__/              # 8 suites Vitest del frontend
            ├── buildImages.test.js
            ├── catalogFacets.test.js
            ├── parteC.test.js
            ├── parteE.test.jsx
            ├── parteF.test.jsx
            ├── parteG.test.jsx
            ├── parteH.test.jsx
            └── smoke.test.jsx
```

---

## 4. Modelos de Prisma y sus relaciones

Definidos en `backend/prisma/schema.prisma` (`provider = "postgresql"`). Todos los IDs son `String @id @default(cuid())` salvo `StoreSettings.id`, que es `"default"`. Los estados y tipos se modelan como `String` (no como enums nativos de PostgreSQL).

| # | Modelo | Campos clave, restricciones e índices | Relaciones (`onDelete`) |
|---|--------|---------------------------------------|-------------------------|
| 1 | `User` | `email @unique`, `passwordHash`, `name`, `phone?`, `role` (`CUSTOMER \| ADMIN`, default `CUSTOMER`) | `1:N` `Order`, `1:N` `RefreshToken` |
| 2 | `RefreshToken` | `token @unique`, `userId`, `expiresAt`, `revoked` (default `false`) | `N:1` `User` |
| 3 | `Category` | `name`, `slug @unique`, `parentId?`, `order` | Autorrelación `CategoryHierarchy` `parent`/`children` (`SetNull`), `1:N` `Product` |
| 4 | `Product` | `name`, `description?`, `sku? @unique`, `price` (Decimal), `wholesalePrice?`, `transferPrice?`, `stock` (Int; **derivado** de variantes activas si existen), `imageUrl?`, `badge?`, `brand?`, `categoryId?`, `active`, `soldCount` | `N:1` `Category?` (`SetNull`), `1:N` `ProductVariant`, `1:N` `OrderItem`, `1:N` `PriceHistory`, `1:N` `ProductTag`, `1:N` `CollectionProduct` |
| 5 | `ProductVariant` | `productId`, `sku @unique`, `size`, `color`, `price`, `wholesalePrice?`, `stock`, `active`, **`@@unique([productId, color, size])`** | `N:1` `Product` (`Cascade`), `1:N` `OrderItem`, `1:N` `PriceHistory` |
| 6 | `Campaign` | `name`, `slug @unique`, `status` (`DRAFT \| SCHEDULED \| ACTIVE \| ENDED \| ARCHIVED`), `startsAt?`, `endsAt?`, `priority`, `active`, `headline?`, `subheadline?`, `description?`, `bannerUrl?`, `bannerImage?`, `theme?`, `themeConfig?`, `announcementText?`, `announcementLink?`, `conditionsText?`, `showCountdown`, `landingEnabled`, `seoTitle?`, `seoDescription?`, `views` | `1:N` `Promotion`, `1:N` `Coupon`, `1:N` `OrderItem`, `1:N` `HomeSection` |
| 7 | `Promotion` | `campaignId?`, `name`, `kind` (`PERCENT \| FIXED_AMOUNT \| FIXED_PRICE \| BUY_X_PAY_Y \| BUNDLE_PRICE \| TIERED \| FREE_SHIPPING \| PAYMENT_METHOD`), `value?`, `minQuantity?`, `minOrderAmount?`, `maxDiscountAmount?`, `tiers?` (JSON string), `buyQuantity?`, `payQuantity?`, `bundleSkus?`, `paymentMethod?`, `stackable`, `startsAt?`, `endsAt?`, `active`, `usageLimit?`, `usedCount`, `priority` | `N:1` `Campaign?` (`SetNull`), `1:N` `PromotionTarget`, `1:N` `OrderItem` |
| 8 | `PromotionTarget` | `promotionId`, `targetType` (`PRODUCT \| VARIANT \| CATEGORY \| SUBCATEGORY \| TAG \| COLLECTION \| ALL`), `targetId?`, `excluded`; índices `[promotionId]`, `[targetType, targetId]` | `N:1` `Promotion` (`Cascade`) |
| 9 | `Tag` | `name @unique`, `slug @unique` | `1:N` `ProductTag` |
| 10 | `ProductTag` | `productId`, `tagId`, **`@@unique([productId, tagId])`** | `N:1` `Product` (`Cascade`), `N:1` `Tag` (`Cascade`) |
| 11 | `Collection` | `name`, `slug @unique`, `description?`, `active` | `1:N` `CollectionProduct` |
| 12 | `CollectionProduct` | `collectionId`, `productId`, `order`, **`@@unique([collectionId, productId])`** | `N:1` `Collection` (`Cascade`), `N:1` `Product` (`Cascade`) |
| 13 | `Coupon` | `code @unique`, `kind` (`PERCENT \| FIXED_AMOUNT \| FREE_SHIPPING`), `value`, `minOrderAmount?`, `maxDiscountAmount?`, `startsAt?`, `endsAt?`, `usageLimitTotal?`, `usageLimitPerCustomer?`, `usedCount`, `active`, `campaignId?`, `appliesTo?` (default `"ALL"`), `stackableWithPromotions` | `N:1` `Campaign?` (`SetNull`), `1:N` `CouponRedemption` |
| 14 | `CouponRedemption` | `couponId`, `orderId`, `customerKey`; índice `[couponId, customerKey]` | `N:1` `Coupon` (`Cascade`), `N:1` `Order` (`Cascade`) |
| 15 | `PriceHistory` | `productId`, `variantId?`, `oldPrice`, `newPrice`, `changedAt`, `changedBy?`, `reason?`; índices `[productId, changedAt]`, `[variantId, changedAt]` | `N:1` `Product` (`Cascade`), `N:1` `ProductVariant?` (`SetNull`) |
| 16 | `Order` | `userId?`, `customerName`, `customerPhone`, `customerEmail`, `customerAddress?`, `deliveryMethod` (`PICKUP \| DELIVERY`), `comments?`, `status` (`PENDING \| CONFIRMED \| DELIVERED \| CANCELLED`), `subtotal?`, `couponCode?`, `couponDiscount`, `paymentMethodDiscount`, `shippingDiscount`, `shippingTotal`, `total`, `utm_source?`, `utm_medium?`, `utm_campaign?` | `N:1` `User?`, `1:N` `OrderItem`, `1:N` `CouponRedemption` |
| 17 | `OrderItem` | `orderId`, `productId`, `variantId?`, `variantDescription?`, `quantity`, `originalUnitPrice?`, `discountAmount`, `unitPrice`, `subtotal`, `promotionId?`, `campaignId?` | `N:1` `Order`, `N:1` `Product`, `N:1` `ProductVariant?` (`SetNull`), `N:1` `Promotion?` (`SetNull`), `N:1` `Campaign?` (`SetNull`) |
| 18 | `HomeSection` | `campaignId?`, `type` (`HERO \| CAMPAIGN_BANNER \| PRODUCT_GRID \| CATEGORY_GRID \| COLLECTION \| COUNTDOWN \| TEXT_BLOCK \| BENEFITS \| FAQ \| NEWSLETTER`), `order`, `enabled`, `config?` (JSON string), `startsAt?`, `endsAt?`; índices `[campaignId]`, `[enabled, order]` | `N:1` `Campaign?` (`Cascade`) |
| 19 | `NewsletterSubscriber` | `email @unique`, `consentGiven`, `consentDate`, `active`, `unsubscribedAt?`; índice `[active]` | — |
| 20 | `StoreSettings` | `id` (`"default"`), `shippingCost` (default `4500`), `freeShippingThreshold` (default `45000`), `freePickupEnabled`, `transferDiscountPercent` (default `10`), `transferDiscountEnabled`, `priceHistoryDays` (default `30`), `generalTermsText?`, `shippingNoticeText?`, `bankTransferInstructions?` | — |

### Campos usados en frontend/demo que NO existen en el schema Prisma
- `Product.colorImages` y `Product.featured` (aceptados por `backend/src/validators/product.validator.js`, descartados en `backend/src/services/product.service.js`).
- `ProductVariant.imageUrl` (resuelto solo en modo demo o vía `images-manifest.json`).
- `Order.adminNotes` (aceptado por `updateOrderStatusSchema`), `Order.customerProvince`, `Order.customerCity`, `Order.customerPostalCode`.
- `StoreSettings.wholesale`, `StoreSettings.shippingCostConfirmed`, `StoreSettings.freeShippingThresholdConfirmed`, `StoreSettings.transferDiscountConfirmed`.

---

## 5. Endpoints de la API REST

Montados en `backend/src/index.js`. Autenticación mediante cabecera `Authorization: Bearer <accessToken>`:
- `auth` (`backend/src/middleware/auth.js`): exige JWT válido (`401` si falta o expira).
- `optionalAuth`: adjunta `req.user` si llega JWT válido, o continúa como invitado.
- `admin` (`backend/src/middleware/admin.js`): exige `req.user.role === 'ADMIN'` (`403` si no).
- Rate limiters (`backend/src/middleware/rateLimiter.js`):
  - `authLimiter`: 5 solicitudes/minuto por IP.
  - `cartQuoteLimiter`: 60 solicitudes/15 minutos por IP.

### `/api/auth` (`backend/src/routes/auth.routes.js`)
| Método | Ruta | Auth / Middleware | Propósito |
|--------|------|-------------------|-----------|
| `POST` | `/api/auth/register` | Pública · `authLimiter` · Zod `registerSchema` | Crea usuario `CUSTOMER`, emite access/refresh tokens |
| `POST` | `/api/auth/login` | Pública · `authLimiter` · Zod `loginSchema` | Autentica y emite access/refresh tokens |
| `POST` | `/api/auth/refresh` | Pública (requiere `token` en body) | Emite nuevo `accessToken` si el refresh token es válido y no revocado |
| `POST` | `/api/auth/logout` | `auth` | Marca `RefreshToken.revoked = true` |
| `GET` | `/api/auth/me` | `auth` | Devuelve datos del usuario autenticado |

### `/api/products` (`backend/src/routes/product.routes.js`)
| Método | Ruta | Auth / Middleware | Propósito |
|--------|------|-------------------|-----------|
| `GET` | `/api/products` | Pública | Lista paginada con filtros (`category`, `subcategory`, `size`/`talle`, `color`, `minPrice`, `maxPrice`, `search`, `sort`, `onlyOffers`/`onSale`, `includeInactive`) y precios enriquecidos |
| `GET` | `/api/products/filters` | Pública | Facetas contextuales disjuntivas (`sizes`, `colors`, `categories`, `subcategories`) |
| `GET` | `/api/products/:id` | Pública | Detalle de producto activo con variantes y pricing |
| `POST` | `/api/products` | `auth + admin` · Zod `createProductSchema` | Crea producto, variantes y registro inicial `PriceHistory` |
| `PUT` | `/api/products/:id` | `auth + admin` · Zod `updateProductSchema` | Actualiza producto/variantes y recalcula stock derivado |
| `DELETE` | `/api/products/:id` | `auth + admin` | Elimina producto |

### `/api/categories` (`backend/src/routes/category.routes.js`)
| Método | Ruta | Auth / Middleware | Propósito |
|--------|------|-------------------|-----------|
| `GET` | `/api/categories` | Pública | Lista categorías jerárquicas |
| `POST` | `/api/categories` | `auth + admin` · Zod `createCategorySchema` | Crea categoría o subcategoría |
| `PUT` | `/api/categories/:id` | `auth + admin` · Zod `updateCategorySchema` | Edita categoría |
| `DELETE` | `/api/categories/:id` | `auth + admin` | Elimina categoría |

### `/api/cart` (`backend/src/routes/cart.routes.js`)
| Método | Ruta | Auth / Middleware | Propósito |
|--------|------|-------------------|-----------|
| `POST` | `/api/cart/quote` | Pública · `cartQuoteLimiter` · Zod `quoteCartSchema` | Cotiza carrito en el servidor vía `pricing-engine/quoteCart` |

### `/api/orders` (`backend/src/routes/order.routes.js`)
| Método | Ruta | Auth / Middleware | Propósito |
|--------|------|-------------------|-----------|
| `POST` | `/api/orders` | `optionalAuth` · Zod `createOrderSchema` | Crea pedido transaccional, recalcula precios, descuenta stock, genera `whatsappLink` y envía Meta CAPI opcional |
| `GET` | `/api/orders` | `auth + admin` | Lista paginada filtrable por `status` |
| `GET` | `/api/orders/:id` | `auth + admin` | Detalle de un pedido |
| `PATCH` | `/api/orders/:id/status` | `auth + admin` · Zod `updateOrderStatusSchema` | Cambia estado (`PENDING`/`CONFIRMED`/`DELIVERED`/`CANCELLED`); repone o redescuenta stock automáticamente |

### `/api/upload` (`backend/src/routes/upload.routes.js`)
| Método | Ruta | Auth / Middleware | Propósito |
|--------|------|-------------------|-----------|
| `POST` | `/api/upload/image` | `auth + admin` · Multer (`image`) | Sube JPEG/PNG/WEBP (máx. 5 MB) a Cloudinary (carpeta `paola-calzados`, límite 1200×1200) |

> Nota: `backend/src/index.js` también crea el directorio `uploads` y sirve `GET /uploads/*` de forma estática, aunque el endpoint de carga guarda directamente en Cloudinary.

### `/api/users` (`backend/src/routes/user.routes.js`)
Todas las rutas requieren `auth + admin`.
| Método | Ruta | Propósito |
|--------|------|-----------|
| `GET` | `/api/users` | Lista usuarios |
| `GET` | `/api/users/:id` | Obtiene usuario por ID |
| `PUT` | `/api/users/:id` | Actualiza usuario |
| `DELETE` | `/api/users/:id` | Elimina usuario |

### `/api/campaigns` (`backend/src/routes/campaign.routes.js`)
| Método | Ruta | Auth / Middleware | Propósito |
|--------|------|-------------------|-----------|
| `GET` | `/api/campaigns/active` | Pública | Devuelve campaña activa prioritaria |
| `GET` | `/api/campaigns/public/:slug` | Pública | Datos públicos de landing `/campanas/:slug` |
| `POST` | `/api/campaigns/:id/view` | Pública | Incrementa vistas por ID |
| `POST` | `/api/campaigns/view/:slug` | Pública | Incrementa vistas por slug |
| `GET` | `/api/campaigns` | `auth + admin` | Lista todas las campañas |
| `GET` | `/api/campaigns/:id` | `auth + admin` | Obtiene campaña |
| `POST` | `/api/campaigns` | `auth + admin` · Zod `createCampaignSchema` | Crea campaña |
| `PUT` | `/api/campaigns/:id` | `auth + admin` · Zod `updateCampaignSchema` | Actualiza campaña |
| `DELETE` | `/api/campaigns/:id` | `auth + admin` | Elimina campaña |
| `POST` | `/api/campaigns/:id/duplicate` | `auth + admin` | Duplica campaña |
| `PATCH` | `/api/campaigns/:id/status` | `auth + admin` | Cambia estado |
| `PATCH` | `/api/campaigns/:id/end` | `auth + admin` | Finaliza campaña |
| `PATCH` | `/api/campaigns/:id/archive` | `auth + admin` | Archiva campaña |

### `/api/promotions` (`backend/src/routes/promotion.routes.js`)
Todas las rutas requieren `auth + admin`.
| Método | Ruta | Propósito |
|--------|------|-----------|
| `GET` | `/api/promotions` | Lista promociones |
| `GET` | `/api/promotions/:id` | Obtiene promoción |
| `POST` | `/api/promotions` | Crea promoción (`createPromotionSchema`) |
| `PUT` | `/api/promotions/:id` | Actualiza promoción (`updatePromotionSchema`) |
| `DELETE` | `/api/promotions/:id` | Elimina promoción |
| `PATCH` | `/api/promotions/:id/toggle` | Activa/desactiva |

### `/api/coupons` (`backend/src/routes/coupon.routes.js`)
Todas las rutas requieren `auth + admin`.
| Método | Ruta | Propósito |
|--------|------|-----------|
| `GET` | `/api/coupons/export/csv` | Exporta cupones a CSV |
| `GET` | `/api/coupons` | Lista cupones |
| `GET` | `/api/coupons/:id` | Obtiene cupón |
| `POST` | `/api/coupons` | Crea cupón (`createCouponSchema`) |
| `PUT` | `/api/coupons/:id` | Actualiza cupón (`updateCouponSchema`) |
| `DELETE` | `/api/coupons/:id` | Elimina cupón |
| `PATCH` | `/api/coupons/:id/toggle` | Activa/desactiva |

### `/api/collections` (`backend/src/routes/collection.routes.js`)
Todas las rutas requieren `auth + admin`.
| Método | Ruta | Propósito |
|--------|------|-----------|
| `GET` | `/api/collections` | Lista colecciones |
| `GET` | `/api/collections/:id` | Obtiene colección |
| `POST` | `/api/collections` | Crea colección (`createCollectionSchema`) |
| `PUT` | `/api/collections/:id` | Actualiza colección (`updateCollectionSchema`) |
| `DELETE` | `/api/collections/:id` | Elimina colección |

### `/api/tags` (`backend/src/routes/tag.routes.js`)
Todas las rutas requieren `auth + admin`.
| Método | Ruta | Propósito |
|--------|------|-----------|
| `GET` | `/api/tags` | Lista etiquetas |
| `POST` | `/api/tags` | Crea etiqueta (`createTagSchema`) |
| `DELETE` | `/api/tags/:id` | Elimina etiqueta |
| `POST` | `/api/tags/assign` | Asigna etiquetas a un producto (`assignTagsSchema`) |

### `/api/audit` (`backend/src/routes/audit.routes.js`)
Todas las rutas requieren `auth + admin`.
| Método | Ruta | Propósito |
|--------|------|-----------|
| `GET` | `/api/audit/price-history` | Historial paginado de precios (`productId`, `variantId`) |
| `GET` | `/api/audit/marketing` | Métricas de marketing (`range`, `startDate`, `endDate`) |

### `/api/home-sections` (`backend/src/routes/homeSection.routes.js`)
| Método | Ruta | Auth / Middleware | Propósito |
|--------|------|-------------------|-----------|
| `GET` | `/api/home-sections` | Pública | Secciones activas de la portada (admite preview) |
| `POST` | `/api/home-sections` | `auth + admin` · Zod `createHomeSectionSchema` | Crea sección |
| `PUT` | `/api/home-sections/reorder` | `auth + admin` · Zod `reorderHomeSectionsSchema` | Reordena secciones |
| `POST` | `/api/home-sections/apply-template` | `auth + admin` · Zod `applyTemplateSchema` | Aplica plantilla sugerida de campaña |
| `PUT` | `/api/home-sections/:id` | `auth + admin` · Zod `updateHomeSectionSchema` | Edita sección |
| `DELETE` | `/api/home-sections/:id` | `auth + admin` | Elimina sección |

### `/api/newsletter` (`backend/src/routes/newsletter.routes.js`)
| Método | Ruta | Auth / Middleware | Propósito |
|--------|------|-------------------|-----------|
| `POST` | `/api/newsletter/subscribe` | Pública · Zod `subscribeNewsletterSchema` | Registra/reactiva suscripción con consentimiento |
| `POST` | `/api/newsletter/unsubscribe` | Pública · Zod `unsubscribeNewsletterSchema` | Da de baja correo |
| `GET` | `/api/newsletter/admin/subscribers` | `auth + admin` | Lista suscriptores paginada |
| `GET` | `/api/newsletter/admin/export` | `auth + admin` | Exporta suscriptores activos en CSV UTF-8 con BOM |

### `/api/settings` (`backend/src/routes/settings.routes.js`)
| Método | Ruta | Auth / Middleware | Propósito |
|--------|------|-------------------|-----------|
| `GET` | `/api/settings` | Pública | Devuelve configuración de envío, transferencia, historial y textos |
| `PUT` | `/api/settings` | **[BUG CONOCIDO]** intenta usar `authMiddleware, adminMiddleware` importados desde `../middleware/auth.js`, pero esos exports no existen | Actualiza `StoreSettings` |

---

## 6. Páginas y componentes principales del frontend

Enrutado declarado en `frontend/src/App.jsx` con `BrowserRouter`.

### Rutas públicas (envueltas en `frontend/src/components/layout/Layout.jsx`)
| Ruta | Componente | Rol |
|------|------------|-----|
| `/` | `HomePage` | Portada dinámica basada en `HomeSection` |
| `/catalogo` | `CatalogPage` | Listado con búsqueda, orden y filtros facetados |
| `/ofertas` | `OffersPage` | Productos con promoción activa |
| `/campanas/:slug` | `CampaignLandingPage` | Landing temática de campaña con contador y productos |
| `/producto/:id` | `ProductPage` | Ficha con galería por color, selector color × talle, stock, promos y relacionados |
| `/carrito` | `CartPage` | Carrito completo, aviso mayorista, cupones y resumen |
| `/checkout` | `CheckoutPage` | Header simplificado; formulario + resumen sticky y envío a WhatsApp |
| `/pedido/confirmado` | `OrderConfirmationPage` | Comprobante con resumen, número de pedido y botón de respaldo a WhatsApp (`noindex`) |
| `/guia-de-talles` | `SizeGuidePage` | Instrucciones para medir el pie y tabla (oculta mientras exista placeholder) |
| `/legal` | `LegalPage` | Nosotros, envíos, cambios, privacidad y botón de arrepentimiento |
| `/login` | `LoginPage` | Acceso de usuarios/admin |
| `/registro` | `RegisterPage` | Registro de clientes |
| `*` | `NotFoundPage` | Página 404 |

### Rutas de administración (`ProtectedAdminRoute`, todas con `React.lazy`)
Si no hay sesión o `!isAdmin`, redirige a `/`.
| Ruta | Componente | Rol |
|------|------------|-----|
| `/admin` | `DashboardPage` | Resumen operativo |
| `/admin/productos` | `ProductsPage` | CRUD de productos, variantes color × talle y fotos |
| `/admin/categorias` | `CategoriesPage` | Gestión de categorías y subcategorías |
| `/admin/tipos` | `Navigate` → `/admin/categorias` | Alias histórico |
| `/admin/pedidos` | `OrdersPage` | Gestión de pedidos y cambios de estado |
| `/admin/usuarios` | `UsersPage` | Administración de usuarios |
| `/admin/marketing` | `MarketingDashboardPage` | Métricas UTM, campañas, cupones y suscriptores |
| `/admin/campanas` | `CampaignsPage` | Asistente, estados, presets y QR/compartir campañas |
| `/admin/portada` | `PortadaPage` | Editor de bloques `HomeSection` |
| `/admin/cupones` | `CouponsPage` | CRUD y exportación CSV de cupones |
| `/admin/colecciones` | `CollectionsPage` | Colecciones manuales de productos |
| `/admin/configuracion` | `SettingsPage` | Envío, transferencia, mayorista (solo demo), textos y checklist de pendientes |

### Contextos y hooks
- **`AuthContext.jsx` / `useAuth.js`**: valida `accessToken` al montar vía `GET /auth/me`, maneja `login`, `register`, `logout` y expone `isAdmin`. El interceptor en `frontend/src/api/client.js` reintenta `401` renovando el token con `POST /auth/refresh` (excepto en `/auth/login`).
- **`CartContext.jsx` / `useCart.js`**: mantiene `items`, `couponCode`, `paymentMethod`, `deliveryMethod`, `quote`, `stockIssues`, `storeSettings`, `isCartDrawerOpen` y toast de confirmación. Re-cotiza contra `POST /cart/quote` ante cada cambio y escucha el evento `paola:settings-updated`.
- **`useProducts.js`**: helper de consulta de productos.
- **`useSEO.js`**: actualiza `<title>`, meta description y fuerza `noindex, nofollow` en Modo Demo.

### Componentes principales por carpeta (`frontend/src/components/`)
- **`layout/`**: `Layout` (oculta `AnnouncementBar`, `WhatsAppFab`, `DemoBanner` y newsletter en `/checkout` y `/pedido/confirmado`), `Header` (modo completo o `simplified`), `Footer`, `AnnouncementBar`, `DemoBanner`, `WhatsAppFab`, `ErrorBoundary`.
- **`common/`**: `ErrorBoundary.jsx` (componente adicional separado del de `layout/`).
- **`home/`**: `DynamicSection` (renderiza los tipos de `HomeSection`).
- **`catalog/`**: `FilterSidebar`, `ProductGrid`, `ProductCard`, `SearchBar`.
- **`cart/`**: `CartDrawer`, `CartItem`, `CartSummary`, `WholesaleNotice`.
- **`checkout/`**: `CheckoutForm`.
- **`campaign/`**: `CountdownTimer`.
- **`newsletter/`**: `NewsletterForm`.
- **`auth/`**: `LoginForm`, `RegisterForm`.
- **`admin/`**: `AdminSidebar` (3 grupos: Operación, Marketing colapsable, Cuenta), `ProductTable`, `ProductForm` (con generador Color × Talle), `ProductPhotosSection`, `InPageCameraDialog`, `PhotoConfirmDialog`, `OrderTable`, `UserTable`, `UserForm`.
- **`admin/campaigns/`**: `CampaignPresets.js`, `CampaignWizardModal`, `CampaignShareModal`, `PromotionBuilder`.
- **`ui/`**: `Badge`, `BrandLogo`, `Logo`, `Breadcrumb`, `Button`, `Input`, `Select`, `Modal`, `ProductPlaceholder`, `Skeleton`, `Spinner`, `Toast`.

### Utilidades clave (`frontend/src/utils/`)
- `catalogFacets.js`: filtrado y cálculo contextual de facetas disjuntivas (para demo/UI).
- `colorSwatches.js`: mapa de colores (`COLOR_HEX_MAP`), normalización de slugs y `sortSizes`.
- `productImages.js`: resolución de imágenes por variante/color/modelo/placeholder, galería y priorización de productos con foto en demo.
- `wholesale.js`: detección de ítems/pedidos mayoristas y cálculo de ahorro real sin contar envío gratis.
- `storeSettings.js`: resuelve configuración efectiva respetando flags `confirmed` (en demo se muestran activos; en producción solo si están confirmados).
- `placeholders.js`: limpieza de `[PLACEHOLDER]` en UI pública y reporte de pendientes para `SettingsPage`.
- `imageProcessor.js`: lectura de encabezado JPEG/EXIF sin decodificar bitmaps gigantes, recorte `4:5`, re-codificación `canvas.toBlob` sin metadatos EXIF/GPS.
- `productDraft.js`: persistencia de borrador del formulario de producto en `sessionStorage` con fallback a `IndexedDB` (resiliente a recargas al abrir cámara en celulares).
- `photoDiagnostics.js`: diagnósticos del flujo de fotos en admin.
- `metaPixel.js`: wrapper de Meta Pixel (`ViewContent`, `AddToCart`, `InitiateCheckout`, `Purchase`), desactivado automáticamente en demo o sin `VITE_META_PIXEL_ID`.
- `utmTracker.js`: lectura/almacenamiento de UTMs para adjuntar a `POST /orders`.
- `orderNumber.js`: formateo visual del número de pedido.
- `productBadges.js`: selección de badge único por tarjeta.

---

## 7. Flujos principales

### 7.1 Flujo de compra y navegación
1. La portada (`HomePage`) consulta `GET /api/home-sections` y `GET /api/campaigns/active`, y renderiza cada bloque con `DynamicSection`.
2. El catálogo (`CatalogPage`) consulta `GET /api/products` y `GET /api/products/filters` con parámetros de URL (`category`, `subcategory`, `size`, `color`, `minPrice`, `maxPrice`, `search`, `sort`).
3. En la ficha (`ProductPage`), se selecciona **color** (actualiza galería y talles disponibles), luego **talle** (determina `variant` exacta, precio y stock) y **cantidad**. Al agregar se invoca `addToCart` en `CartContext`, se abre el toast y se envía `AddToCart` al Meta Pixel (si está activo).
4. En `ProductPage` también se disparan `ViewContent` y la carga de hasta 4 productos relacionados de la misma subcategoría (o categoría padre como respaldo).

### 7.2 Flujo de carrito y cotización
1. `CartContext` persiste ítems en `localStorage["paola_cart"]` (y sincroniza en `paola-demo-state` en demo) y el cupón en `localStorage["paola_coupon"]`.
2. La clave de cada línea es `{productId}__{variantId}` (o `{productId}` si no tiene variantes). Detecta conflictos locales en `stockIssues` si el stock disponible es 0 o menor a la cantidad pedida.
3. Cada cambio en ítems, cupón, método de pago o entrega dispara `POST /api/cart/quote`. El motor `quoteCart` (`packages/pricing-engine/index.js`) aplica las reglas en orden estricto:
   1. Precio base unitario (variante o producto) y verificación de umbral mayorista (`totalPairs >= minPairs`).
   2. Promociones de ítem (`PERCENT`, `FIXED_AMOUNT`, `FIXED_PRICE`), compitiendo con el precio mayorista salvo `stackWithPromos`.
   3. Promociones de carrito (`BUY_X_PAY_Y`, `BUNDLE_PRICE`, `TIERED`). Las líneas mayoristas quedan excluidas salvo `stackWithPromos`.
   4. Cupones (`PERCENT`, `FIXED_AMOUNT`, `FREE_SHIPPING`), validando vigencia, límite global, límite por cliente (`normalizeCustomerKey` sobre email/teléfono), monto mínimo, acumulabilidad con promociones y mayorista (`stackWithCoupons`).
   5. Descuento por método de pago (`TRANSFER`), respetando `stackWithPaymentDiscount`.
   6. Costo de envío (`PICKUP` sin costo; `DELIVERY` gratis por umbral o cupón `FREE_SHIPPING`).
4. **Regla de honestidad para precio tachado (`compareAtPrice`)**: `validateCompareAtPrice` solo devuelve el precio anterior si existe historial verificable en `PriceHistory` de al menos `historyDays` (default `30`) sin conflictos recientes de precio.

### 7.3 Flujo de checkout por WhatsApp
1. `CheckoutPage` (con `Header` simplificado) valida que haya ítems y redirige a `/carrito` si está vacío. Dispara `InitiateCheckout` al Meta Pixel.
2. `CheckoutForm` solicita: contacto (`customerName`, `customerPhone`, `customerEmail` opcional), entrega (`DELIVERY` con provincia/localidad/CP/dirección, o `PICKUP` si `freePickupEnabled !== false`), medio de pago preferido (`TRANSFER` / `OTHER`, solo si el descuento por transferencia está habilitado/confirmado) y notas opcionales.
3. Al enviar, adjunta los parámetros guardados por `utmTracker.js` y llama a `POST /api/orders`.
4. En el **backend** (`backend/src/services/order.service.js`), dentro de una transacción Prisma:
   - Valida productos/variantes activos y existencias acumuladas.
   - Recalcula **autoritativamente** precios, promos, cupones y envío con `quoteCart`.
   - Descuenta stock de variante con `productVariant.updateMany` (condición `stock >= quantity` para evitar sobreventa).
   - Recalcula `Product.stock` como suma exacta de variantes activas e incrementa `soldCount`.
   - Incrementa `Coupon.usedCount` y crea `CouponRedemption` si aplica.
   - Persiste `Order` y `OrderItem` con snapshots inmutables de precios y descuentos.
   - Construye `whatsappLink` con `backend/src/utils/whatsapp.js` (usa `WHATSAPP_PHONE`; devuelve `null` si está vacío o contiene corchetes).
   - Dispara de forma no bloqueante `sendMetaPurchaseEvent` (`backend/src/services/meta.service.js`) si `META_PIXEL_ID` y `META_CAPI_ACCESS_TOKEN` están configurados.
5. En el **frontend**: dispara `trackPurchase` (Meta Pixel), guarda el resultado en `sessionStorage["paola_last_order"]`, intenta abrir `whatsappLink` en nueva pestaña (`window.open`), vacía el carrito y navega a `/pedido/confirmado`, que ofrece botón manual por si el navegador bloqueó el popup.

### 7.4 Flujo del panel de administración (`/admin`)
- Requiere sesión con `role === 'ADMIN'`.
- `AdminSidebar` organiza la navegación en 3 grupos:
  - **Operación**: Dashboard, Pedidos, Productos, Categorías.
  - **Marketing** (colapsable): Campañas, Cupones, Portada, Colecciones, Métricas.
  - **Cuenta**: Usuarios, Configuración.
- **Productos (`ProductsPage` + `ProductForm`)**: generador de matriz Color × Talle, subida de fotos o captura in-page (`InPageCameraDialog` + `PhotoConfirmDialog`) procesada en cliente a `4:5` sin EXIF (`imageProcessor.js`), y autoguardado de borrador (`productDraft.js`).
- **Pedidos (`OrdersPage` + `OrderTable`)**: al cambiar a `CANCELLED`, el backend repone stock (y recalcula `Product.stock` derivado) y decrementa `soldCount`; al reactivar desde `CANCELLED`, vuelve a descontar stock y sumar `soldCount`.
- **Campañas y Portada**: `CampaignWizardModal` usa presets comerciales argentinos (`CampaignPresets.js`), `PromotionBuilder` arma reglas y targets, `CampaignShareModal` genera links con UTM y QR (`qrcode`). `PortadaPage` administra el orden y plantilla de `HomeSection`.
- **Métricas y auditoría**: `MarketingDashboardPage` consume `/api/audit/marketing`, `/api/audit/price-history` y los endpoints de newsletter con exportación CSV.
- **Configuración (`SettingsPage`)**: edita costos/umbral de envío, descuento por transferencia, días de historial, textos operativos y muestra un checklist de pendientes generado desde `placeholders.js`.

---

## 8. Mecánicas específicas del dominio

### 8.1 Variantes de talle y color
- Modelo: `Product` `1:N` `ProductVariant` con unicidad compuesta `@@unique([productId, color, size])`.
- SKU de variante: `{sku_base}-{colorslug}-{talle}` (si colisiona, el parser agrega sufijo `-2`, `-3`, etc.).
- `Product.stock` es un campo derivado: si el producto tiene variantes, equivale siempre a la suma de `stock` de variantes activas. `Product.price` se ajusta al mínimo precio minorista de sus variantes al importar o guardar desde backend.
- **Resolución de imágenes** (`frontend/src/utils/productImages.js`), en orden de prioridad:
  1. Imagen específica por SKU de variante (compatibilidad).
  2. Galería por color (`product.colorImages[color]` en demo o manifest `{sku_base}-{colorslug}`).
  3. Imagen general del modelo (`product.imageUrl` o manifest `{sku_base}`).
  4. `ProductPlaceholder`.
  Cambiar de talle manteniendo el color conserva la misma foto y galería.
- **Facetas disjuntivas**: tanto `backend/src/services/product.service.js` (`aggregateFacets`) como `frontend/src/utils/catalogFacets.js` (`computeContextualFacets`) calculan cada dimensión (talle, color, categoría, subcategoría) evaluando los productos que cumplen **todos los demás** filtros activos.
- **Orden y muestras visuales**: `frontend/src/utils/colorSwatches.js` ordena talles numéricamente (`sortSizes`) y mapea nombres de color a valores CSS/gradientes (`COLOR_HEX_MAP`).

### 8.2 Carga de catálogo por CSV (y pipeline de imágenes)
- Archivos: `catalogo_paola.csv` (principal) y `catalogo_demo.csv` (demo).
- **Formato de 12 columnas**:
  `categoria, subcategoria, sku_base, nombre, descripcion, color, talles, stock_por_talle, precio_minorista_ars, precio_mayorista_ars, estado, nota`
- **Reglas del parser (`backend/scripts/catalogParser.js`)**:
  - Agrupa filas con el mismo `sku_base` en un único `Product`; filas secundarias de otro color heredan `nombre` y `descripcion`.
  - Si `sku_base` está vacío, genera uno automático con prefijo `PAO-XXXX` (o `DEMO-XXXX` al armar demo).
  - La columna `talles` soporta tres formatos y valida rango numérico `15..55`:
    - Rango: `35-40` (usa `stock_por_talle` como stock por talle).
    - Lista: `35,36,38` (usa `stock_por_talle`).
    - Stock individual: `35:3,36:5,37:2`.
  - Filas con `estado = revisar`, sin `precio_minorista_ars` válido, sin color o con talles inválidos se reportan en `REVISAR.md`; si las variantes pueden construirse con `estado = revisar` o sin precio válido, quedan `active: false`.
- **Importación (`backend/scripts/import-catalog.js`, comando `npm run import:catalog`)**:
  1. Genera `REVISAR.md` en la raíz.
  2. Genera `backend/prisma/catalog-snapshot.json` (categorías, productos e historial inicial).
  3. Si PostgreSQL responde, hace upsert de categorías, productos y variantes, registra cambios en `PriceHistory` y recalcula `Product.stock`. Si la BD no está accesible, conserva `REVISAR.md` y el snapshot sin fallar.
- **Pipeline de imágenes estáticas**:
  - Las fuentes se colocan en `images-source/products/{sku_base}-{colorslug}.jpg` (galería adicional `-2` hasta `-12`; el límite 12 evita confundir sufijos de talle con fotos de galería).
  - `npm run images:build` (`frontend/scripts/build-images.js`, usando `sharp`) genera WebP de `800px` y `-thumb.webp` de `400px` en `frontend/public/images/products/`, limpia huérfanos y actualiza `frontend/src/api/demo/images-manifest.json`.
  - `npm run images:report` (`frontend/scripts/report-images.js`) genera `IMAGENES-PENDIENTES.md`.

### 8.3 Precio mayorista
- **Activación**: automática en carrito cuando la suma total de unidades/pares (`totalPairs`) alcanza `minPairs` (default `6`, surtidos o iguales).
- **Resolución unitaria** (`resolveWholesaleUnitPrice` en `packages/pricing-engine/index.js`): prioriza `variant.wholesalePrice` si es positivo; de lo contrario usa `product.wholesalePrice`. Solo aplica si es estrictamente menor al precio de lista.
- **Interacción con otros descuentos** (flags configurables, todos `false` por defecto):
  - `stackWithPromos: false`: cada línea compite entre la mejor promoción de ítem y el precio mayorista (gana el menor precio unitario); las líneas que terminan en `pricingSource === 'WHOLESALE'` se excluyen de promos de carrito (`BUY_X_PAY_Y`, `BUNDLE_PRICE`, `TIERED`).
  - `stackWithCoupons: false`: los cupones se rechazan o excluyen las líneas mayoristas según la composición del carrito.
  - `stackWithPaymentDiscount: false`: el descuento por transferencia no aplica sobre líneas mayoristas.
- **Visualización y retrospectiva**: `frontend/src/utils/wholesale.js` y `backend/src/utils/whatsapp.js` identifican líneas mayoristas incluso en órdenes ya persistidas comparando `originalUnitPrice > unitPrice + discountAmount`, y `computeDisplaySavings` calcula el ahorro real excluyendo envío bonificado.
- **[INCOMPLETO] Persistencia en backend**: `StoreSettings` en Prisma no posee columnas para reglas mayoristas; `backend/src/services/settings.service.js` siempre devuelve `DEFAULT_WHOLESALE_SETTINGS` y descarta cambios en `wholesale` al guardar. En Modo Demo sí se persiste en `localStorage`.

### 8.4 Modo Demo (`VITE_DEMO_MODE=true`)
- **Activación**: `frontend/src/api/client.js` inyecta `demoAxiosAdapter` en la instancia de Axios cuando `VITE_DEMO_MODE` es `'true'`.
- **Seed inicial**: `frontend/src/api/demo/demo-data.json`, generado desde `catalogo_demo.csv` mediante `npm run demo:build-data` (`frontend/scripts/build-demo-data.js`). Al inicializar, `demoAdapter.js` hidrata fechas relativas de la campaña principal y crea 4 pedidos de ejemplo.
- **Persistencia local**: todo el estado vive en `localStorage["paola-demo-state"]` (versión `CURRENT_DEMO_VERSION = 11`). El carrito también se sincroniza con `localStorage["paola_cart"]`. Incluye botón **Restablecer demo** en `DemoBanner` y `AdminSidebar`.
- **Autenticación y WhatsApp**: login admin simulado contra credenciales fijas declaradas en `frontend/src/api/demo/demoAdapter.js` (no reproducidas aquí). El checkout y consultas usan `VITE_DEMO_WHATSAPP` (o un número ficticio de prueba por defecto).
- **Subida de imágenes en demo**: guarda Data URLs comprimidas dentro de `localStorage`; si se agota la cuota del navegador, devuelve un mensaje pidiendo restablecer la demo.
- **SEO y tracking**: el plugin Vite `paola-demo-noindex` (`frontend/vite.config.js`) inserta `<meta name="robots" content="noindex, nofollow" />`, responde `Disallow: /` en `/robots.txt` y elimina `sitemap.xml` en el build. `metaPixel.js` desactiva por completo Meta Pixel en demo.
- **Priorización visual**: `prioritizeProductsWithPhotos` (`productImages.js`) ordena primero los productos que cuentan con foto en `images-manifest.json` sin alterar el orden relativo dentro de cada grupo.

---

## 9. Variables de entorno (solo nombres, sin valores)

Verificadas buscando todos los accesos a `process.env.*` e `import.meta.env.*` en el repositorio.

### Backend (`.env.example`, `backend/src/config/env.js`, `backend/src/utils/cloudinary.js`)
| Variable | Requerida | Uso |
|----------|-----------|-----|
| `NODE_ENV` | Opcional (default `development`) | Activa validaciones estrictas en `production` |
| `DATABASE_URL` | **Crítica en prod** | Cadena de conexión PostgreSQL para Prisma |
| `JWT_ACCESS_SECRET` | **Crítica en prod** | Secreto de firma para access tokens JWT |
| `JWT_REFRESH_SECRET` | **Crítica en prod** | Secreto de firma para refresh tokens JWT |
| `JWT_ACCESS_EXPIRATION` | Opcional (default `15m`) | Expiración del access token |
| `JWT_REFRESH_EXPIRATION` | Opcional (default `7d`) | Expiración del refresh token |
| `WHATSAPP_PHONE` | **Crítica en prod** | Número destino del enlace `wa.me` del checkout |
| `PORT` | Opcional (default `3001`) | Puerto HTTP de Express |
| `CORS_ORIGIN` | Opcional (default `http://localhost:5173`) | Origen permitido por CORS |
| `ADMIN_EMAIL` | **Crítica en prod y seed** | Correo del administrador inicial (`backend/prisma/seed.js`) |
| `ADMIN_PASSWORD` | **Crítica en prod y seed** | Contraseña del administrador inicial (`backend/prisma/seed.js`) |
| `CLOUDINARY_CLOUD_NAME` | Para subir imágenes | Cloud name de Cloudinary |
| `CLOUDINARY_API_KEY` | Para subir imágenes | API key de Cloudinary |
| `CLOUDINARY_API_SECRET` | Para subir imágenes | API secret de Cloudinary |
| `META_PIXEL_ID` | Opcional | ID de Pixel para Meta CAPI (server-side) |
| `META_CAPI_ACCESS_TOKEN` | Opcional | Token para Meta CAPI (server-side) |

### Frontend (`frontend/.env.example`, `frontend/vite.config.js`, `frontend/src/*`)
| Variable | Requerida | Uso |
|----------|-----------|-----|
| `VITE_DEMO_MODE` | Opcional (`true`/`false`) | Activa `demoAdapter.js` y build no indexable |
| `VITE_DEMO_WHATSAPP` | Opcional | Sobrescribe el número de prueba en Modo Demo |
| `VITE_API_URL` | Opcional (default `/api`) | URL base del backend real cuando no está activo el Modo Demo |
| `VITE_WHATSAPP_PHONE` | Opcional | Sobrescribe la línea principal de WhatsApp en producción |
| `VITE_META_PIXEL_ID` | Opcional | ID de Meta Pixel en navegador (inactivo en demo) |

> **Divergencia con `README.md`**: el archivo `README.md` menciona además `VITE_SITE_URL`, `FRONTEND_URL`, `JWT_SECRET` y `META_TEST_EVENT_CODE`, pero esas variables **no son leídas actualmente en el código fuente** (el backend lee `CORS_ORIGIN` y `JWT_ACCESS_SECRET`, y usa `PORT=3001` por defecto).

---

## 10. Cómo correrlo localmente y deployarlo

### Prerrequisitos
- Node.js con soporte ES Modules y `node --watch` (para `dev:backend`).
- npm.
- Docker (solo para levantar PostgreSQL local en modo full-stack).

### Instalación
```bash
npm install
npm --prefix frontend install
npm --prefix backend install
```

### Opción A: Solo frontend en Modo Demo (sin backend ni BD)
1. Configurar `frontend/.env` tomando como base `frontend/.env.example` con `VITE_DEMO_MODE=true`.
2. Ejecutar:
   ```bash
   npm run dev:frontend
   ```
   Disponible por defecto en `http://localhost:5173`.

### Opción B: Stack completo local (PostgreSQL + Backend + Frontend)
1. Levantar PostgreSQL local:
   ```bash
   docker compose up -d
   ```
2. Crear el archivo `.env` en `backend/` (basado en `.env.example`) con las variables reales o de desarrollo.
3. Generar cliente Prisma, aplicar migraciones, sembrar admin e importar catálogo:
   ```bash
   npm --prefix backend run prisma:generate
   npx --prefix backend prisma migrate deploy
   npm --prefix backend run prisma:seed
   npm run import:catalog
   ```
4. Iniciar backend (`:3001`) y frontend (`:5173`, con proxy en `frontend/vite.config.js` para `/api` y `/uploads` hacia `http://localhost:3001`):
   ```bash
   npm run dev:backend
   npm run dev:frontend
   ```
   *(Ver bug conocido en `backend/src/routes/settings.routes.js` en la sección 11 antes de arrancar Express).*

### Scripts útiles
| Comando | Descripción |
|---------|-------------|
| `npm test` | Ejecuta Vitest sobre `packages/pricing-engine/` y `frontend/src/__tests__/` |
| `npm run build` | Compila el frontend en `frontend/dist` |
| `npm run sync:engine` | Copia `packages/pricing-engine/index.js` hacia `frontend/src` y `backend/src` |
| `npm run sync:engine:check` | Verifica que las tres copias del motor sean idénticas |
| `npm run demo:build-data` | Regenera `frontend/src/api/demo/demo-data.json` desde `catalogo_demo.csv` |
| `npm run images:build` | Procesa `images-source/` a WebP y actualiza `images-manifest.json` |
| `npm run images:report` | Regenera `IMAGENES-PENDIENTES.md` |
| `npm --prefix frontend run brand:build-images` | Regenera favicons, íconos PWA y `og-image.png` |
| `npm --prefix backend run seed:price-history` | Crea registros iniciales `PriceHistory` faltantes en BD |
| `npm --prefix backend run prisma:studio` | Abre Prisma Studio |
| `npm --prefix frontend run lint` | Ejecuta ESLint con `--max-warnings 0` |

### Deploy
- **Frontend en Vercel**:
  - Root Directory: `frontend`
  - Framework Preset: `Vite`
  - Build Command: `npm run build`
  - Output Directory: `dist`
  - SPA rewrites ya configurados en `frontend/vercel.json`.
  - **Modo Demo**: definir `VITE_DEMO_MODE=true` (y opcionalmente `VITE_DEMO_WHATSAPP`). El build se marca automáticamente como `noindex, nofollow`.
  - **Producción**: definir `VITE_DEMO_MODE=false`, `VITE_API_URL` apuntando al backend y opcionalmente `VITE_WHATSAPP_PHONE` y `VITE_META_PIXEL_ID`.
- **Backend en producción**:
  - Desplegar `backend/` en un host Node.js (VPS, Railway, Render, Fly.io, etc.) con PostgreSQL gestionado y cuenta Cloudinary.
  - Configurar todas las variables críticas de producción (sección 9), en especial `CORS_ORIGIN` apuntando al dominio del frontend.
  - Ejecutar `npx --prefix backend prisma migrate deploy`, `npm --prefix backend run prisma:seed` y `npm run import:catalog`.
  - **[INCOMPLETO]**: `backend/vercel.json` contiene actualmente un rewrite SPA hacia `/index.html` y **no** está configurado para ejecutar Express como función serverless en Vercel.

---

## 11. Estado actual: incompleto, simulado, pendiente o con bugs conocidos

1. **`[BUG CONOCIDO]` `backend/src/routes/settings.routes.js`**: importa `{ authMiddleware, adminMiddleware }` desde `../middleware/auth.js`, pero esos exports no existen (`auth.js` exporta `auth` y `optionalAuth`; `admin.js` exporta `admin`). Al arrancar `backend/src/index.js` con Node.js ESM esto provoca un `SyntaxError` hasta corregir las importaciones.
2. **`[INCOMPLETO]` `backend/vercel.json`**: tiene un rewrite SPA a `/index.html` idéntico al del frontend; no despliega una API Express en Vercel.
3. **`[INCOMPLETO / SOLO DEMO]` Galería de fotos por color, `featured` y `tagIds` en productos**: `ProductForm.jsx` y `backend/src/validators/product.validator.js` aceptan `colorImages`, `featured` y `tagIds`, pero el schema Prisma no tiene columnas `colorImages`/`featured` en `Product` ni `imageUrl` en `ProductVariant`, y `backend/src/services/product.service.js` los descarta al crear/actualizar. En backend, las etiquetas se asignan vía `POST /api/tags/assign` y las fotos por color dependen de `images-manifest.json` estático; la subida de galería por color desde admin solo persiste en Modo Demo.
4. **`[INCOMPLETO / SOLO DEMO]` Reglas mayoristas y flags `*Confirmed` en backend**: `StoreSettings` en Prisma carece de columnas para `wholesale` y para `shippingCostConfirmed`, `freeShippingThresholdConfirmed` y `transferDiscountConfirmed`. `backend/src/services/settings.service.js` devuelve siempre defaults fijos para `wholesale` e ignora los cambios enviados al guardar; solo Modo Demo los persiste.
5. **`[INCOMPLETO / SOLO DEMO]` Campos extra de `Order`**: `adminNotes` (aceptado por `updateOrderStatusSchema`) y `customerProvince` / `customerCity` / `customerPostalCode` no existen como columnas en `Order` en Prisma. Los datos geográficos solo se usan para formatear el mensaje de WhatsApp y cotizar envío (y se concatenan en `customerAddress`); `adminNotes` no persiste en PostgreSQL.
6. **`[NO IMPLEMENTADO / POR DISEÑO]` Pagos online**: no existe integración con Mercado Pago ni ninguna otra pasarela; toda compra se coordina por WhatsApp.
7. **`[PARCIAL]` Newsletter**: guarda suscripciones/bajas y exporta CSV, pero no envía correos ni integra proveedor SMTP/ESP. Si PostgreSQL falla, cae a un array volátil en memoria (`memorySubscribers` en `backend/src/services/newsletter.service.js`).
8. **`[NO IMPLEMENTADO]` Cuenta de cliente**: existen `/login` y `/registro`, pero no hay página de perfil, historial "Mis pedidos" para clientes, verificación de email ni recuperación de contraseña.
9. **`[SIMULADO / FALLBACK]` Modo lectura degradado en backend**: varios servicios (`product`, `category`, `campaign`, `promotion`, `coupon`, `collection`, `tag`, `homeSection`, `audit`) consultan `backend/src/services/dbState.js` (marca BD caída por 60 segundos) y responden leyendo `backend/prisma/catalog-snapshot.json` si PostgreSQL no está disponible. Cotización de carrito, creación de órdenes y escritura de settings devuelven `503`.
10. **`[PENDIENTE]` Datos comerciales, catálogo y fotos reales**:
    - `frontend/src/config/theme.js` conserva marcadores `[PLACEHOLDER]` (horarios, email, costos/plazos de envío, cambios, razón social/CUIT, botón de arrepentimiento y el marcador de medidas de la guía de talles que mantiene ocultas las tablas numéricas en `/guia-de-talles`).
    - `catalogo_paola.csv` solo contiene 3 filas de ejemplo con precios ficticios.
    - Según `IMAGENES-PENDIENTES.md`, las fotos definitivas de producción aún están pendientes (solo existen 8 combinaciones generadas en `frontend/public/images/products/` y 2 fondos de marca en `frontend/public/images/brand/`).
    - `backend/src/routes/upload.routes.js` requiere credenciales Cloudinary válidas; no hay almacenamiento local alternativo conectado a ese endpoint.
11. **`[DIVERGENCIA DOC]` `README.md` vs código**: ver nota al final de la sección 9 sobre variables de entorno y puerto por defecto.

---

## 12. Qué partes están atadas al rubro calzado y qué cambiar para otro rubro

| Capa | Archivo(s) | Acoplamiento al calzado | Cambio sugerido para otro rubro |
|------|------------|-------------------------|---------------------------------|
| Base de datos | `backend/prisma/schema.prisma` | `ProductVariant` fija columnas `size` y `color` con `@@unique([productId, color, size])` | Renombrar/generalizar a `option1`/`option2` o atributos clave-valor |
| Parser / CSV | `backend/scripts/catalogParser.js`, `backend/scripts/import-catalog.js`, `catalogo_paola.csv`, `catalogo_demo.csv` | Columnas `talles` y `stock_por_talle`; validación numérica estricta `15..55` (`parseTallesSpec`); prefijo SKU `PAO` y marca por defecto | Permitir valores alfanuméricos arbitrarios (S/M/L, peso, capacidad) y cambiar encabezados/prefijo |
| Motor de precios | `packages/pricing-engine/index.js` (y copias sincronizadas) | Nomenclatura mayorista en pares (`minPairs`, `totalPairs`, `pairsMissing`, `DEFAULT_WHOLESALE_MIN_PAIRS`) | Renombrar conceptualmente a unidades (`minUnits`, etc.) si el dominio no vende pares |
| WhatsApp y órdenes | `backend/src/utils/whatsapp.js`, `backend/src/services/order.service.js`, `frontend/src/api/demo/demoAdapter.js` | Copy de saludo, "Calzado", "par/pares", "Talle", "Retiro en local" y errores `buildVariantStockError` | Parametrizar nombre de tienda, unidad y etiquetas de atributo desde configuración |
| Storage de imágenes | `backend/src/routes/upload.routes.js` | Carpeta Cloudinary fija `paola-calzados` | Leer carpeta desde variable de entorno o config |
| Settings default | `backend/src/services/settings.service.js` | Textos por defecto mencionan calzado y mínimo en pares | Externalizar textos default |
| Config central y copy | `frontend/src/config/theme.js` | Marca, categorías raíz (`mujer`, `hombre`, `ninas`, `ninos`), subcategorías (`sandalias`, `zapatillas`, `botas-y-borcegos`, `zapatos-y-mocasines`, `ojotas`), `unitName: 'par'`, `sizeGuide` de medición del pie, FAQ, políticas y datos del local | Reemplazar todo el árbol de marca, navegación, categorías, FAQ y políticas |
| Guía de talles | `frontend/src/pages/SizeGuidePage.jsx`, ruta `/guia-de-talles` en `frontend/src/App.jsx` | Página dedicada a medir el pie en cm y hormas de calzado | Reemplazar por tabla de medidas del nuevo rubro o eliminar la ruta |
| Admin productos | `frontend/src/components/admin/ProductForm.jsx` | `SIZE_PRESETS` (`Mujer 35–40`, `Hombre 38–45`, `Niños/as 25–34`) y `COMMON_COLORS` | Adaptar presets de atributos/variantes |
| Presets campañas | `frontend/src/components/admin/campaigns/CampaignPresets.js` | Títulos y descripciones mencionan zapatillas, sandalias, borcegos y calzado | Ajustar copy de eventos comerciales |
| UI carrito/checkout/ficha | `frontend/src/components/cart/WholesaleNotice.jsx`, `frontend/src/pages/CheckoutPage.jsx`, `frontend/src/pages/OrderConfirmationPage.jsx`, `frontend/src/pages/ProductPage.jsx`, `frontend/src/context/CartContext.jsx` | Etiquetas "par/pares", "Talle", "Color" | Leer etiquetas de unidad y atributos desde `themeConfig` |
| Swatches | `frontend/src/utils/colorSwatches.js` | Colores orientados a calzado (`suela`, `charol-negro`, `animal-print`) y orden numérico pensado para talles | Ajustar diccionario y lógica de ordenación |
| Identidad visual | `frontend/src/components/ui/BrandLogo.jsx`, `frontend/src/components/ui/ProductPlaceholder.jsx`, `frontend/public/brand/logo-horizontal.svg`, `frontend/public/brand/logo-vertical.svg`, `frontend/scripts/build-brand-images.js`, `frontend/index.html`, `frontend/tailwind.config.js`, `frontend/src/index.css` | Wordmark, paleta fucsia/rosa, metadatos y OG image | Sustituir marca, SVG, paleta y regenerar assets |
| Pipeline imágenes | `frontend/scripts/build-images.js` | Heurística de galería `-2..-12` diseñada para no chocar con talles de calzado (ej. `-38`) | Revisar si el nuevo rubro usa sufijos numéricos en rango 2..12 |
| Datos demo | `frontend/scripts/build-demo-data.js` | Lista `FEATURED_SKU_BASES` y textos de campañas de calzado | Reemplazar `catalogo_demo.csv`, SKUs destacados y copy de campañas |
