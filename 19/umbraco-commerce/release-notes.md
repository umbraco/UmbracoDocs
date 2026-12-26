---
description: >-
  Get an overview of the things changed and fixed in each version of Umbraco
  Commerce.
---

# Release Notes

In this section, we have summarized the changes to Umbraco Commerce released in each version. Each version is presented with a link to the [Commerce issue tracker](https://github.com/umbraco/Umbraco.Commerce.Issues/issues) showing a list of issues resolved in the release. We also link to the individual issues themselves from the detail.

If there are any breaking changes or other issues to be aware of when upgrading, they are also noted here.

{% hint style="info" %}
If you are upgrading to a new major version, check the breaking changes in the [Version Specific Upgrade Notes](upgrading/version-specific-upgrades.md) article.
{% endhint %}

## Release History

This section contains the release notes for Umbraco Commerce 19, including all changes for this version.

#### 19.0.1 (21st Dec 2026)

* Fixed removing an order line that has properties in the backoffice, which failed with "No order line found with the given ID" ([#939](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/939)).
* Fixed the backoffice not saving an order's custom properties when only one is sent ([#940](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/940)).
* Fixed the Storefront API still updating an order line after a quantity of 0 removed it.
* Fixed the Storefront API bundle items update refusing valid requests and accepting lines from outside the bundle.
* Fixed a Storefront API batch update failing when an earlier entry in the batch removed a line.
* Fixed the stock check for products in a bundle, which now counts the bundle quantity times the item quantity, both when adding and when changing a quantity.
* Adding a product to a bundle that isn't on the order now fails with a validation error, and the Storefront API returns "not found". Before, the product was added as a separate line.
* Bundle IDs now always match exactly, including upper and lower case. The Storefront API bundle item endpoints return "not found" for an ID in a different case.

#### 19.0.0 (10th Dec 2026)

Umbraco Commerce 19 is the release for Umbraco CMS 19. For the breaking changes and what to update, see the [Version Specific Upgrade Notes](upgrading/version-specific-upgrades.md) article. You can also see [every issue fixed in this release](https://github.com/umbraco/Umbraco.Commerce.Issues/issues?q=label%3Arelease%2F19.0.0).

* Updated to Umbraco CMS 19 and .NET 11.
* Replaced Examine with Umbraco Search for product search, SKU lookups and store finders, following the change in Umbraco CMS 19. Rebuild the Umbraco Search content indexes after upgrading.
* Removed the legacy payment route. Payment callbacks now use only the Payment API at `/umbraco/commerce/payment/api/v1/`.
* Session orders are now checked when your code reads them, instead of on every page view. `ISessionManager.GetCurrentOrderAsync` never returns a finalized order.
* Added `CloseOpenPaymentAsync` to payment providers. When a started payment is reset, Commerce asks the provider to close the open payment at the gateway. A reset happens when the customer uses the cancel link or changes their basket. Stripe Checkout now expires the earlier Checkout Session, so only one session can be paid ([#895](https://github.com/umbraco/Umbraco.Commerce.Issues/issues/895)).
* Moved the analytics dashboard onto Umbraco Analytics UI, with a new date picker and summary tiles that drive the main chart.
* Removed versions 1 and 2 of the Management API refund endpoint. Version 3 now requires a `refundReason`.
* The Management API now returns custom property keys exactly as stored, instead of in camel case.
* Deprecated the older Storefront API payment method, shipping method and country currency endpoints. They will be removed in version 21.
* Removed code marked obsolete for removal in version 19 or earlier.
* Includes every fix released in Umbraco Commerce 18 up to and including 18.2.2.
