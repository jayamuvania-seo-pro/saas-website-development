---
name: saas-website-development
description: >
  Full-stack SaaS website development skill. Use this whenever a user wants to build, redesign,
  or create a professional website for a business, agency, consultancy, SaaS product, or local
  service brand. Triggers on: "build me a website", "create a WordPress theme", "I need a website
  for my [business]", "build pages for my brand", "create a site like [competitor]", "design a
  website", "I want a website that competes with [X]", "set up a WordPress site", "create web pages
  for my agency". Also triggers when a user describes their business and wants an online presence —
  even if they don't say "website" explicitly. Do NOT use for single-page landing pages only, or
  for frontend web apps / dashboards (use frontend-design for those).
---

# SaaS Website Development Skill

Build a complete, competitive SaaS-style website for any brand — from a single WordPress theme
with all pages to a full content strategy that outranks competitors. Based on production patterns
proven at SpyRankup.com.

---

## Phase 1: Business Discovery

Before writing a single line of code, gather the following. Ask in one message rather than one
question at a time to respect the user's time:

```
1. Business name and tagline (or working tagline if none exists)
2. What the business does — the core service or product in one sentence
3. Target customer — who they are, where they are (local / national / global), what problem they have
4. Main services or products (list all, not just the top one)
5. Competitors — at least 2-3 URLs the user considers competitors or aspires to match
6. Brand personality — pick 3 words (e.g. "trustworthy, modern, approachable")
7. Primary CTA — what should a visitor do? (book a call, buy, sign up, get a quote)
8. Contact email and any social links to include in the footer
9. Colour preference — any existing brand colours, or leave to you?
10. Hosting — WordPress (self-hosted), or static HTML?
```

**If the user already answered some of these in their initial message, do not ask again.**
Extract what you have and only ask for what is missing.

---

## Phase 2: Competitor Research

Once you have the competitor URLs, research them using WebSearch or WebFetch:

- What pages do they have? (nav structure)
- What is their hero headline and primary value proposition?
- What services/features do they highlight?
- What CTAs do they use?
- What tone do they write in — formal, casual, technical, plain English?
- What are they NOT saying? (this is the gap your client can own)

Summarise your findings into a brief competitive brief:
- What the competition does well
- Where the gaps are
- 1-2 positioning angles the client can own that competitors are missing

This brief informs every page you write. Share it with the user before proceeding so they can
redirect if the angle feels wrong.

---

## Phase 3: Site Architecture

Based on the business type and competitive research, define the page set. Standard SaaS/agency
architecture:

| Page | Slug | Purpose |
|------|------|---------|
| Homepage | `/` | Hero, services overview, social proof, CTA |
| Services overview | `/services` | All services with links to individual pages |
| Service page (×N) | `/service-slug` | One per service, full content, competing for keyword |
| About | `/about` | Founder/team story, values, why us |
| Blog listing | `/blog` | All posts with filters, CTAs |
| Blog post | `/blog/post-slug` | Individual post with sidebar, share, related posts |
| Contact | `/contact` | Form, next steps, email, response promise |
| 404 | auto | Branded error page with quick links |
| Training (if applicable) | `/training` | Course/workshop offerings |

Add or remove pages based on the business. A SaaS product would add `/pricing`, `/features`,
`/integrations`. A local service business might not need `/training`.

Present the proposed architecture to the user and get sign-off before building.

---

## Phase 4: Design System

Define the design tokens before writing any PHP or HTML. These go in `style.css`:

**Colour palette** — choose based on brand personality:
- Dark/tech brands: near-black bg (`#080B0A`), accent colour, light text
- Light/professional brands: off-white bg, navy or dark green accent, charcoal text
- Never use pure `#000000` or `#ffffff` — always add a slight hue bias

**Typography scale:**
- `h1`: `clamp(2.2rem, 4.5vw, 3.8rem)`, weight 700, tight letter-spacing
- `h2`: `clamp(1.5rem, 2.8vw, 2.3rem)`, weight 600
- `h3`: `1.05rem`, weight 600
- Body: `17px` base, `line-height: 1.65`
- Mono: for labels, tags, code, meta — SF Mono stack

**CSS architecture:**
- All colours as CSS custom properties on `:root`
- Light/dark mode via `@media (prefers-color-scheme)` + `[data-theme]` override
- Use `clamp()` for all fluid spacing and font sizes
- Never use fixed pixel values for layout-defining measurements

**Components to define in `style.css`:**
- `.container` — max-width 1100px, auto margins, fluid horizontal padding
- `.btn`, `.btn-primary`, `.btn-outline`
- `.page-hero` — standard inner-page hero with glow effect
- `.post-grid`, `.post-card` — blog card layout
- `.reveal` — intersection-observer fade-in animation
- `.label` — small uppercase mono category label

---

## Phase 5: WordPress Theme Structure

Build a proper WordPress theme. Every file belongs in `theme/`:

```
theme/
├── style.css           # Theme header + ALL shared CSS
├── functions.php       # Theme setup, enqueue, nav registration
├── header.php          # <!DOCTYPE>, <head>, nav with dropdown + hamburger
├── footer.php          # Footer HTML + IntersectionObserver JS + wp_footer()
├── front-page.php      # Homepage (hero, services grid, process, blog preview, CTA)
├── page.php            # Generic page fallback
├── page-about.php      # Auto-used for page with slug "about"
├── page-services.php   # Auto-used for page with slug "services"
├── page-contact.php    # Auto-used for page with slug "contact"
├── page-[service].php  # One per service, slug must match exactly
├── home.php            # Blog listing (used when posts page is set in Reading)
├── single.php          # Individual blog post (SaaS layout with sidebar + share)
├── archive.php         # Category/tag archives
├── author.php          # Author profile pages
├── 404.php             # Branded 404 with quick links
└── index.php           # Fallback (required by WordPress)
```

### Critical WordPress rules

- **Never deploy to `index.php` at the server root** — it overwrites WordPress's core file and
  breaks the entire site including the REST API
- **Page slugs must exactly match template names** — `page-about.php` only loads for a page
  with slug `about`. If the slug is wrong, the template silently falls back to `page.php`
- **`home.php` only triggers when a Posts Page is set** in Settings → Reading → "A static page"
- **Deploy API may not create subdirectories** — keep all theme files at the theme root, no subfolders
- **Never use raw curl with inline PHP content to deploy files** — quote escaping always breaks
  PHP syntax and causes fatal errors that lock the admin out. Always write PHP to a local temp
  file first, then deploy using `python3 -c 'import json; print(json.dumps(open("file").read()))'`
  to safely encode the content
- **nav CSS selector must be `body>nav`** — using bare `nav` matches every `<nav>` element
  including footer navs, giving them the sticky header style
- **SVG featured images need direct `<img>` tag** — `the_post_thumbnail()` cannot render SVGs.
  Check `get_post_mime_type()` and use `wp_get_attachment_url()` directly for SVG files
- **btn-primary text must be `color:#fff`** — `color:#080B0A` (near-black) is invisible on the
  darker green used in light mode (`#16A34A`). Always use white text on green buttons
- **Settings → Reading 503 errors on Hostinger** — if wp-admin throws a 503 when saving reading
  settings, bypass it with a PHP script using `update_option('show_on_front', 'page')`,
  `update_option('page_on_front', $id)`, `update_option('page_for_posts', $id)`, then
  `flush_rewrite_rules()`
- **Trailing slash** — WordPress defaults to `/%postname%/`. Set to `/%postname%` via
  `update_option('permalink_structure', '/%postname%')` then `flush_rewrite_rules()`

### Navigation pattern

Always hardcode the nav links rather than using `wp_nav_menu()` with dynamic titles. WordPress
menus often inherit SEO plugin titles which break the nav display:

```php
$cur = $_SERVER['REQUEST_URI'];
// Services dropdown, then flat links for About, Training, Insights
// Mobile: hamburger with expandable Services sub-list
```

Services nav must be a **hover dropdown** showing all service pages with:
- Icon (14×14 SVG)
- Service name (bold)
- One-line description
- Footer row: "View all services" + "Free audit" links

---

## Phase 6: Content Writing

Every page must have real, competitive content — not placeholder text. Write to outrank
competitors by being more specific, more useful, and more honest.

### Homepage (`front-page.php`) must include:
- Hero: bold claim + subheadline + 2 CTAs + optional canvas/animation
- Services grid: 4-6 cards linking to service pages
- Process/how it works: 3-5 steps showing the client journey
- Why us / differentiators section
- Blog preview: latest 3 posts from WordPress loop
- Final CTA section

### Service pages must include:
- Hero with headline targeting the primary keyword
- Stats bar: 3-4 relevant industry statistics
- What is included: 6-8 deliverables as cards
- Process: week-by-week or phase-by-phase breakdown
- Who it is for: specific business types as a checklist
- Why us section: 2 columns — our approach + what you get
- Bottom CTA: specific to the service

### Blog post (`single.php`) SaaS layout:
- Header: category + read time + title + excerpt + author meta + share icons
- Featured image zone: 16:7 ratio, placeholder if no image set. Check MIME type — SVGs need
  `<img src="<?php echo wp_get_attachment_url($id); ?>">` not `the_post_thumbnail()`
- Two-column layout: article content (left) + sticky sidebar (right)
- Sidebar: share buttons (X, LinkedIn, Facebook, copy link), auto-generated TOC, CTA card
- Share buttons need `background:var(--bg)` not `transparent` — transparent is invisible in light mode
- Auto-inject CTA box after 3rd paragraph in content
- Tags, author card with fixed avatar size (`width:64px;height:64px` on the `img`), related posts at bottom
- Final CTA section

### Blog categories and posts (via PHP script):
Create categories with `wp_insert_term()` and posts with `wp_insert_post()`. Assign authors
with `wp_update_post(['ID' => $id, 'post_author' => $author_id])`. Always write scripts to a
local temp file and deploy with JSON encoding — never inline PHP in curl commands.

### SVG cover images for blog posts:
Generate themed SVG files in the uploads directory and attach with `wp_insert_attachment()` +
`set_post_thumbnail()`. WordPress needs SVG mime type enabled in functions.php:
```php
add_filter('upload_mimes', function($mimes) {
    $mimes['svg'] = 'image/svg+xml';
    return $mimes;
});
```

### Writing rules:
- No em dashes (`—`) — rewrite sentences with proper grammar instead
- No invented statistics — only use real, verifiable numbers
- Active voice throughout
- Sentences under 25 words where possible
- Every page ends with a CTA pointing to `/contact`

---

## Phase 7: Deployment

### Option A: Deploy API (if available)

```python
# deploy_theme.py — deploys all files from theme/ to wp-content/themes/[brand]/
import os, json, subprocess, glob

ROOT      = os.path.dirname(__file__)
THEME_DIR = os.path.join(ROOT, "theme")
API_URL   = "https://[domain]/wp-json/claude/v1/write-file"
API_TOKEN = "[token]"
WP_THEME  = "wp-content/themes/[brand-slug]"

def deploy_file(server_path, local_path):
    content = open(local_path).read()
    payload = json.dumps({"token": API_TOKEN, "filename": server_path, "content": content})
    result  = subprocess.run(
        ["curl", "-s", "-X", "POST", f"{API_URL}?_claude_token={API_TOKEN}",
         "-H", "Content-Type: application/json", "-d", payload],
        capture_output=True, text=True
    )
    try:    return json.loads(result.stdout).get("success", False)
    except: return False

for local_path in sorted(glob.glob(os.path.join(THEME_DIR, "**/*"), recursive=True)):
    if not os.path.isfile(local_path): continue
    rel         = os.path.relpath(local_path, THEME_DIR)
    server_path = f"{WP_THEME}/{rel}"
    ok          = deploy_file(server_path, local_path)
    print(f"  {'OK  ' if ok else 'FAIL'} {rel}")
```

### Option B: Zip for upload (always provide this as fallback)

```bash
# Build zip with correct folder structure for WordPress upload
mkdir -p /tmp/[brand]-build/[brand-slug]
cp theme/*.php theme/*.css /tmp/[brand]-build/[brand-slug]/
cd /tmp/[brand]-build && zip -r /tmp/[brand]-theme.zip [brand-slug]/
```

Then: wp-admin → Appearance → Themes → Add New → Upload Theme → select zip → Install → Activate

---

## Phase 8: WordPress Setup Checklist

After theme activation, run these steps via PHP scripts (not wp-admin — Hostinger and some
shared hosts throw 503 errors on Settings pages under load):

- [ ] **Create all pages** in wp-admin → Pages → Add New with the correct slugs
- [ ] **Set homepage and posts page** via script:
  ```php
  update_option('show_on_front', 'page');
  update_option('page_on_front', $home_page_id);
  update_option('page_for_posts', $blog_page_id);
  flush_rewrite_rules();
  ```
- [ ] **Remove trailing slash** via script:
  ```php
  update_option('permalink_structure', '/%postname%');
  flush_rewrite_rules();
  ```
- [ ] **Set page slugs correctly** — each slug must match its template filename exactly
- [ ] **Enable SVG uploads** in functions.php (see above)
- [ ] **Create blog categories** via `wp_insert_term()`
- [ ] **Set author bios** — Users → edit user → Biographical Info
- [ ] **Set featured images** on each blog post
- [ ] **Submit sitemap** — All in One SEO → Sitemaps → submit to Google Search Console
- [ ] **Update robots.txt** to block all setup scripts:
  ```
  Disallow: /fix-*.php
  Disallow: /setup-*.php
  Disallow: /update-*.php
  Disallow: /cleanup-*.php
  ```
- [ ] **Neutralise all setup scripts immediately** after running them — overwrite with `<?php // removed`

---

## Delivery Format

At the end of each build, deliver:

1. All theme files in `theme/` directory
2. `deploy_theme.py` script pre-filled with the client's domain and token
3. Rebuilt zip at `/tmp/[brand]-theme.zip`
4. A setup checklist (from Phase 8) tailored to what was actually built
5. A brief summary of the competitive positioning angle used

---

## Quality Standards

Before calling a build done, verify:
- Every page has a `<title>` via WordPress `title-tag` support (in `functions.php`)
- All images use `max-width:100%`
- Mobile nav hamburger works (test by inspecting)
- No em dashes anywhere in content
- All CTAs link to the correct URLs (not placeholder `#`)
- 404.php exists and is styled
- `home.php` shows fallback state when no posts exist yet
- No hardcoded domain names in PHP — always use `home_url()`
