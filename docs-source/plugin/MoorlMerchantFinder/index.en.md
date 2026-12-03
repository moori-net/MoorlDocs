---
description: "Display stores, dealers and partners in Shopware. Help visitors find nearby locations in a searchable list and on an interactive map."
tags:
  - Store locator
  - Merchant search
  - Location directory
  - OpenStreetMap
  - Shopping Experiences
  - Shopware 6.7
---

# Store Locator | Base Version

Publish a directory of your stores, dealers or partners in Shopware. Visitors can search for nearby locations, see where the results are on the map and open a page with the address, opening hours and contact details for an individual location.

![Store Locator overview with the filter panel, results and map.](images/storefront-listing.png)

## Plugin Demo

A storefront demo is available for testing this plugin. The plugin can be tested at the following link:

- [https://demo-sw67.moori.net/MoorlMerchantFinder](https://demo-sw67.moori.net/MoorlMerchantFinder)


## Purchase the Plugin

This plugin can be purchased in the **Shopware Community Store**.

- [Shopware Community Store](https://store.shopware.com/en/search?search=MoorlMerchantFinder)


**Important note:** You need the Foundation Plugin, which is available free of charge: [moori Foundation](../MoorlFoundation/index.md)


## Requirements and setup

This version requires Shopware 6.7 with Storefront and moori Foundation 1.7.116 or later within the 1.7 series. Install and activate Foundation before activating Store Locator.

1. Open **Content → Store Locator** and create a location. Enter its name and address, select the Shopware country and check the map position. Set the location to **Active** and save.
2. Open **Content → Shopping Experiences**. Choose one of the supplied layouts, **Store Locator Listing A**, **Store Locator Listing B** or **Store Locator Listing C**, or create a layout with the location listing and filters. Include the Foundation map element to display markers.
3. Assign the layout to an active category in your storefront navigation. Make sure that category is available in every sales channel where you want to publish the locator.
4. Open **Extensions → My extensions**, choose **Configure** for Store Locator and set **Main page with store locator** to that category. The search form and links back to the overview use this setting.
5. Check the category in the relevant storefront. Try a postcode or city, select a radius and open a result's detail page. If the map consent setting is enabled, accept the map in the storefront to see it.

### Try it with sample locations

Use **Install demo** in the Store Locator overview or open **Settings → Extensions → Demo Assistant** and choose **MoorlMerchantFinder**. Install the **Standard** package for a test storefront. It adds 30 example locations in Germany, Austria and Switzerland, creates a **Store Locator** category with a listing layout and sets that category as the main locator page. The separate **Usergroups** package installs an Administration role for managing the locator. [Foundation Demo Assistant](../MoorlFoundation/demo-assistant.en.md)

## Manage locations

The Administration overview lists your location records. Open a row to edit it or add a new location. Use one record per physical location so addresses, map pins and opening hours can be maintained independently.

![Store Locator overview in Shopware Administration.](images/admin-merchants.png)

| Field or group | What to enter |
| --- | --- |
| General and content | Public name, teaser, description and logo or image. Use the Administration language selector to maintain translated fields. |
| Address and location | Street, number, postcode, city and country. Check the latitude and longitude against the map. You can enter coordinates manually or enable automatic location detection for the address. |
| Contact and opening hours | Phone, email, website and online shop links, plus weekly opening hours and the local time zone. The Website and Shop buttons can link to different destinations. |
| Visibility | Enable **Active** to publish the location. Leaving the sales channel assignment empty makes the entry eligible for all sales channels. You can also limit visibility to a customer group or to assigned customers. |
| Relations and map markers | Link categories, tags and product manufacturers to support the corresponding filters. Set an individual marker or use the default and highlighted markers from the plugin configuration. |
| Layout and SEO | Assign a detail layout and maintain the translated SEO title, description, keywords and URL. |

![A location record in Shopware Administration.](images/admin-merchant-detail.png)

Automatic address lookup can use OpenStreetMap Nominatim through Foundation. Confirm that the resolved coordinates match the location before publishing, especially if the shop address is in a shopping centre or has several entrances.

## Configure the listing and the map

The supplied listing layouts combine a location listing, a filter panel and the Foundation map. In Shopping Experiences, adjust the positions of those elements and the list or grid presentation. For a searchable directory, use the listing's **Automatic** source. The listing element also supports filtering the data source by a location's **Type** value.

In the Store Locator configuration, **Listing options** controls the available storefront filters. Search options based on a relation need matching values in the location records.

![Listing filters in the Store Locator configuration.](images/admin-config.png)

| Option | Effect |
| --- | --- |
| Radius | Visitors enter a postcode or city and a radius. The listing shows locations within that radius once a search origin has been resolved. |
| Text search | Adds a search field to the merchant list for terms such as a location name. |
| Country | Visitors filter by country. **Preselected countries** apply when the visitor has made no country selection. |
| Tag and manufacturer | Visitors narrow results using the tags or manufacturers assigned to locations. |
| Category | Choose a category filter, a filter based on children of the current navigation category or links to category pages. |

**Merchant Results** controls which fields appear on the standard result cards. This includes the name, logo, address, teaser, opening hours, links, contact buttons and relations. **Show search location** can mark the origin and search radius on the map. **Marker settings** controls the default marker and the marker for featured locations. Manage the markers themselves in Foundation.

The **Open Street Map** section of the Foundation configuration controls the tile URL, attribution, map interactions, zoom, consent and distance unit. The default tiles come from OpenStreetMap. [Foundation map configuration](../MoorlFoundation/index.en.md#open-street-map)

### Radius and sorting

The radius and result distances use straight-line distance from the resolved search origin to the saved coordinates for each location. Select kilometres (`km`), miles (`mi`) or nautical miles (`nm`) under Foundation's **Unit of measurement** for the relevant sales channel. The search radius and displayed result distances use the same unit.

With a resolved search origin, the default is nearest first. Equal distances are ordered by location ID so results have a consistent order across pages. A valid sorting selected by the visitor takes precedence. Without a resolved origin, the listing uses its usual sorting.

![A ten-mile radius around Berlin with nearest-first results and distances in miles.](images/storefront-radius-search.png)

## Publish location detail pages

Keep **Enable merchant detail pages** on in the plugin configuration. For the standard cards and map popups, a location's **Show CMS page** switch controls the **More** link. Use the location's **Active** status and its visibility settings to control access to the page.

A layout assigned directly to the location takes precedence over **Default merchant detail cms page** in the plugin configuration. With neither layout set, the plugin uses **Store Locator Default**. The supplied layout shows the location map, image, address, opening hours, contact details and description. In **Shopping Experiences**, customise the layout and map elements to the location fields. The **Meta** element can show contact links, tags, manufacturers and a link back to the directory.

Shopware generates a detail SEO URL from the location's translated name by default. You can enter a translated SEO URL in the location record. Edit the **Store detail page** template in Shopware's SEO settings to adjust the pattern for all locations.

![Published location detail page with the map and location information.](images/storefront-merchant-detail.png)

## Search form, storefront search and products

- Add the **Search form** CMS element to another Shopping Experience, such as a home page. It sends a postcode or city to **Main page with store locator**. Enable the radius filter on that listing so it uses the search location.
- Use **Advanced search** to turn merchant results and suggestions in the shop's search on or off separately and limit the number of results in each view. The optional **Search config** and **Suggest config** sections let you customise their listing presentation. [Foundation advanced search](../MoorlFoundation/advanced-search.en.md)
- To connect products to locations, use the **Store Locator** tab of a product or the stock relations of a location. In **Listing options**, **Merchant filter for product listing** uses those assignments. **Nearby filter for product listing** also uses a location and radius to filter linked products.

## Import and export locations

Select the **[moori] Store Locator** profile in Shopware's Import/Export module. For a CSV template, export an existing record, then fill in the required data for your locations. Check IDs when updating existing records and verify the country and coordinates before importing the full file. Start with a small file and check the imported records in Administration and the storefront.

## Optional extensions

Install the separate **Store Locator | Pick-Up & Collect Add-On** (`MoorlMerchantPicker`) to let shoppers select a nearby merchant and to support notifying the selected merchant by email when an order is placed. **Merchant selection** in the base plugin's configuration supplies options for this picker, including the result limit, search radius, country, tags and layout.

Automatic translation of selected location fields uses Foundation Premium. For manual translations, use the language selector in the location editor. [Foundation Premium features](../MoorlFoundation/features-premium.en.md)

## Troubleshooting

| What you see | What to check |
| --- | --- |
| The overview appears but a location is missing | Check **Active**, the sales channel, any customer restrictions and the filters configured for the listing source. |
| The list works but the map is hidden or empty | Check that the layout includes the map and that the browser has accepted map consent where required. Verify the tile provider settings and the coordinates of the visible locations. |
| A postcode or city returns no nearby locations | Check the country filter, the resolved search origin, the distance unit and the coordinates on the location records. Increase the radius to see whether results are available farther away. |
| A location has no **More** link | Check **Enable merchant detail pages**, the location's **Show CMS page** switch and its listing card settings. |
