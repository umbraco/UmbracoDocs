---
description: >-
  Get an overview of the things changed and fixed in each version of Umbraco
  Commerce.
---

# Release Notes

In this section, we have summarized the changes to Umbraco Commerce released in each version. Each version is presented with a link to the [Commerce issue tracker](https://github.com/umbraco/Umbraco.Commerce.Issues/issues) showing a list of issues resolved in the release. We also link to the individual issues themselves from the detail.

If there are any breaking changes or other issues to be aware of when upgrading they are also noted here.

{% hint style="info" %}
If you are upgrading to a new major version, check the breaking changes in the [Version Specific Upgrade Notes](upgrading/version-specific-upgrades.md) article.
{% endhint %}

## Release History

This section contains the release notes for Umbraco Commerce 17 including all changes for this version.

#### 17.3.3 (21st Dec 2026)

* Fixed removing an order line that has properties in the backoffice, which failed with "No order line found with the given ID" [#939](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/939)
* Fixed the backoffice not saving an order's custom properties when only one is sent [#940](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/940)
* Fixed the Storefront API still updating an order line after a quantity of 0 removed it
* Fixed the Storefront API bundle items update refusing valid requests and accepting lines from outside the bundle
* Fixed a Storefront API batch update failing when an earlier entry in the batch removed a line
* Fixed the stock check for products in a bundle, which now counts the bundle quantity times the item quantity, both when adding and when changing a quantity
* Adding a product to a bundle that isn't on the order now fails with a validation error, and the Storefront API returns "not found". Before, the product was added as a separate line
* Bundle IDs now always match exactly, including upper and lower case. The Storefront API bundle item endpoints return "not found" for an ID in a different case

#### 17.3.2 (8th Dec 2026)

* Improved how the Storefront API handles order properties during checkout
* Stopped the Storefront API from deleting finalized orders
* Fixed servers in a load-balanced site running Commerce's database updates at the same time, which could stop a server from starting

#### 17.3.1 (2nd Dec 2026)

* Fixed the customer upgrade creating duplicate customers for emails that already had one, and merged the duplicates it created [#929](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/929)
* Fixed variant stock always reading 0 [#933](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/933)
* Fixed a finalized order with a discount moving to an error state when a payment callback adds payment details [#928](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/928)
* Fixed reading customers or gift cards cancelling other changes saved at the same time [#931](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/931)
* Fixed the Storefront API order endpoints returning an error instead of "not found" for an order that doesn't exist [#930](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/930)
* Fixed the Zero Value payment provider finalizing orders that still had an amount to pay
* Added a loading state to the Export dialog, which now stays open with an error when an export fails [#935](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/935)
* Fixed the Export and Print dialogs choosing the first language instead of the site's default language [#936](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/936)
* Fixed some backoffice screens showing no error when they can't load their data [#937](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/937)

#### 17.3.0 (23rd Nov 2026)

* Added customer methods to `IUmbracoCommerceApi` and a new Umbraco.Commerce.Testing package with builders that make Commerce models easier to use in unit tests [#914](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/914)
* Fixed orders in a non-base currency being finalized without a base currency exchange rate [#922](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/922)
* Fixed installing on SQLite failing with newer SQLite versions [#923](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/923)
* Fixed the order editor showing a currency's format template as plain text when it uses .NET number formats such as `{0:#,0.00}` [#924](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/924)
* Added a loading spinner to the order search [#926](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/926)

#### 17.2.13 (17th Nov 2026)

* Tightened permission checks in the backoffice so users only see the stores and data their sections and store access allow
* Fixed database transactions holding a thread while waiting for a free connection, which could slow sites under heavy order load

#### 17.2.12 (11th Nov 2026)

* Fixed finalizing an order overwriting a customer's saved name and external ID [#912](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/912)
* Fixed customers staying linked to a member after the member's email changed [#913](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/913)
* Customers now get the order's telephone number when an order is finalized, if they don't have one yet [#910](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/910)
* Fixed the customer import failing during upgrade when an order has a long address, city, postcode or telephone value [#915](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/915)
* Fixed saving a store dropping its abandoned cart landing page URL in its Deploy file [#918](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/918)
* Fixed unobserved task errors from session order checks [#917](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/917)
* Fixed the variants list loading slowly for products with thousands of variants, and fixed variant SKU search [#916](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/916)
* Fixed order email and print templates failing when billing or shipping details are missing
* Fixed bundled products not being restocked for each refunded or cancelled bundle
* Fixed a refund being sent with the placeholder reason, and Refund All now asks for a reason when partial refunds are off
* Fixed the Send Test Email button staying disabled until the To field loses focus
* Fixed analytics figures for percentage changes against empty periods and top buyers' order across pages. We also fixed period-over-period comparisons for popular discounts.

#### 17.2.11 (2nd Nov 2026) 

* Fixed the abandoned cart email failing when the customer's email address is not valid [#911](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/911)
* Fixed emails failing with an error when none of their recipient addresses are valid. The email is now skipped and a warning is logged
* Fixed links with more than one query parameter breaking in emails that add tracking parameters
* Fixed stock changes being saved even when the content save was cancelled or failed
* Fixed variant stock not syncing for every language, and decimal stock values not resetting correctly
* Fixed products not being found by a variant's SKU
* Fixed the Storefront API country and region endpoints not finding the region
* Fixed the refund reason not being saved when sent to the refund endpoint
* Fixed payment providers not being able to read a callback's request body more than once
* Fixed a duplicate payment or shipping method SKU showing a server error instead of a validation message
* Fixed a copied shipping package losing its weight
* Fixed the older pipeline shortcut methods replacing the built-in pipeline tasks
* Fixed duplicate API operation names on the Storefront country and region endpoints
* Fixed small backoffice display issues, including measurement field icons and units, the alias field hint, and settings left behind by deleted variants

#### 17.2.10 (27th Oct 2026)

* Fixed partially refunded orders being marked as fully refunded when opened in the backoffice. This happened when the payment provider reported a partial refund as a full refund. Orders already affected go back to Partially Refunded when opened again after updating the payment provider [#908](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/908)
* Fixed the Stock Forecast showing one day too few days remaining, and sales per day reading low across a clock change [#907](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/907)

#### 17.2.9 (26th Oct 2026)

* Fixed authorized orders being recalculated with the current discounts every time they were loaded or saved. An order placed with a discount that has since ended could no longer be saved. Discounts are now only recalculated when the order itself is edited [#904](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/904)
* Fixed store lists losing their filters, search, and page size after opening an item and going back. This affected the Orders, Carts and Customers lists, and other lists such as Gift Cards ([#903](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/903), [#768](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/768))
* Fixed adjusted product prices being cached across currencies, languages and regions, so one region could show another region's price [#905](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/905)
* Fixed signed-in members being able to share a cached adjusted price, including member group discounts
* Fixed culture-varying product properties being empty on unpublished products [#906](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/906)
* Fixed the Orders list showing no orders at all when one order had no order status or payment method
* Fixed the Customers list not showing the selected saved search after going back to it
* Fixed Ctrl, CMD, or Shift-click on list links so items open in a new tab or window
* Fixed shipping region change events reporting the previous country instead of the previous region
* * Fixed incorrect customer statistics, including spend, lifetime value, and average order value. Store summaries, refund rate, repeat customer and top buyer figures, and the Customers dashboard total are also fixed

#### 17.2.8 (19th Oct 2026)

* Fixed an expired or invalid payment link causing an endless redirect loop. The link now redirects once and shows the error [#902](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/902)
* Fixed the actions menu ("...") showing on screens that have no actions, such as the Orders list, where it opened an empty menu [#900](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/900)

#### 17.2.7 (5th Oct 2026)

* Fixed payment status refreshing when opening orders. Status changes and extra details from the provider now display correctly [#898](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/898)
* Fix Capture and Cancel Payment being available while an order has unsaved changes, which could charge the saved total instead of the edited one [#897](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/897)
* Fix setting order exchange rates failing on SQL Server with a "too many parameters" error on large stores [#887](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/887)
* Fixed SQL Server "too many parameters" errors on large stores when deleting customer tags, loading customer statistics, or bulk looking up customers

#### 17.2.6 (28th Sep 2026)

* Add notification events for when a Commerce customer is created, updated, or saved, so you can hook into customer changes. For example, to automatically create a linked Umbraco member.

#### 17.2.5 (22nd Sep 2026)

* Fix a SQLite connection setting that combined shared-cache mode with write-ahead logging, which could cause "database table is locked" errors
* Fix shipping rate tables showing a stray blank or plus symbol for empty rate entries

#### 17.2.4 (7th Sep 2026)

* Fix analytics dashboard widgets overlapping when the browser window is resized [#884](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/884)
* Fix custom cart filters registered via `WithCartAdvancedFilters()` being silently ignored [#885](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/885)
* Fix order cleanup failing on SQL Server with a "too many parameters" error on large stores [#887](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/887)
* Fix a crash on the first request after an unattended upgrade [#888](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/888)
* Fix a SQLite migration failure when upgrading a store with existing customer data [#889](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/889)
* Fix discount rule and reward provider setting descriptions not showing in the backoffice [#890](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/890)
* Fix the Variants tab not appearing when the Variants Editor property is inherited through a Content Type Composition [#891](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/891)

#### 17.2.3 (21st Aug 2026)

* Fix a startup crash on large stores during the customer data migration [#883](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/883)
* Fix cart cleanup failing with a foreign key constraint error on large stores [#882](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/882)
* Fix payment provider callback URLs trusting a spoofable `X-Original-Host` header

#### 17.2.2 (17th Aug 2026)

* Fix a backoffice crash when viewing an order linked to a customer by member key or another non-ID reference [#878](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/878)
* Fix data corruption from a discount migration that could invalidate member-group discount rules [#877](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/877)
* Fix missing database indexes causing slow order and order line deletes on large stores [#879](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/879)
* Fix missing price fields in the dynamic shipping rate range editor [#880](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/880)

#### 17.2.0 (12th Aug 2026)

* Add customer management, including customer records, addresses, communication history, and statistics that sync automatically from orders
* Add support for editing an order after it has been finalized and authorized, including changing line quantities, adding or removing lines, and reconciling discount and gift card codes
* Add partial capture support for payment providers, with the authorized and captured amount both shown in the transaction history
* Fix a database migration failure when importing customer records from legacy orders that have no first or last name [#876](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/876)

#### [17.1.12](https://github.com/umbraco/Umbraco.Commerce.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.1.12) (11th Aug 2026)

* Fix email rendering crash when there's no active HTTP request [#872](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/872)
* Fix cart cleanup timing out on stores with a large number of old carts [#874](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/874)

#### [17.1.11](https://github.com/umbraco/Umbraco.Commerce.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.1.11) (7th Aug 2026)

* Fix the Commerce section failing to load on CMS 17.6.0 [#868](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/868)

#### [17.1.9](https://github.com/umbraco/Umbraco.Commerce.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.1.9) (29th Jul 2026)

* Add logging to record why an order is moved to the error status, and when a payment is reset or redirected through a payment provider's cancel or error URL [#866](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/866)

#### [17.1.8](https://github.com/umbraco/Umbraco.Commerce.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.1.8) (27th Jul 2026)

* Fix a second order save being triggered while frozen prices were recalculating, which could cause a concurrency error
* Improve logging when an order calculation fails, so the underlying cause and order details are recorded
* Fix the cart becoming unusable when an order line's product can no longer be found [#863](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/863)
* Fix creating a product picker Data Type failing with a "property editor not found" error
* Fix product attribute and preset changes requiring the Settings section instead of the Commerce section

#### [17.1.7](https://github.com/umbraco/Umbraco.Commerce.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.1.7) (15th Jul 2026)

* Fix cart conversion "Reached Checkout" and "Purchased" totals drifting for past periods [#835](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/835)
* Fix the product picker in the discount rule editor losing store context
* Tolerate legacy member group names in discount rule settings [#839](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/839)
* Raise `CartAbandonedNotification` from the abandoned cart pipeline [#805](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/805)
* Guard against a null content node in `StockPropertyValueConverter` [#848](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/848)
* Fix a crash in the variant picker when a variant has no price [#829](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/829)
* Fix a `NULL dateTimeUtc` error in the transaction activity migration [#831](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/831)
* Preserve the original stack trace on errors surfaced by `PollyExecutionStrategyBase` [#815](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/815)
* Fix `DateTime` settings failing to parse space-separated values
* Reset (rather than cancel) the transaction when a customer abandons checkout [#789](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/789)
* Fix order transaction, export authorization, and top-buyers analytics bugs
* Use the CMS scope in `StoreTelemetryRepository` to avoid querying CMS tables against the Commerce database

#### [17.1.6](https://github.com/umbraco/Umbraco.Commerce.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.1.6) (8th Jul 2026)

* Fix a false-positive "transaction amount changed" exception in `BeginPaymentFormAsync`
* Fix a `NullReferenceException` when using dynamic shipping with no product measurements or no store location
* Fix a `NullReferenceException` when a dynamic shipping rate range provider alias cannot be resolved

#### [17.1.5](https://github.com/umbraco/Umbraco.Commerce.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.1.5) (28th May 2026)

* Fix payment form generation throwing "Order has changed and needs recalculating" exception when a customer is auto-assigned on payment start [#832](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/832)
* Preserve an existing customer reference on the order when a member logs in (only auto-assign when no reference is set)
* Surface `OrderCalculation` on `ShippingProviderContext` so realtime shipping providers can read in-progress totals during recalc [#850](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/850)
* Fix store dashboard order counts and revenue not matching the Analytics page [#840](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/840)

#### [17.1.4](https://github.com/umbraco/Umbraco.Commerce.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.1.4) (14th May 2026)

* Added search notifications events for orders, carts and gift cards [#824](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/824), [#827](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/827)

#### 17.1.3 (26th Feb 2026)

* Make `DiscountRuleContext` and `DiscountRewardContext` constructors public for custom `DiscountsPriceAdjuster` implementations
* Fix transaction fee not being tracked on `AuthorizeTransactionActivity`

#### [17.1.2](https://github.com/umbraco/Umbraco.Commerce.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.1.2) (19th Feb 2026)

* Updated the hashing depth of the realtime shipping rates calculator
* Fixed passing transaction fee on payment authorisation
* Add searching to Gift Cards [#765](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/765)
* Enable cachebusting for backoffice JavaScript assets [#793](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/793)
* Fix shipping and payment buttons in Cart order details [#820](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/820)
* Fix order CSV export [#822](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/822)

#### [17.1.1](https://github.com/umbraco/Umbraco.Commerce.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.1.1) (29th Jan 2026)

* Allow decimal input for percentage property editor [#817](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/817)
* Make `CompactSortableOrderNumberGenerator` and `INodeIdAccessor` public [#819](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/819)

#### 17.1.0 (22nd Jan 2026)

* 17.1.0 stable release

#### 17.1.0-rc1 (8th Jan 2026)

* Implemented new order caching layer with version based expiry for better load balancing support.
* Added support for a refund reason when refunding an order.
* Added Refund Rate analytics widget.
* Added Top 50 Buyers analytics widget.
* Added Low Stock analytics widget.
* Added browser titles to workspaces.
* Added UFM view template support to editable model properties.
* Fixed print templates not rendering if you don't have Settings section permission.
* Fixed variants content endpoints not returning data.

#### 17.0.0 (27th Nov 2025)

* Version 17 final release.

#### 17.0.0-rc1 (04th Nov 2025)

Initial release candidate for Umbraco v17. This release doesn't contain any new features; rather, it's a v17 compatibility release.

* Updated to Umbraco CMS v17.
* Upgraded all third-party dependencies.
* Removed all obsolete code flagged for removal in v17.
