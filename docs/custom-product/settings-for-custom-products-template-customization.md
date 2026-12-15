---
title: "Template Settings for Custom Products"
title_tag: "Custom Product Template Settings | Azonpress Documentation"
meta_description: "Change the layout, colors, link behavior, and button of your single and multiple custom products in AzonPress. Open the Settings panel and style your template now!"
---

# Template Settings for Custom Products

Every custom product template in AzonPress has its own **Settings** panel. Use it to choose a layout, change the colors, and control how the affiliate links work.

The panel is the same for single and multiple custom products. Multiple custom products have one more option, **Button Settings**.

## Open the Settings Panel

First, go to **Custom Products** from the **WordPress Sidebar** or **AzonPress Navbar**. Click the **Pencil Icon** of the custom product you want to change.

![Pencil icon of a single custom product in the Custom Products list](/docs/public/images/custom-product/settings-for-custom-products-template-customization/open-desired-singlw-custom-product.webp)

The **Settings** panel is on the right side of the editor. The product on the left shows your changes as you make them.

![Settings panel beside a single custom product](/docs/public/images/custom-product/settings-for-custom-products-template-customization/settings-sidebar-for-single-products.webp)

## Layout and Colors

* **Choose Template:** Pick one of two layouts. A single custom product has two card layouts. Multiple custom products can show as a grid or as rows.
* **Template Background Color:** The background of the product card.
* **Template Text Color:** The color of the normal text.
* **Template border Color:** The color of the card border.
* **Template Heading Color:** The color of the product title.
* **Template Primary Color:** The accent color of the template.

For each color, click one of the four ready-made colors or open the color picker to choose your own.

![Template layouts and colors in the Settings panel](/docs/public/images/custom-product/settings-for-custom-products-template-customization/single-products-settings-option.webp)

## Link Settings

* **Link Redirect Type:** The type of redirect AzonPress uses when a visitor opens the cloaked link of the product. Choose **301 Permanent**, **302 Temporary**, or **307 Temporary (alternative)**. The default is **302 Temporary**.
* **Open Links In New Window:** Turn this on to open the product link in a new window.
* **Use No Follow On Links:** Turn this on to add `nofollow` to the product links.
* **Add Additional Rel Attribute Tags:** Type more `rel` values for the product links, for example `sponsored`. Separate two or more values with a space or a comma.
* **Add Link Query Params:** Add a name and a value that AzonPress puts at the end of the product link, for example `utm_source` and `azonpress`. Click the **Plus** button to add another pair.

![Screenshot of the link settings in the Settings panel](/docs/public/images/custom-product/settings-for-custom-products-template-customization/link-settings.webp)

> **Note**, query params you add here replace the global params for that domain. If you leave these fields empty, AzonPress uses the params from [Affiliate Link Configuration](/guide/miscellaneous/affiliate-link-configuration).

## Button Settings for Multiple Custom Products

Open a multiple custom product the same way, with its **Pencil Icon**.

![Screenshot of the pencil icon of multiple custom products in the Custom Products list](/docs/public/images/custom-product/settings-for-custom-products-template-customization/open-desired-multiple-custom-products.webp)

The **Settings** panel has the same options, and **Button Settings** at the end.

* **Enable Button:** Turn this off to hide the button on every product card.
* To change the button text, type your own text in the field below the switch. The default is **Buy Now**.

![Settings panel of multiple custom products with Button Settings at the end](/docs/public/images/custom-product/settings-for-custom-products-template-customization/multiple-products-settings-options.webp)

## Save Your Changes

Click **Save Template** at the top or **Update & Save Template** at the bottom. Both buttons save the same changes. Click **Preview** to see the template on your site.

![Save Template and Update & Save Template buttons](/docs/public/images/custom-product/settings-for-custom-products-template-customization/single-products-save-template-or-update-&-save-template-button.webp)

Your template is now ready. To show it in a post or page, read [Add Product Tables to Posts and Pages](/guide/getting-started/embed-amazon-custom-product-tables-into-posts-pages).
