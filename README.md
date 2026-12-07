# FORME

FORME is a responsive streetwear storefront preview built with HTML, CSS, and vanilla JavaScript. It includes a sample product catalog, search and category filters, and an interactive shopping bag.

## Preview status

This is a demo storefront, not a live shop. Product names, images, descriptions, and prices are samples. Checkout is disabled; the site does not collect payments, orders, or customer data and is not connected to suppliers or fulfillment.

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
