# FORME

FORME is a responsive storefront preview for women and men, with streetwear, Crocs, a padded jacket, and an accessories page for watches and jewelry. The homepage includes an animated analog clock and an interactive lamp with selectable glow colors. Customer-supplied Crocs and jewelry photos are stored locally; clothing images were supplied by the user and some existing accessory photos are illustrative Pexels stock images. New product listings have no prices until the owner adds them. Built with HTML, CSS, and vanilla JavaScript, it includes sample catalogs, search and category filters, and interactive shopping bags.

The accessory photos are visual references only, not verified supplier items. They are sourced from [Pexels](https://www.pexels.com/) and used under the [Pexels license](https://www.pexels.com/license/):

- [Minimal white watch](https://www.pexels.com/photo/close-up-of-a-wristwatch-10997648/)
- [Classic metal watch](https://www.pexels.com/photo/wristwatch-in-black-and-white-20197656/)
- [Gold mesh bracelet](https://www.pexels.com/photo/bracelet-in-close-up-photography-12194303/)
- [Gold statement bracelet](https://www.pexels.com/photo/elegant-gold-bracelet-on-minimalist-display-40397446/)

Replace them with supplier-approved product photos before taking orders.

## Preview status

This is a storefront preview, not a complete online shop. Product names, images, descriptions, and existing prices are samples. USD sample prices were converted to MAD using an approximate 1 USD = 10.159864 MAD rate on December 9, 2026, then rounded to the nearest 10 DH; Crocs remain 150 DH. The newly added puffer jacket and accessories are listed without prices and cannot be added to the bag until priced. The branded watch's authenticity and all new product specifications need verification. Customers can enter their name, phone, city, and optional address in the bag to create a cash-on-delivery request. WhatsApp opens a prefilled message; the customer must tap Send, and the store must confirm availability, final price, and delivery manually before accepting the order. Customer details are sent only through WhatsApp and are not stored by the site. The site does not automatically confirm orders or accept online payments, and is not connected to suppliers or fulfillment.

## Publish the preview with GitHub Pages

The `main` branch has a GitHub Actions workflow at `.github/workflows/pages.yml`.

1. In the repository on GitHub, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Push to `main`, or run **Deploy static site to GitHub Pages** from the **Actions** tab.
4. When the workflow succeeds, open the site URL shown in the workflow run or in **Settings → Pages**.

The repository owner must enable Pages. The workflow cannot enable it with the default GitHub token.

## Before accepting orders

- Replace all sample products, prices, and images with products you are authorized to sell.
- Choose a store and supplier/fulfillment integration; verify delivery regions, costs, and estimated delivery times.
- Set up a supported payment provider and complete its business verification. Card and PayPal availability depends on the store's country and provider.
- Connect checkout, taxes, shipping, refunds, and customer support, then test a full order flow.
- Publish accurate privacy, terms, shipping, and returns policies before taking orders.

Do not put payment credentials, API secrets, or customer data in this static site.
