# ADR-0003: LiteSpeed Cache and Managed Plugins for Performance, Payments, and Security

## Status
Accepted

## Context
A WooCommerce storefront with page builders, multiple extensions, and dynamic AJAX filtering can experience high PHP/database latency and elevated security exposure if deployed without caching, firewalling, and managed payment/tax integrations.

## Decision Drivers
- Minimize page load times and database queries for anonymous shoppers
- Offload PCI-compliant payment processing and multi-jurisdiction tax calculation
- Protect `wp-login.php`, `admin-ajax.php`, and storefront endpoints from abuse

## Considered Options
- Custom Nginx/Varnish caching and bespoke Stripe SDK integration
- Managed WordPress plugins: LiteSpeed Cache (`WP_CACHE = true`), WooCommerce Payments, Stripe Tax, Wordfence, and UpdraftPlus

## Decision
Adopt LiteSpeed Cache (with `.htaccess` rewrite rules and marketing query-string stripping), WooCommerce Payments + Stripe Tax for checkout, and Wordfence + Limit Login Attempts Reloaded + UpdraftPlus for security and backups.

## Consequences
### Positive
- Significant reduction in server-side PHP execution for cached storefront pages
- PCI compliance and tax rules are maintained by official plugin providers
- Built-in WAF, login throttling, and automated backup recovery

### Negative / Trade-offs
- Increases total plugin count, requiring coordinated testing before major WordPress/WooCommerce upgrades
- Cache invalidation rules must be accounted for when updating product categories or custom plugin markup
