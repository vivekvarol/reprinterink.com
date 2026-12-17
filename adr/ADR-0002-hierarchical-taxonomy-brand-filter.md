# ADR-0002: Hierarchical `product_cat` Taxonomy and `admin-ajax.php` for the 3-Level Filter

## Status
Accepted

## Context
Customers shopping for printer ink or parts need to narrow down products by **Brand → Printer Family → Printer Model**. An earlier prototype (`assets/js/wbf-script.js`) targeted a Brand → Category → Product flow with separate JSON endpoints, but navigating directly to a printer model's category archive scales better when multiple compatible products exist per model.

## Decision Drivers
- Zero additional database tables or custom admin UI required for catalog managers
- Fast, progressive loading of child options without reloading the full page
- Seamless embedding anywhere on the storefront via a WordPress shortcode (`[wbf_form]`)

## Considered Options
- Custom database tables with a custom REST API (`/wp-json/...`) and React/JS frontend bundle
- Native WooCommerce `product_cat` 3-level hierarchy queried via WordPress `admin-ajax.php` (`woocommerce-brand-filter.php`)

## Decision
Implement the custom `woocommerce-brand-filter` plugin using WooCommerce's native `product_cat` taxonomy hierarchy (`parent = 0` → child → grandchild) and two WordPress AJAX actions (`wbf_get_child_categories` and `wbf_get_subchild_categories`) returning HTML `<option>` elements, embedded via `[wbf_form]`.

## Consequences
### Positive
- Store administrators manage brands, families, and models directly in WooCommerce → Products → Categories
- Minimal footprint (single PHP file with inline jQuery, no build pipeline needed)
- Direct redirect to `get_term_link()` displays all compatible products for the chosen printer model

### Negative / Trade-offs
- Currently omits WordPress nonce verification (`check_ajax_referer`) on the public AJAX handlers and leaves `assets/js/wbf-script.js` and `assets/css/wbf-style.css` un-enqueued
- Returning pre-rendered HTML `<option>` strings couples the backend response format to the `<select>` DOM elements
- Public `admin-ajax.php` POST requests bypass full-page caching unless cached separately
