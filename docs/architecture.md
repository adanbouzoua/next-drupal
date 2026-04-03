# Architecture — Headless Drupal + Next.js

## 1. Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        DECOUPLED DRUPAL ARCHITECTURE                    │
└─────────────────────────────────────────────────────────────────────────┘

  BROWSER / USER
       │
       │  http://localhost:3000
       ▼
┌──────────────────────────────────────┐
│         NEXT.JS FRONTEND             │
│         localhost:3000               │
│                                      │
│  ┌─────────────┐  ┌───────────────┐  │
│  │  App Router │  │ getStaticProps│  │
│  │  (pages/)   │  │ fetch()       │  │
│  └──────┬──────┘  └───────┬───────┘  │
│         │                 │          │
│  ┌──────▼─────────────────▼───────┐  │
│  │      Next-Drupal SDK           │  │
│  │  (next-drupal npm package)     │  │
│  └──────────────┬─────────────────┘  │
└─────────────────┼────────────────────┘
                  │
        ┌─────────┴──────────┐
        │   HTTPS Requests   │
        │                    │
   ┌────▼────────┐    ┌──────▼──────────────┐
   │  JSON:API   │    │   Preview / Draft    │
   │  /jsonapi/  │    │   /next/preview      │
   └────┬────────┘    └──────┬──────────────┘
        │                    │
        └─────────┬──────────┘
                  │
┌─────────────────▼────────────────────────────┐
│              DRUPAL BACKEND                   │
│         next-drupal.ddev.site                 │
│                                               │
│  ┌──────────────┐   ┌──────────────────────┐  │
│  │  JSON:API    │   │  Next.js Integration │  │
│  │  module      │   │  module              │  │
│  │              │   │  (preview, ISR hook) │  │
│  └──────┬───────┘   └──────────┬───────────┘  │
│         │                      │               │
│  ┌──────▼──────────────────────▼───────────┐  │
│  │            Content Types                │  │
│  │  Article │ Page │ Media │ Taxonomy ...  │  │
│  └──────────────────────┬──────────────────┘  │
│                         │                      │
│  ┌──────────────────────▼──────────────────┐  │
│  │           DATABASE (MySQL)              │  │
│  └─────────────────────────────────────────┘  │
└───────────────────────────────────────────────┘
```

---

## 2. Key Data Flows

```
1. BUILD TIME (SSG — Static Site Generation)
   ─────────────────────────────────────────
   Next.js  ──GET /jsonapi/node/article──▶  Drupal
            ◀── JSON data ────────────────
            generates static HTML pages

2. RUNTIME (SSR / ISR — on request)
   ──────────────────────────────────
   Browser  ──▶  Next.js  ──fetch()──▶  Drupal JSON:API
                          ◀── content ──
                ──▶  Browser (rendered HTML)

3. PREVIEW / DRAFT (editor checks unpublished content)
   ─────────────────────────────────────────────────────
   Drupal Editor ──▶  Drupal ──preview token──▶  Next.js /api/preview
                                                 Next.js fetches DRAFT content
                                                 ◀── preview page rendered

4. ON-DEMAND REVALIDATION (ISR)
   ──────────────────────────────
   Drupal  ──webhook POST /api/revalidate──▶  Next.js
                                              Next.js purges cached page
                                              Next page request rebuilds it
```

---

## 3. What Each Side Does

| Responsibility       | Drupal | Next.js |
|---|---|---|
| Content editing      | ✅ CMS UI | — |
| Content storage      | ✅ MySQL | — |
| Auth / permissions   | ✅ roles & OAuth | — |
| Expose data          | ✅ JSON:API `/jsonapi` | — |
| Fetch data           | — | ✅ via next-drupal SDK |
| Render HTML          | — | ✅ React components |
| SEO / routing        | — | ✅ App Router |
| Caching              | — | ✅ ISR / SSG |
| Preview mode         | ✅ triggers it | ✅ renders it |

> **Drupal = the database + content API**
> **Next.js = the website the user actually sees**
> They only talk through HTTP.

---

## 4. Drupal Content API Endpoints

Base URL configured in `.env`:
```
NEXT_PUBLIC_DRUPAL_BASE_URL=https://next-drupal.ddev.site
```

Consumed in `lib/drupal.ts`:
```ts
export const drupal = new DrupalClient(process.env.NEXT_PUBLIC_DRUPAL_BASE_URL)
```

### Available endpoints

```
Content (READ)
──────────────────────────────────────────────────────────────
GET  /jsonapi/                              → lists ALL available endpoints
GET  /jsonapi/node/article                 → all published articles
GET  /jsonapi/node/article/{uuid}          → single article by ID
GET  /jsonapi/node/page                    → all pages
GET  /jsonapi/node/recipe                  → all recipes
GET  /jsonapi/taxonomy_term/recipe_category → recipe categories
GET  /jsonapi/taxonomy_term/tags           → tags

Files & Media
──────────────────────────────────────────────────────────────
POST /jsonapi/media/image                  → create media entity
POST /jsonapi/file/file                    → upload binary file

Path resolution (used for routing)
──────────────────────────────────────────────────────────────
GET  /router/translate-path?path=/my-slug → resolves URL → resource type + UUID

Preview / Draft
──────────────────────────────────────────────────────────────
GET  /next/preview                         → triggers preview mode in Next.js

Auth (OAuth2)
──────────────────────────────────────────────────────────────
POST /oauth/token                          → exchange client_id+secret → access token
```

### How pages use these endpoints

| Next.js file | Drupal endpoint called | Purpose |
|---|---|---|
| `pages/articles/index.tsx` | `GET /jsonapi/node/article` | list all articles |
| `pages/[...slug].tsx` | `GET /router/translate-path` then `GET /jsonapi/node/{type}/{uuid}` | any page by URL slug |
| `pages/api/articles/index.ts` | `POST /jsonapi/node/article` | create article (authenticated) |

> Tip: open `https://next-drupal.ddev.site/jsonapi/` in your browser to see every available endpoint listed as JSON.

---

## 5. Components

All components are flat in `components/` — no subfolders. Named after Drupal conventions: `{entity_type}--{bundle}--{view_mode}`.

### Layout / Shell
| File | Role |
|---|---|
| `layout.tsx` | Root wrapper (header + footer + meta) |
| `header.tsx` | Top navigation |
| `footer.tsx` | Footer |
| `meta.tsx` | `<head>` SEO tags |
| `page-header.tsx` | Page title + breadcrumbs |
| `breadcrumbs.tsx` | Breadcrumb trail |
| `logo.tsx` | Site logo |

### Content type templates (mirror Drupal content types)
| File | Drupal type | Display mode |
|---|---|---|
| `node--article.tsx` | `node--article` | full page |
| `node--article--card.tsx` | `node--article` | card |
| `node--article--card-alt.tsx` | `node--article` | alternate card |
| `node--article--row.tsx` | `node--article` | list row |
| `node--page.tsx` | `node--page` | full page |
| `node--recipe.tsx` | `node--recipe` | full page |
| `node--recipe--card.tsx` | `node--recipe` | card |
| `node--recipe--teaser.tsx` | `node--recipe` | teaser |
| `taxonomy-term--recipe-category.tsx` | `taxonomy_term--recipe_category` | term page |
| `taxonomy-term--tags.tsx` | `taxonomy_term--tags` | term page |

### Media
| File | Role |
|---|---|
| `media.tsx` | Generic media switcher |
| `media--image.tsx` | Image with Next.js `<Image>` |

### Menus
| File | Role |
|---|---|
| `menu-main.tsx` | Main nav menu |
| `menu-footer.tsx` | Footer menu |
| `menu-user.tsx` | User account menu |
| `menu-link.tsx` | Single menu link |

### Forms
| File | Role |
|---|---|
| `form--article.tsx` | Create article form |
| `form--contact.tsx` | Contact form |
| `form--login.tsx` | Login form |
| `form--search.tsx` | Search form |

### Other
| File | Role |
|---|---|
| `block--banner.tsx` | Drupal block: banner |
| `formatted-text.tsx` | Renders Drupal body HTML safely |
| `preview-alert.tsx` | "Preview mode" banner bar |
| `locale-switcher.tsx` | Language switcher |

---

## 6. Tech Stack

### Core
| Library | Version | Role |
|---|---|---|
| React 18 | `^18.2.0` | UI component engine |
| Next.js 14 | `^14.2.2` | Framework (routing, SSG, SSR, ISR) |
| TypeScript | `^5.4.5` | Type safety |

### Styling
| Library | Role |
|---|---|
| Tailwind CSS 3 | Utility-first CSS — all `className="..."` attributes |
| `@tailwindcss/typography` | Styles rendered Drupal HTML body text |
| `@tailwindcss/forms` | Styles form inputs |
| `@tailwindcss/aspect-ratio` | Image aspect ratios |
| `classnames` | Conditional class merging |

### Drupal-specific
| Library | Role |
|---|---|
| `next-drupal` | SDK wrapping all JSON:API calls |
| `drupal-jsonapi-params` | Builds JSON:API query strings (filters, includes, sorts) |

### Auth & Data
| Library | Role |
|---|---|
| `next-auth` | Login / session / OAuth token management |
| `@tanstack/react-query` | Client-side data fetching & caching |
| `swr` | Stale-while-revalidate hooks |

### i18n
| Library | Role |
|---|---|
| `next-i18next` + `react-i18next` | Multilingual support |

---

## 7. Drupal Umami Theme vs Next.js Tailwind

In headless mode, **Drupal's Umami theme is never loaded by the browser**. Its Twig templates, CSS, and JS are completely bypassed.

The Next.js app manually **recreates the same visual design** using Tailwind:

```js
// tailwind.config.js — Umami brand values reimplemented in Tailwind
colors: {
  primary:   "#da3c13",   // Umami orange
  secondary: "#d93760",   // Umami pink/red
  link:      "#008068",   // Umami green
  body:      "#fbf5ee",   // Umami cream background
}
fontFamily: {
  sans:  ["Open Sans", ...],   // same font as Drupal Umami
  serif: ["Scope One", ...],   // same font as Drupal Umami
}
```

```
Drupal Umami      →  provides the CONTENT + DESIGN REFERENCE
                         (what it looks like, brand colors, fonts)
                                    │
                                    │ developer manually matches
                                    ▼
Next.js Tailwind  →  reimplements the SAME LOOK
                         (React + utility classes, zero Drupal CSS)
```

---

## 8. Content vs Presentation — illustrated with footer.tsx

**The rule:** every `{blocks.xxx}` or `{menus.xxx}` is Drupal. Every `className="..."` is Next.js/Tailwind. They never mix.

```tsx
// CONTENT: tag.name comes from Drupal taxonomy term
// PRESENTATION: font-semibold hover:underline is Tailwind
<a className="font-semibold hover:underline">{tag.name}</a>
//             ↑ PRESENTATION                ↑ CONTENT


// PRESENTATION only: colors, spacing, layout — no Drupal data
<section className="py-8 text-white bg-gray-darker">


// CONTENT: title typed by editor in Drupal admin
// PRESENTATION: font and size from Tailwind
<h2 className="font-serif text-2xl">
  {blocks.footerPromo.field_title}
</h2>


// CONTENT: link URL + label configured in Drupal
// PRESENTATION: underline + hover from Tailwind
<Link href={blocks.footerPromo.field_content_link.uri.replace("internal:", "")}>
  <a className="text-sm underline transition-colors hover:bg-black">
    {blocks.footerPromo.field_content_link.title}
  </a>
</Link>


// CONTENT: raw HTML from Drupal CKEditor rich text field
// FormattedText sanitizes and renders it safely
<FormattedText
  text={blocks.disclaimer.field_disclaimer.processed}
/>
```

### Full separation table

```
DRUPAL ADMIN (editor's work)        NEXT.JS (developer's work)
────────────────────────────        ──────────────────────────
"Recipe Collections" heading    →   <h2 className="font-serif text-3xl text-center">
taxonomy term names             →   {tag.name}
taxonomy term URLs              →   href={tag.path.alias}
footer menu links               →   <MenuFooter items={menus.footer} />
promo block title               →   {blocks.footerPromo.field_title}
promo block image               →   <MediaImage media={...} width={266} height={236} />
disclaimer HTML                 →   <FormattedText text={...} />
copyright HTML                  →   <FormattedText text={...} />

ALL TEXT / LINKS / IMAGES           ALL COLORS / SPACING / FONTS /
come from Drupal JSON:API           LAYOUT come from Tailwind classes
```
