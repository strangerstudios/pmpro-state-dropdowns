=== Paid Memberships Pro - Country and State Dropdown ===
Contributors: strangerstudios
Tags: paid memberships pro, pmpro, states, counties, provences
Requires at least: 5.2
Tested up to: 7.2
Stable tag: 0.5.7
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Converts state fields on the checkout, edit profile and order pages to dropdowns autopopulated based on the selected country. 

== Description ==

Converts state fields on the checkout, edit profile and order pages to dropdowns autopopulated based on the selected country.

Country and State Dropdown integrates with the following areas in Paid Memberships Pro:

* Billing fields (Checkout, edit user and orders page)
* Shipping Address on Membership Checkout add-on: https://www.paidmembershipspro.com/add-ons/shipping-address-membership-checkout/

== Installation ==

1. Make sure you have the Paid Memberships Pro plugin installed and activated.
1. Upload the `pmpro-state-dropdowns` directory to the `/wp-content/plugins/` directory of your site.
1. Activate the plugin through the 'Plugins' menu in WordPress.

== Frequently Asked Questions ==

= I found a bug in the plugin. =

Please post it in the GitHub issue tracker here: https://github.com/strangerstudios/pmpro-state-dropdowns/issues

= I need help installing, configuring, or customizing the plugin. =

Please visit our premium support site at https://www.paidmembershipspro.com for more documentation and our support forums.

= The state fields are not showing correctly for pre-existing users =

Existing users that have entered their State/Province before using this add-on may be required to update their profile while the Country and State Dropdown Add On is activated. This is usually caused by incorrect spelling of the State/Province. (This only affects the front-end of your site and won't affect the previously saved user meta)

= Some States/Provinces are missing or incorrect from the State/Province dropdown =

Not all countries may be fully supported regarding the State/Province list. If you find a fault with your country's State/Province list, please post it in the GitHub issue tracker here: https://github.com/strangerstudios/pmpro-state-dropdowns/issues

== Changelog ==
= 0.5.7 - 2026-12-09 =
* ENHANCEMENT: Renamed the Add On to "Country and State Dropdown" to match its Add On page. #86 (@kimcoleman)
* BUG FIX: Fixed the state dropdowns not loading on the Edit Member screen, and now preselecting the member's saved country and state there instead of the admin's. #81 (@dparker1005)
* BUG FIX: Fixed the state dropdowns not loading on a Member Profile Edit page with a custom slug, and loading on every page when no Billing page is set. #82 (@dparker1005)
* BUG FIX: Fixed the State User Field staying visible with the previous country's states when switching to a country with no states. #83 (@dparker1005)
* BUG FIX: Fixed Add New Order and Copy Order preselecting the billing country and state of order #1, and the Edit Order form showing the old country and state right after saving. #84 (@dparker1005)
* BUG FIX: Fixed the order's saved state carrying over to a different country when changing the billing country on Edit Order. #85 (@dparker1005)

= 0.5.6 - 2026-11-18 =
* ENHANCEMENT: Added the `pmprosd_default_state` filter to set a default state for the billing and mailing address fields. #79 (@dparker1005)
* BUG FIX: Fixed an issue where the state selected in a billing state user field on the profile page would not save. #78 (@dparker1005)
* BUG FIX: Fixed an issue where the mailing state field was shown when the Mailing Address Add On's "same as billing address" option was checked. #80 (@kimwhite)

= 0.5.5 - 2026-09-29 =
* SECURITY: Improved sanitization and escaping throughout the plugin to resolve Plugin Check security findings. #77 (@dparker1005)

= 0.5.4 - 2026-09-15 =
* BUG FIX/ENHANCEMENT: When the selected billing or shipping country has no states or provinces, the state field is now hidden and no longer required, instead of being shown as a required text field that could block checkout. Countries not included in the plugin's state data still show a text field. #76 (@kimwhite)

= 0.5.3 - 2026-04-30 =
* BUG FIX: Added compatibility with the order ID URL parameter introduced in Paid Memberships Pro v3.6. Without this fix, edits made on the admin Edit Order page would fall back to user meta or the default country. #75 (@dparker1005)

= 0.5.2 - 2025-06-26 =
* BUG FIX: Fixed an issue where the state dropdown will not be highlighted when the checkout form is submitted with an empty state field. #70 (@dwanjuki)
* BUG FIX: Fixed localized state strings with extra spaces. #72 (@mircobabini)

= 0.5.1 - 2025-03-14 =
* BUG FIX/ENHANCEMENT: Updated the billing country text field to have styling consistent with PMPro v3.1+. #65 (@andrewlimaza)
* BUG FIX/ENHANCEMENT: Now retaining shipping state and country values when a checkout submission fails. #68 (@dwanjuki)

= 0.5 - 2024-07-18 =
* ENHANCEMENT: Updated the frontend UI for compatibility with PMPro v3.1. #64 (@andrewlimaza)
* ENHANCEMENT: Now moving the Country field before the City field for better UX. #64 (@andrewlimaza)
* BUG FIX: Only using the `pmpro_longform_address` filter on pre-v3.1+ versions of PMPro (now the default behavior). #64 (@andrewlimaza)
* BUG FIX: Fixed error when the core PMPro plugin is not active. #61 (@JarrydLong)

= 0.4.4 - 2024-01-05 =
 * ENHANCEMENT: Moved Kosovo out of state options for Serbia. (@andrewlimaza)
 * ENHANCEMENT: Added states for Singapore and United Kingdom. (@andrewlimaza, @ipokkel)
 * ENHANCEMENT: Adjusted how we detect we're on the checkout page to be more reliable. (@andrewlimaza)
 * REFACTOR: Moved away from using a PHP global for state options and moved to a helper function to get a list of all states for all countries `pmprosd_states()` (@andrewlimaza)
 * BUG FIX: Fixed an issue where the `pmpro_default_country` would not be set for the Shipping Add On. (@andrewlimaza)
 
= 0.4.3 - 2023-10-05 =
* BUG FIX: Fixed an issue where the states/provinces dropdown wouldn't populate on page load.

= 0.4.2 - 2023-10-02 =
* BUG FIX: Fixed an issue where the country field wasn't storing correctly and causing issues with some sites and checkouts. (@JarrydLong)

= 0.4.1 - 2023-08-18 =
* BUG FIX: Fixed an issue with the Shipping Address Add On showing the field was an error when it wasn't.

= 0.4 - 2023-08-18 =
* ENHANCEMENT: Reworked the state dropdown logic to be more efficient and easier to maintain. (@JarrydLong)
* ENHANCEMENT: Added improved error handling on the empty fields when required to highlight error fields. (@dparker1005)
* BUG FIX: Fixed incorrect text domain which would cause issues with translations. (@mircobabini)

= 0.3 - 2021-02-12 =
* BUG FIX: Fixed a warning where $order variable wasn't present in certain cases like the profile page.
* BUG FIX/ENHANCEMENT: Fixed Italy state codes from numeric to 2 Letter ISO codes. @mircobabini
* ENHANCEMENT: Added in localization and default .pot file.
* ENHANCEMENT: Sanitize values where possible.
* ENHANCEMENT: Updated Country Region Selection library to latest version.

= 0.2 - 2020-04-09 =
* BUG FIX: Fixed issue where state dropdown fields weren't showing/working on billing page.
* BUG FIX: Fixed issue where fields weren't being added to the correct location on the checkout page via JavaScript.

= .1 =
* Initial Release
