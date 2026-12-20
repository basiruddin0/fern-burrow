# Fern Burrow architecture

This page describes how the theme is organised at a high level. Theme source code is not included in this repository.

## Foundations

Fern Burrow is built as a section-based Shopify theme on Shopify's Skeleton foundation, following current Theme Store requirements for performance, accessibility, and merchant customisation. Templates are JSON-based so merchants can rearrange sections in the theme editor without editing code.

## Templates

The theme covers the full storefront surface: home, collection, product, cart, search, account, page, blog, and article templates, plus supporting templates for policies and utility pages.

## Design tokens

Colour schemes, typography (Instrument Serif for headings, Work Sans for body text), spacing, and corner radius are exposed as theme settings. The three presets are combinations of these settings, which keeps the design system consistent when a merchant changes direction.

## Performance and accessibility approach

Images are sized responsively, interactive elements are keyboard reachable, and motion respects reduced-motion preferences. Final Theme Store submission requires demo stores, documentation URLs, and Lighthouse checks, which are part of the current preparation work.
