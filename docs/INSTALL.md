# Next.js for Drupal — Umami Demo Setup

Headless Drupal 11 (Umami) backend + Next.js 14 Umami frontend.

**Live URLs (local)**
- Frontend: http://localhost:3000
- Drupal: https://next-drupal.ddev.site
- Drupal admin: https://next-drupal.ddev.site/user/login (`dsu-admin` / `Admin123`)

---

## Prerequisites

Install these before starting:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [DDEV](https://ddev.readthedocs.io/en/stable/users/install/ddev-installation/) v1.25+
- [Node.js](https://nodejs.org/) v18+

Verify:
```bash
ddev version
docker --version
node -v
```

---

## Part 1 — Drupal Backend

### 1. Create the project

```bash
mkdir -p ~/projets/next-drupal && cd ~/projets/next-drupal
ddev config --project-type=drupal --php-version=8.3 --docroot=web --project-name=next-drupal
```

### 2. Start DDEV

Run this in your terminal (requires your macOS password to update `/etc/hosts`):

```bash
ddev start
```

### 3. Install Drupal with Composer

```bash
ddev composer create drupal/recommended-project --no-install
ddev composer install
```

### 4. Add required modules

```bash
ddev composer require drupal/next drupal/jsonapi_menu_items drush/drush
```

Allow the patches plugin (needed by `cweagans/composer-patches`):

```bash
ddev composer config allow-plugins.cweagans/composer-patches true
ddev composer require cweagans/composer-patches:^1.7
```

> **Note on the decoupled_router patch:** The tutorial references a multilingual patch for `drupal/decoupled_router`. As of v2.0.6 this fix is already included in the module — no patch needed.

### 5. Install Drupal with the Umami demo

```bash
ddev drush si demo_umami \
  --account-name=dsu-admin \
  --account-pass=Admin123 \
  --site-name="Next Drupal" \
  -y
```

### 6. Enable modules

```bash
ddev drush en next next_jsonapi jsonapi_menu_items rest basic_auth -y
```

This also auto-enables: `decoupled_router`, `simple_oauth`, `pathauto`, `token`, `consumers`, `subrequests`, `serialization`, `jsonapi_resources`.

### 7. Configure path aliases

```bash
ddev drush php-eval "
\$pattern = \Drupal\pathauto\Entity\PathautoPattern::create([
  'id' => 'article',
  'label' => 'Article',
  'type' => 'canonical_entities:node',
  'pattern' => 'blog/[node:title]',
  'weight' => -5,
]);
\$pattern->addSelectionCondition([
  'id' => 'entity_bundle:node',
  'bundles' => ['article' => 'article'],
  'negate' => FALSE,
  'context_mapping' => ['node' => 'node'],
]);
\$pattern->save();
echo 'Pattern created';
"
```

### 8. Generate OAuth keys

```bash
ddev exec bash -c "
  mkdir -p /var/www/html/web/sites/default/files/oauth-keys &&
  openssl genrsa -out /var/www/html/web/sites/default/files/oauth-keys/private.key 2048 &&
  openssl rsa -in /var/www/html/web/sites/default/files/oauth-keys/private.key \
    -pubout -out /var/www/html/web/sites/default/files/oauth-keys/public.key &&
  chmod 600 /var/www/html/web/sites/default/files/oauth-keys/private.key
"
```

Configure `simple_oauth` to use the keys:

```bash
ddev drush php-eval "
\$config = \Drupal::configFactory()->getEditable('simple_oauth.settings');
\$config->set('public_key', '../web/sites/default/files/oauth-keys/public.key');
\$config->set('private_key', '../web/sites/default/files/oauth-keys/private.key');
\$config->save();
echo 'Keys configured';
"
```

### 9. Create the OAuth consumer

```bash
ddev drush php-eval "
\$consumer = \Drupal\consumers\Entity\Consumer::create([
  'label' => 'Next.js Site',
  'client_id' => 'next-drupal-client',
  'secret' => 'next-drupal-secret-2024',
  'is_default' => FALSE,
  'redirect' => 'http://localhost:3000',
]);
\$consumer->save();
echo 'Consumer created';
"
```

### 10. Create the Next.js site entity in Drupal

```bash
ddev drush php-eval "
\$site = \Drupal\next\Entity\NextSite::create([
  'id' => 'next_app',
  'label' => 'Next.js App',
  'base_url' => 'http://localhost:3000',
  'preview_url' => 'http://localhost:3000/api/preview',
  'preview_secret' => 'preview-secret-2024',
  'revalidate_url' => 'http://localhost:3000/api/revalidate',
  'revalidate_secret' => 'revalidate-secret-2024',
]);
\$site->save();
echo 'Site created';
"
```

### 11. Expose recipe_collections view via REST

The Next.js app fetches recipe tags via a Drupal Views REST endpoint. Create the display:

```bash
ddev drush php-eval "
\$view = \Drupal\views\Entity\View::load('recipe_collections');
\$displays = \$view->get('display');
\$displays['rest_export_block'] = [
  'id' => 'rest_export_block',
  'display_title' => 'REST export block',
  'display_plugin' => 'rest_export',
  'position' => 3,
  'display_options' => [
    'style' => ['type' => 'serializer', 'options' => ['uses_fields' => FALSE, 'formats' => ['json' => 'json']]],
    'row' => ['type' => 'data_entity', 'options' => ['view_mode' => 'default']],
    'path' => 'views/recipe_collections/block',
    'defaults' => ['style' => FALSE, 'row' => FALSE],
    'auth' => ['anonymous' => 'anonymous'],
  ],
  'cache_metadata' => ['max-age' => -1, 'contexts' => ['languages:language_interface', 'url'], 'tags' => []],
];
\$view->set('display', \$displays);
\$view->save();
echo 'REST display added';
"
```

### 12. Generate path aliases and clear cache

```bash
ddev drush pathauto:aliases-generate all
ddev drush cr
```

---

## Part 2 — Next.js Frontend

### 1. Create the project

```bash
cd ~/projets
npx create-next-app -e https://github.com/chapter-three/next-drupal/tree/main/examples/example-umami next-app
cd next-app
```

### 2. Install compatible package versions

The example was built for Next.js 12. Upgrade `html-react-parser` to be compatible with `domhandler` v5:

```bash
npm install html-react-parser@5
```

### 3. Create `.env.local`

```bash
cat > .env.local << 'EOF'
NEXT_PUBLIC_DRUPAL_BASE_URL=http://next-drupal.ddev.site
NEXT_IMAGE_DOMAIN=next-drupal.ddev.site

NEXTAUTH_SECRET=nextauth-secret-2024
NEXTAUTH_URL=http://localhost:3000

DRUPAL_CLIENT_ID=next-drupal-client
DRUPAL_CLIENT_SECRET=next-drupal-secret-2024
EOF
```

> **Important:** Use `http://` (not `https://`) for `NEXT_PUBLIC_DRUPAL_BASE_URL`. Node.js does not trust DDEV's self-signed certificate.

### 4. Apply code fixes for Next.js 14 compatibility

The example was written for Next.js 12. Apply these fixes:

**Fix `components/formatted-text.tsx`** — update the `domhandler` import and `<Link>` usage:

Replace:
```ts
import { Element } from "domhandler/lib/node"
```
With:
```ts
import { Element } from "domhandler"
```

Also update the `<Link>` inside the component to remove the nested `<a>` tag:
```tsx
<Link href={href} className={className}>
  {domToReact(domNode.children as any)}
</Link>
```

**Fix `components/media--image.tsx`** — remove deprecated `layout` and `objectFit` props, use `style` instead:

Replace `layout={layout}` and `objectFit={objectFit}` with `style={{ objectFit: "cover" }}`.

**Fix all `<Link passHref>` components** — add `legacyBehavior` to every `<Link>` that wraps an `<a>` tag. Run from inside the `next-app` folder:

```bash
find components pages -name "*.tsx" | xargs sed -i '' 's/ passHref>/ passHref legacyBehavior>/g'
```

Then manually check for any `passHref` on its own line (not caught by the above):

```bash
grep -rn "passHref$" components/ pages/
```

For any found, add `legacyBehavior` on the next line.

**Fix `components/node--article.tsx`** — remove `layout="responsive"` and `objectFit="cover"` props, replace with:
```tsx
style={{ objectFit: "cover", width: "100%", height: "auto" }}
```

**Fix `components/footer.tsx`** — remove `layout="fixed"` from the `<MediaImage>` component call.

**Fix `lib/get-global-elements.ts`** — replace the broken `getView` call with a direct JSON:API fetch (the `next-drupal` library v2 adds a `/jsonapi` prefix to view URLs, breaking the REST endpoint):

Replace:
```ts
const { results: recipeCollections } = await drupal.getView<DrupalTaxonomyTerm[]>(
  "recipe_collections--block",
  { locale: context.locale, defaultLocale: context.defaultLocale,
    params: getParams("taxonomy_term--tags").addSort("name").getQueryObject() }
)
```
With:
```ts
const recipeCollections = await drupal.getResourceCollectionFromContext<DrupalTaxonomyTerm[]>(
  "taxonomy_term--tags", context,
  { params: getParams("taxonomy_term--tags").addSort("name").getQueryObject() }
)
```

### 5. Start the dev server

```bash
npm run dev
```

Open http://localhost:3000

---

## Daily workflow

```bash
# Start Drupal (if not running)
cd ~/projets/next-drupal && ddev start

# Start Next.js
cd ~/projets/next-app && npm run dev
```

---

## Project structure

```
~/projets/
├── next-drupal/       # Drupal 11 + DDEV
│   ├── .ddev/
│   ├── web/           # Drupal docroot
│   └── composer.json
└── next-app/          # Next.js 14 Umami frontend
    ├── components/
    ├── pages/
    ├── lib/
    └── .env.local
```

---

## Key credentials & config

| Item | Value |
|---|---|
| Drupal URL | https://next-drupal.ddev.site |
| Drupal admin user | `dsu-admin` |
| Drupal admin password | `Admin123` |
| OAuth Client ID | `next-drupal-client` |
| OAuth Client Secret | `next-drupal-secret-2024` |
| Revalidate Secret | `revalidate-secret-2024` |
| Next.js URL | http://localhost:3000 |

---

## Stack versions

| Component | Version |
|---|---|
| DDEV | v1.25.1 |
| Drupal | 11.3.x |
| PHP | 8.3 |
| MariaDB | 11.8 |
| Node.js | v18+ |
| Next.js | 14.2.x |
| next-drupal | 2.0.1 |
| drupal/next | 2.1.x |
