# ADR-0001: WordPress and WooCommerce with Electro Child Theme

## Status
Accepted

## Context
The storefront requires a full-featured e-commerce platform capable of managing a large catalog of printers and ink consumables, handling checkout, taxes, and payments, and allowing non-technical administrators to manage pages and products. Building a custom e-commerce backend from scratch would delay launch and require ongoing maintenance of payment, tax, and security infrastructure.

## Decision Drivers
- Rapid time-to-market with proven cart, checkout, and catalog management
- Support for hierarchical product categories and non-technical admin editing
- Safe separation between upstream theme updates and storefront-specific customizations

## Considered Options
- Custom fullstack application (e.g., Node.js/React + custom database schema)
- WordPress + WooCommerce with the Electro theme and `electro-child` child theme

## Decision
Use WordPress (`6.8.3`) and WooCommerce (`10.4.3`) paired with the Electro parent theme and `electro-child` child theme (`3.5.5`), extended by a dedicated custom plugin (`woocommerce-brand-filter`) for domain-specific navigation.

## Consequences
### Positive
- Out-of-the-box product catalog, cart, checkout, and admin dashboard
- Rich ecosystem for payments, taxes, SEO, and page building
- Child theme isolates custom styling and hooks from parent theme updates

### Negative / Trade-offs
- Coupled to WordPress PHP lifecycle and plugin compatibility across updates
- Requires active security hardening and caching plugins to maintain performance
