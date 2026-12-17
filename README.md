# Printer & Ink E-Commerce Storefront (Custom 3-Level Brand Filter)

A fullstack WordPress and WooCommerce e-commerce platform featuring a custom 3-level cascading category filter plugin (`woocommerce-brand-filter`) that guides shoppers from printer brand to family to exact printer model.

## What this project does

Finding compatible ink or replacement parts for a specific printer model is often frustrating on standard e-commerce sites, where customers must dig through hundreds of generic product listings. This platform solves that problem by combining a full-featured online storefront with a purpose-built, three-step guided selector: shoppers pick their printer brand, narrow down to the printer family, and select their exact printer model to jump straight to compatible products.

Under the hood, the platform leverages WordPress and WooCommerce for catalog management, shopping cart, checkout, payment processing, and tax calculation, while custom PHP and JavaScript code powers the dynamic category filtering experience. Storefront administrators can manage the entire printer-to-consumable hierarchy directly through standard product categories without touching code.

The site is designed for production reliability and fast page loads, integrating server-level page caching, web application firewall protection, automated backups, and a child-theme architecture that keeps visual customizations separate from upstream theme updates.

## Architecture

```mermaid
flowchart TD
    Client["Customer Browser / Storefront UI"]
    CDN_Cache["Apache + LiteSpeed Cache (.htaccess)"]
    WP["WordPress Core 6.8.3 + Electro Child Theme"]
    Plugin["Custom Plugin: WooCommerce 3-Level Category Filter"]
    WC["WooCommerce 10.4.3"]
    DB[("MySQL / MariaDB Database")]
    Payments["WooCommerce Payments & Stripe Tax"]
    Security["Wordfence WAF & Jetpack"]

    Client -->|"HTTPS Page Request"| CDN_Cache
    CDN_Cache -->|"Cache Miss / Dynamic Route"| WP
    WP -->|"Renders [wbf_form] Shortcode"| Plugin
    Client -->|"POST admin-ajax.php (Brand / Family Selection)"| Plugin
    Plugin -->|"get_terms(product_cat)"| WC
    WC -->|"SQL Queries (wp_terms, wp_term_taxonomy, wp_posts)"| DB
    WC -->|"Checkout & Tax Calculation"| Payments
    WP -->|"Security & Telemetry"| Security
```

See [docs/architecture.md](docs/architecture.md) for component responsibilities and step-by-step request flows.

## Tech Stack

| Layer | Technology | Why it was chosen |
| --- | --- | --- |
| CMS & Runtime | PHP / WordPress 6.8.3 | Provides mature content, user, and plugin management with a large ecosystem |
| E-Commerce Engine | WooCommerce 10.4.3 | Handles product catalog, hierarchical `product_cat` taxonomies, cart, and checkout |
| Custom Filtering | `woocommerce-brand-filter` (PHP + jQuery + `admin-ajax.php`) | Lightweight shortcode and AJAX endpoints for 3-level cascading category selection |
| Storefront Theme | Electro + `electro-child` (3.5.5) | Electronics-focused WooCommerce layout with safe child-theme override isolation |
| Page Builders | Elementor & WPBakery (`js_composer`) | Enables non-developer layout editing on storefront pages |
| Database | MySQL / MariaDB | Native relational storage for WordPress posts, taxonomies, and WooCommerce orders |
| Caching | LiteSpeed Cache + `.htaccess` rules | Reduces PHP/DB load with page caching and query-string normalization |
| Payments & Tax | WooCommerce Payments & Stripe Tax | Managed payment processing and automated sales tax calculation |
| Security & Ops | Wordfence, Limit Login Attempts, UpdraftPlus | Provides WAF protection, brute-force mitigation, and scheduled backups |

## Prerequisites

- **PHP** 8.2+ (with `mysqli`, `curl`, `gd`, `mbstring`, `zip` extensions)
- **Apache** with `mod_rewrite` enabled (or LiteSpeed Web Server)
- **MySQL** 5.7+ or **MariaDB** 10.4+
- Local stack such as **XAMPP** (no Node.js or Docker build step is required for runtime)

## Local Setup

1. **Place the repository in your local web root** (for example, `htdocs/<project-dir>` in XAMPP).
2. **Create the configuration file** from the sample template:
   ```powershell
   Copy-Item wp-config-sample.php wp-config.php
   ```
3. **Configure database and security keys** in `wp-config.php` using your local database credentials and freshly generated WordPress salts.
4. **Create and import the local database**:
   ```powershell
   mysql -u root -e "CREATE DATABASE storefront_local CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
   mysql -u root storefront_local < <database-dump>.sql
   ```
5. **Update site URLs** if running on a local domain (via WP-CLI or SQL `wp_options` update for `siteurl` and `home`).
6. **Start Apache and MySQL** and visit `http://localhost/<project-dir>` in your browser.
7. **Embed the custom filter** on any page or widget using the `[wbf_form]` shortcode.

## Environment / Configuration Variables

WordPress stores configuration constants in `wp-config.php` (not `.env`). Never commit real values.

| Name | Purpose | Example Placeholder |
| --- | --- | --- |
| `DB_NAME` | MySQL database name | `storefront_local` |
| `DB_USER` | MySQL username | `db_user` |
| `DB_PASSWORD` | MySQL password | `<your-db-password>` |
| `DB_HOST` | Database hostname | `localhost` |
| `DB_CHARSET` | Database character set | `utf8` |
| `AUTH_KEY`, `SECURE_AUTH_KEY`, `LOGGED_IN_KEY`, `NONCE_KEY` | Cryptographic keys for cookies and nonces | `<generated-64-char-secret>` |
| `AUTH_SALT`, `SECURE_AUTH_SALT`, `LOGGED_IN_SALT`, `NONCE_SALT` | Cryptographic salts for session security | `<generated-64-char-secret>` |
| `$table_prefix` | Prefix for WordPress database tables | `wp_` |
| `WP_CACHE` | Enables page caching integration | `true` |
| `WP_DEBUG` | Toggles WordPress debug mode | `false` |
| `WP_DEBUG_LOG` | Writes debug logs to `wp-content/debug.log` | `true` |
| `WP_DEBUG_DISPLAY` | Controls whether errors render in HTML | `false` |
| `FS_METHOD` | Filesystem access method for plugin/theme updates | `direct` |
| `WP_AUTO_UPDATE_CORE` | Automatic core update policy | `minor` |

## API Overview

The custom `woocommerce-brand-filter` plugin exposes two public AJAX endpoints through WordPress `admin-ajax.php`, alongside standard WordPress/WooCommerce endpoints.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/wp-admin/admin-ajax.php` (`action=wbf_get_child_categories`) | Accepts `parent_id` and returns HTML `<option>` elements for 2nd-level `product_cat` terms (Printer Family) |
| `POST` | `/wp-admin/admin-ajax.php` (`action=wbf_get_subchild_categories`) | Accepts `parent_id` and returns HTML `<option>` elements with category archive URLs for 3rd-level `product_cat` terms (Printer Model) |
| `GET` | `/wp-json/wc/v3/*` | Standard WooCommerce REST API for products, categories, and orders (requires API auth) |
| `GET` | `/wp-json/wp/v2/*` | Standard WordPress REST API for posts, pages, and media |

## Project Structure

```text
.
├── wp-admin/                             # WordPress admin dashboard and admin-ajax.php handler
├── wp-includes/                          # WordPress core libraries, taxonomy APIs, and routing
├── wp-content/
│   ├── plugins/
│   │   ├── woocommerce-brand-filter/     # Custom 3-level cascading printer brand/family/model filter plugin
│   │   ├── woocommerce/                  # Core WooCommerce e-commerce engine
│   │   ├── woocommerce-payments/         # Payment gateway integration
│   │   ├── stripe-tax-for-woocommerce/   # Automated tax calculation integration
│   │   ├── litespeed-cache/              # Server-level page and object caching
│   │   ├── wordfence/                    # Web application firewall and security scanner
│   │   └── ...                           # Page builders, SEO, wishlist/compare, and backup plugins
│   ├── themes/
│   │   ├── electro/                      # Upstream parent storefront theme
│   │   └── electro-child/                # Child theme for safe storefront customizations
│   └── mu-plugins/                       # Must-use hosting and migration helper scripts
├── images/                               # Static storefront and printer category graphics
├── .htaccess                             # Apache URL rewrite rules and LiteSpeed cache directives
├── wp-config-sample.php                  # Template for WordPress database and security configuration
└── license.txt                           # GNU General Public License v2 or later (WordPress core)
```

## Design Decisions

Key architectural choices are documented in the Architecture Decision Records:

- [ADR-0001: WordPress and WooCommerce with Electro Child Theme](docs/adr/ADR-0001-wordpress-woocommerce-platform.md)
- [ADR-0002: Hierarchical `product_cat` Taxonomy and `admin-ajax.php` for the 3-Level Filter](docs/adr/ADR-0002-hierarchical-taxonomy-brand-filter.md)
- [ADR-0003: LiteSpeed Cache and Managed Plugins for Performance, Payments, and Security](docs/adr/ADR-0003-litespeed-cache-and-modular-plugins.md)

## License

WordPress core and the Electro Child theme are licensed under the **GNU General Public License v2 or later** (see [license.txt](license.txt)). Custom plugin code (`woocommerce-brand-filter`): **All rights reserved** unless otherwise specified.
