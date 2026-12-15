---
title: "How to Use AzonPress with Gutenberg Blocks"
title_tag: "AzonPress Gutenberg Blocks Guide | Azonpress Documentation"
meta_description: "Add Amazon products, tables, product cards, pros and cons, buttons, and ratings with the AzonPress Gutenberg blocks. Learn what each block does and start today!"
---

# How to Use AzonPress with Gutenberg Blocks

AzonPress adds its own blocks to the WordPress block editor. With them, you can show Amazon products, tables, product cards, pros and cons, notices, buttons, and ratings in any post or page.

## Add an AzonPress Block

Open your post or page in the block editor and click the **Plus (+) icon**. Search for **azonpress** and choose a block. Click **Browse all** if you don't see the block you need.

![AzonPress blocks in the WordPress block search](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/all-gutenberg-blocks.webp)

| Block | What it does |
| --- | --- |
| **Azonpress Amazon Block** | Shows Amazon products, bestsellers, and your saved tables |
| **Azp Single product** | Shows a card for one product |
| **Azp Pros and Cons** | Lists the good and bad points of a product |
| **Azp Call To Action** | Shows a title, a description, and a button |
| **Azp Notice** | Shows a message with a title |
| **Azp Notification** | Shows a short message without a title |
| **Azp Button** | Shows one button |
| **Azp Star Rating** | Shows a star rating |
| **Azp Product Collection** | Shows a saved [product collection](/guide/available-products-templates/product-collections#using-the-gutenberg-block) |

To style a block, select it and open the **Block** tab in the right sidebar.

## Azonpress Amazon Block

This block has five tabs. The block shows the content of the tab you choose.

> **Remember**, you need to [connect AzonPress with the Amazon API](/guide/configuring-amazon-api/configure-amazon-api) to search for Amazon products.

### Product Page

1. Type a product name in the search field and click **search**.
2. Click the products you want to show, or click **Select all**. Click **Load more from next page** to see more results.
3. In the right sidebar, choose a layout under **Azonpress Template**: **Grid**, **Box**, **List**, **Table**, **Widget**, or **Widget Small**.

![Product Page tab with selected products and the Azonpress Template options](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/product-page-under-azonpress-amazon-blocks.webp)

### Product Elements

Use this tab to add one part of a product instead of the full product. Search for a product, then choose one option below its name:

* **Text Link:** A text link to the product. You can change the **Link Text** and set **Open in New Window** and **Use nofollow Link**.
* **Product Image Link:** The product image with a link. Choose the small, medium, or large image.
* **CTA Link:** A buy button. Choose a **Button Style**, then set **Button Types** in the right sidebar to **Product Details Button** or **Add To Cart Button**.
* **Feature Box:** A ready-made box for the product. It has no settings.

![Product Elements tab with the four options of each product](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/product-elements-under-azonpress-amazon-blocks.png.webp)

### BestSeller List

1. Choose a category under **Select Product Category**.
2. Type a keyword in **Your Product Search Term**.
3. Set how many products to show in **Product Limit**.
4. Choose a layout under **Azonpress Template** in the right sidebar.

![BestSeller List tab with category, search term, and product limit](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/bestseller-list-under-azonpress-amazon-blocks.png.webp)

### Comparisons Tables

Choose one of your saved comparison tables under **Select a table**. If you have many tables, search for the name first.

![Comparisons Tables tab with the Select a table dropdown](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/comparisons-tables-under-azonpress-amazon-blocks.png.webp)

### Product Tables

Choose one of your saved product tables under **Select a table**.

![Product Tables tab with the Select a table dropdown](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/product-tables-under-azonpress-amazon-blocks.png.webp)

## Azp Single Product

This block shows a card with the image, title, subtitle, description, and button of one product.

Under **Select a data source**, choose how to add the product:

* **From URL source:** Paste the product link and click **Create template**. AzonPress fills in the product details. You can edit them after that.
* **Manual:** Type the product details and add the image yourself.

![Azp Single product block with the data source options](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/azp-single-product-block.webp)

> **Note**, **From URL source** works only when **Product Page Fetching** is turned on under **Settings → Appearance Settings**. It is on by default.

In the right sidebar, you can show a badge and change the text, content, button, image, typography, colors, and spacing of the card.

## Azp Pros and Cons

Type the good points under **Pros** and the bad points under **Cons**. Press **Enter** to add a new item.

In the right sidebar, **Pros Settings** and **Cons Settings** change the title and the icon of each list. You can also change the typography and the colors.

![Azp Pros and Cons block and its settings](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/azp-pros-and-cons-block.webp)

## Azp Call To Action

This block shows a title, a description, and a button. Like the single product block, it can take the details from a product link with **From URL source**, or you can choose **Manual** and type them.

Set the button text and link under **Button Settings** in the right sidebar.

![Screenshot of the Azp Call To Action block with Button Settings open](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/azp-call-to-action-block.webp)

## Azp Notice and Azp Notification

Use **Azp Notice** for a message with a title, for example a note about a price change. Use **Azp Notification** for a short message without a title.

Click the text in the block to change it. The right sidebar has the border, alignment, padding, typography, and colors.

![Azp Notice block and its settings](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/azp-notice-block.webp)

**Azp Notification** has the same kind of settings, but no title:

![Screenshot of the Azp Notification block and its settings](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/azp-notification-block.webp)

## Azp Button

This block shows one button. Open **Button Settings** in the right sidebar to set the **Button Text**, **Button URL**, **Open in new tab**, **Button Rel**, and **Button Size**. The default text is **Buy Now**.

![Screenshot of the Azp Button block with Button Settings open](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/azp-button.webp)

## Azp Star Rating

Click a star in the block to set the rating. Click the same star again to make it a half star.

In the right sidebar, change the **Star Number**, **Star Size**, **Star Spacing**, and **Star Alignment** under **Rating Settings**, and the **Star Color** under **Colors**.

![Screenshot of the Azp Star Rating block with Rating Settings open](/docs/public/images/getting-started/how-to-use-azonpress-with-gutenberg-blocks/azp-star-rating.webp)

To show a saved table or a custom product with a shortcode, read [Add Product Tables to Posts and Pages](/guide/getting-started/embed-amazon-custom-product-tables-into-posts-pages).
