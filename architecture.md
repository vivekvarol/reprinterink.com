# System Architecture

This document describes the architecture of the e-commerce storefront, with a primary focus on the custom **WooCommerce 3-Level Category Filter** plugin (`wp-content/plugins/woocommerce-brand-filter/`).

## High-Level Architecture Diagram

```mermaid
flowchart TD
    Client["Customer Browser (HTML / jQuery)"]
    WebServer["Apache / LiteSpeed (.htaccess + LSCache)"]
    WPCore["WordPress Core 6.8.3"]
    Theme["Electro Parent + electro-child Theme"]
    CustomPlugin["Custom Plugin: woocommerce-brand-filter"]
    WooCommerce["WooCommerce 10.4.3"]
    MySQL[("MySQL / MariaDB (wp_terms, wp_term_taxonomy, wp_posts, wp_options)")]
    StripePay["WooCommerce Payments & Stripe Tax"]
    Security["Wordfence WAF & Jetpack"]

    Client -->|"1. HTTP/HTTPS Request"| WebServer
    WebServer -->|"2. Cache Hit -> Static Response"| Client
    WebServer -->|"3. Cache Miss -> index.php"| WPCore
    WPCore --> Theme
    Theme -->|"4. Executes [wbf_form] Shortcode"| CustomPlugin
    Client -->|"5. AJAX POST /wp-admin/admin-ajax.php"| WebServer
    WebServer -->|"6. Routes action=wbf_get_*"| CustomPlugin
    CustomPlugin -->|"7. get_terms('product_cat') / get_term_link()"| WooCommerce
    WooCommerce -->|"8. SQL Queries"| MySQL
    WooCommerce -->|"9. Payment & Tax APIs"| StripePay
    WPCore -->|"10. Request Filtering & Monitoring"| Security
```

## Component Responsibilities

- **Customer Browser (HTML / jQuery)**: Renders the 3-level `<select>` dropdown form (`#wbf-filter-form`), listens for `change` events, issues asynchronous `POST` requests to `admin-ajax.php`, and redirects the user when a final model is selected.
- **Apache / LiteSpeed (`.htaccess` + LSCache)**: Handles extensionless URL rewrites, WordPress front-controller routing (`index.php`), and LiteSpeed page caching with marketing query-string normalization (`utm*`, `fbclid`, `gclid`, `_ga`).
- **WordPress Core 6.8.3**: Provides request routing, shortcode execution (`add_shortcode`), AJAX action dispatching (`wp_ajax_*` / `wp_ajax_nopriv_*`), user authentication, and taxonomy APIs.
- **Electro Parent + `electro-child` Theme**: Supplies the responsive WooCommerce storefront UI while isolating custom CSS/PHP overrides in the child theme.
- **Custom Plugin (`woocommerce-brand-filter`)**: Implements the `[wbf_form]` shortcode and two AJAX handlers (`wbf_get_child_categories`, `wbf_get_subchild_categories`) that traverse a 3-level `product_cat` hierarchy (Brand → Printer Family → Printer Model).
- **WooCommerce 10.4.3**: Manages the `product_cat` taxonomy, product catalog, cart, checkout, and order lifecycle.
- **MySQL / MariaDB**: Persists all taxonomy terms (`wp_terms`), parent-child relationships (`wp_term_taxonomy`), product-to-category mappings (`wp_term_relationships`), and storefront data.
- **WooCommerce Payments & Stripe Tax**: External payment processing and automated tax calculation services invoked during checkout.
- **Wordfence WAF & Jetpack**: External-facing security firewall, login protection, and site monitoring.

## Data Flow

### Flow 1: 3-Level Cascading Category Filter (`[wbf_form]`)

1. **Initial Page Load**: A visitor opens a storefront page containing the `[wbf_form]` shortcode.
2. **Level 1 Population**: `wbf_display_form()` queries `get_terms(['taxonomy' => 'product_cat', 'hide_empty' => false, 'parent' => 0])` and renders top-level brands in `#brand-category-select`. Levels 2 and 3 start disabled.
3. **Brand Selection (Level 1 → Level 2)**: When the visitor selects a brand, inline jQuery sends a `POST` request to `/wp-admin/admin-ajax.php` with `action=wbf_get_child_categories` and `parent_id`.
4. **Level 2 Response**: `wbf_get_child_categories()` sanitizes `parent_id` with `intval()`, queries child `product_cat` terms, and returns HTML `<option>` tags. The browser populates and enables `#sub-category-select`.
5. **Family Selection (Level 2 → Level 3)**: Selecting a printer family triggers a `POST` to `/wp-admin/admin-ajax.php` with `action=wbf_get_subchild_categories` and `parent_id`.
6. **Level 3 Response & Redirect**: `wbf_get_subchild_categories()` queries grandchild terms, resolves each term's archive URL via `get_term_link()`, and returns `<option value="<url>">` tags. When the visitor selects a printer model in `#sub-sub-category-select`, JavaScript sets `window.location.href` to that category archive URL.

### Flow 2: Storefront Checkout & Tax Calculation

1. **Cart & Checkout**: After navigating to a printer model category and adding compatible ink/products to the cart, the customer proceeds to the WooCommerce checkout page.
2. **Tax & Payment**: WooCommerce invokes **Stripe Tax for WooCommerce** to compute applicable taxes and **WooCommerce Payments** to tokenize and process the payment.
3. **Order Persistence**: On confirmation, WooCommerce records the order in MySQL and updates inventory.

## Deployment Topology

- **No containerization**: There is no `Dockerfile` or `docker-compose.yml` in the repository; the application runs directly on a traditional LAMP/WAMP stack (Apache/LiteSpeed + PHP + MySQL/MariaDB).
- **Local Development**: Runs on XAMPP (`Apache` + `MySQL` + `PHP 8.2`), configured via `wp-config.php` with `WP_DEBUG_LOG` enabled and `WP_DEBUG_DISPLAY` disabled.
- **Production Hosting**: Configured for Apache/LiteSpeed shared or managed hosting with `.htaccess` `mod_rewrite` and LiteSpeed Cache (`WP_CACHE = true`), plus `wp-content/mu-plugins/` hosting helpers.
