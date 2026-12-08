# MageSuite_Pagination

## Overview

- Module: `MageSuite_Pagination`
- Namespace: `MageSuite\Pagination`
- Package: `creativestyle/magesuite-pagination`
- GitLab repo: `magesuite/pagination`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Theme`: `Magento\Theme\Block\Html\Pager`, replaced by preference
  - theme-creativeshop (not declared): `Magento_Theme/templates/html/pager.phtml` (and the Aheadworks_RewardPoints pager override) call `hasInputSwitcher()` / `getUrlPattern()`; `Magento_Review/layout/catalog_product_view.xml` sets `use_ajax_review_url`
- Admin config: MageSuite tab, section `pagination`, group `configuration`
- ACL: `MageSuite_Pagination::config_pagination`
- Config reader: `Helper/Configuration.php`

## Summary

Replaces Magento's frontend pager block to give MageSuite listings SEO-friendly pagination URLs: on category pages the links keep the URL rewrite and current query, and the page-1 link drops the `p` parameter. It adds a configurable list of full action names on which the theme renders a page-number input ("input switcher") instead of page links, and an option to point review pagination at the review AJAX endpoint.

## Features

### 1. Pager preference

- Entry: `Block/Html/Pagination.php`, global preference for `Magento\Theme\Block\Html\Pager` in `etc/di.xml`
- Logic:
  - block data `use_ajax_review_url`: pager URLs go to `review/product/listAjax` with the product `id`, and the per-page limiter is hidden (also on action `review_product_listAjax`)
  - on `catalog_category_view`: URL built with `_current` + `_use_rewrite` + fragment; for page 1 the `p` param is removed while all other current query params stay (MGS-5887)
  - every other action falls back to the core `getPagerUrl()`
- Gotchas:
  - the preference affects every frontend pager (reviews, account lists, third-party grids), not only category listings
  - the page-1 URL is rebuilt from the current request query, not from the `$params` passed in
  - since KRG-2907 the product page renders the first review page server-side; the theme sets `use_ajax_review_url` on that review pager, so further pages still load from `review/product/listAjax`

### 2. Input switcher

- Entry: `Pagination::hasInputSwitcher()`, `getUrlPattern()`; admin field rendered by `Block/System/Form/Field/Actions.php`
- Config: `pagination/configuration/action_paths` (serialized array of `path` = full action name), default: `catalog_category_view`, `catalogsearch_advanced_result`, `catalogsearch_result_index`, `frontend_cache_warmup`, `brands_index_index`
- Logic:
  - true when the current full action name is in the list; the theme then renders a number input with `data-url-pattern`
  - the pattern is the pager URL for page `page` with `p=page` replaced by `p=[page]`, HTML-escaped
- Gotchas:
  - the `p=` string is hardcoded; a custom page var name breaks the pattern
  - the pattern is already HTML-escaped and the theme escapes it again (`escapeUrl` / `escapeHtml`), so `&` between query params is double-encoded

## Dead code

- `view/frontend/templates/pager.phtml`: not referenced by any layout or block (the block keeps the core template, overridden by the theme); it also uses undefined variables `$hasInputSwitcher`, `$lastPageNum`, `$urlPattern`

## Tests

- `Test/Unit/Block/Html/PaginationTest.php` (runs on the integration object manager): URL pattern, input switcher per action, per-page limiter hidden for the review AJAX action
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-pagination/Test/` (run as in `mgs-cli`)
- Not covered: the page-1 URL without `p` (the test from the MGS-5887 description is not in the repository)
