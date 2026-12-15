---
title: "Add Product Tables to Posts and Pages"
title_tag: "Add Product Tables to Posts and Pages | Azonpress Documentation"
meta_description: "Show your AzonPress product tables, comparison tables, and custom products in any WordPress post or page with a shortcode or a block. Add your first table today!"
---

# Add Product Tables to Posts and Pages

After you create a table or a custom product in AzonPress, you can show it in any post or page. Copy its **shortcode** and paste it where you want the table to appear.

| What you want to show | Where to find it | Shortcode |
| --- | --- | --- |
| Product table | **Amazon Products** | `[azonpress_tables id="1"]` |
| Comparison table | **Amazon Comparisons** | `[azonpress_comparison id="1"]` |
| Single or multiple custom products | **Custom Products** | `[azp_custom_product id="1"]` |

The number is the **ID** of your own table or product. AzonPress writes it for you when you copy the shortcode.

## Copy the Shortcode

### Product Tables

Go to **Amazon Products** from the **WordPress Sidebar**, or to **Product Tables** from the **Amazon** dropdown in the **AzonPress Navbar**. Click the shortcode of your table to copy it.

![Shortcode of a product table in the Product Tables list](/docs/public/images/getting-started/embed-amazon-custom-product-tables-into-posts-pages/product-table-shortcode.webp)

### Comparison Tables

Go to **Amazon Comparisons** from the **WordPress Sidebar**, or to **Comparison Tables** from the **Amazon** dropdown in the **AzonPress Navbar**. Click the shortcode of your table to copy it.

![Shortcode of a comparison table in the Comparison Tables list](/docs/public/images/getting-started/embed-amazon-custom-product-tables-into-posts-pages/comparison-table-shortcode.webp)

> **Remember**, you need to [connect AzonPress with the Amazon API](/guide/configuring-amazon-api/configure-amazon-api) to get the **Amazon** dropdown in the **AzonPress Navbar**.

### Custom Products

Go to **Custom Products** from the **WordPress Sidebar** or **AzonPress Navbar**. Click the shortcode of your custom product to copy it. Custom products do not need the Amazon API.

![Shortcode of a custom product in the Custom Products list](/docs/public/images/getting-started/embed-amazon-custom-product-tables-into-posts-pages/custom-product-tables-shortcode.webp)

## Paste the Shortcode

1. Open the post or page in the **WordPress editor**.
2. Click the **Plus (+) icon** and add the **Shortcode** block. In the **Classic Editor**, paste the shortcode into the text.

   ![Screenshot of the Shortcode block in the block search](/docs/public/images/getting-started/embed-amazon-custom-product-tables-into-posts-pages/add-shortcode-block.webp)

3. Paste your shortcode into the block.
4. Click **Publish**, or **Update** if the post is already live.

![Comparison table shortcode in the Shortcode block and the Publish button](/docs/public/images/getting-started/embed-amazon-custom-product-tables-into-posts-pages/paste-comparison-table-shortcode-in-a-page.webp)

Here is a product table on the front end:

![Product table on the front end of a site](/docs/public/images/getting-started/embed-amazon-custom-product-tables-into-posts-pages/preview-of-product-table.webp)

And here are multiple custom products on the front end:

![Multiple custom products on the front end of a site](/docs/public/images/getting-started/embed-amazon-custom-product-tables-into-posts-pages/preview-of-custom-products.webp)

## Use a Block Instead

In the block editor, you can add product tables and comparison tables without a shortcode. Add the **Azonpress Amazon Block**, open the **Product Tables** or **Comparisons Tables** tab, and select your table.

![Screenshot of the Product Tables tab with the Select a table dropdown](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/product-tables-under-azonpress-amazon-blocks.png.webp)

To learn about all the blocks, read [Use AzonPress with Gutenberg Blocks](/guide/getting-started/how-to-use-azonpress-with-gutenberg-blocks).

To show a reusable list of products, read [Product Collections](/guide/available-products-templates/product-collections).

This is how you can show your AzonPress tables and custom products anywhere on your site!
