# Page Template Reference

Quick reference for common page patterns used across SaaS website builds.

## Stats Bar Pattern
Use after the page hero on any service page. Pick 3-4 real industry statistics.

```php
<div style="background:var(--bg-2);border-bottom:1px solid var(--border)">
  <div class="container">
    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:0;padding:2rem 0">
      <?php foreach ($stats as $i => $s): ?>
      <div style="text-align:center;padding:1rem 1.5rem;<?php echo $i < count($stats)-1 ? 'border-right:1px solid var(--border)' : ''; ?>">
        <div style="font-size:2rem;font-weight:700;color:var(--green);font-family:var(--mono)"><?php echo $s[0]; ?></div>
        <p style="font-size:.78rem;margin-top:.4rem;line-height:1.4"><?php echo $s[1]; ?></p>
      </div>
      <?php endforeach; ?>
    </div>
  </div>
</div>
```

## Feature/Deliverable Card Grid
Use for "What is included" sections. 6-8 cards per service page.

```php
<div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:1.5rem">
  <?php foreach ($items as $item): ?>
  <div style="background:var(--bg-2);border:1px solid var(--border);border-radius:var(--radius-lg);padding:1.75rem">
    <div style="width:28px;height:2px;background:var(--green);margin-bottom:1rem;border-radius:2px"></div>
    <h3 style="margin-bottom:.6rem"><?php echo $item[0]; ?></h3>
    <p style="font-size:.88rem"><?php echo $item[1]; ?></p>
  </div>
  <?php endforeach; ?>
</div>
```

## Two-Column Split Section
Use for "Who it is for" / "Why us" / "Our approach" sections.

```php
<div style="display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:start" class="split-grid">
  <div class="reveal"><!-- left content --></div>
  <div class="reveal"><!-- right content --></div>
</div>
<style>@media(max-width:680px){.split-grid{grid-template-columns:1fr!important;gap:2.5rem!important}}</style>
```

## Checklist List Item
Use for "Who this is for" bullet lists.

```php
<div style="display:flex;gap:.75rem;align-items:flex-start">
  <svg width="16" height="16" viewBox="0 0 16 16" fill="none" style="flex-shrink:0;margin-top:3px">
    <circle cx="8" cy="8" r="7" fill="rgba(34,197,94,.12)" stroke="rgba(34,197,94,.3)"/>
    <path d="M5 8l2 2 4-4" stroke="#22C55E" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
  </svg>
  <span style="font-size:.9rem;color:var(--text-2)"><?php echo $item; ?></span>
</div>
```

## Inline Blog CTA Box
Auto-inject after 3rd paragraph in blog posts. Also use manually in long-form content.

```php
<div style="background:var(--green-bg);border:1px solid rgba(34,197,94,.25);border-radius:var(--radius-lg);padding:1.75rem 2rem;margin:2.5rem 0;display:flex;gap:1.5rem;align-items:center;flex-wrap:wrap">
  <div>
    <h4 style="font-size:1rem;color:var(--white);margin-bottom:.3rem">CTA headline here</h4>
    <p style="font-size:.85rem;margin-bottom:0;color:var(--text-2)">Supporting sentence.</p>
  </div>
  <a href="<?php echo home_url('/contact'); ?>" class="btn btn-primary" style="white-space:nowrap;font-size:.82rem;flex-shrink:0">Button label</a>
</div>
```

## Process Steps (numbered)
Use for "How it works" sections. Works with weeks, months, or generic phases.

```php
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:2rem">
  <?php foreach ($steps as $i => $s): ?>
  <div class="reveal" style="background:var(--bg);border:1px solid var(--border);border-radius:var(--radius-lg);padding:2rem">
    <div style="font-size:2rem;font-weight:700;color:rgba(34,197,94,.15);font-family:var(--mono);margin-bottom:.75rem"><?php echo str_pad($i+1,2,'0',STR_PAD_LEFT); ?></div>
    <h3 style="margin-bottom:.5rem"><?php echo $s[0]; ?></h3>
    <p style="font-size:.88rem"><?php echo $s[1]; ?></p>
  </div>
  <?php endforeach; ?>
</div>
```

## Homepage Blog Preview Loop
Shows latest 3 WordPress posts. Goes on front-page.php.

```php
<?php
$posts = get_posts(['numberposts' => 3, 'post_status' => 'publish']);
if ($posts): ?>
<div class="post-grid">
  <?php foreach ($posts as $p):
    $cats = get_the_category($p->ID);
    $cat  = $cats ? $cats[0]->name : 'Insights';
  ?>
  <a href="<?php echo get_permalink($p->ID); ?>" class="post-card">
    <div class="post-tag"><?php echo esc_html($cat); ?></div>
    <h2><?php echo esc_html(get_the_title($p->ID)); ?></h2>
    <p><?php echo wp_trim_words(get_the_excerpt($p->ID), 20); ?></p>
    <span class="read-more">Read more →</span>
  </a>
  <?php endforeach; ?>
</div>
<?php endif; ?>
```

## functions.php Boilerplate

```php
<?php
function theme_setup() {
    add_theme_support('title-tag');
    add_theme_support('post-thumbnails');
    register_nav_menus(['primary' => 'Primary Menu', 'footer' => 'Footer Menu']);
}
add_action('after_setup_theme', 'theme_setup');

function theme_enqueue() {
    wp_enqueue_style('theme', get_stylesheet_uri(), [], '1.0');
}
add_action('wp_enqueue_scripts', 'theme_enqueue');
```

## style.css Theme Header

```css
/*
Theme Name: [Brand Name]
Theme URI: https://[domain]
Description: [Brand] Website Theme
Version: 1.0
Author: [Author]
*/
```
