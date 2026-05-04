# Sp3ndPay Documentation Brief

Sp3ndPay is a crypto checkout layer for buying real-world products from Amazon and eBay using Solana-based payments. The product is built around a simple promise: paste a product link, review the cart, confirm delivery, pay from your wallet, and track the order with a single order ID.

This document is a content blueprint for the public Mintlify docs. It explains what the project does, the core user-facing features, the recommended documentation structure, and a realistic public API reference that can be shown without exposing internal providers, private infrastructure, or implementation details.

## 1. Project Overview

Sp3ndPay lets crypto holders shop from major online marketplaces without going through a traditional card checkout. Users paste an Amazon or eBay product URL into the Sp3ndPay dashboard, Sp3ndPay prepares a cart preview, shows estimated pricing, collects delivery details, and lets the user pay with supported crypto assets such as SOL, USDC, or USDT.

The product is designed for people who hold crypto and want direct spending utility without first off-ramping through an exchange, bank account, or debit card. It bridges the gap between on-chain funds and real-world retail by turning a marketplace product URL into a guided crypto checkout flow.

The public messaging should focus on:

- Buy from Amazon and eBay with crypto.
- Paste a product link instead of searching through a limited catalog.
- Preview product details before connecting a wallet.
- Pay with SOL, USDC, or USDT.
- Use a non-custodial payment flow where the user pays from their own wallet.
- Track the order from Created to Delivered with a single order ID.
- Receive the tracking ID by email so it is not lost.
- Use one dashboard for cart preview, delivery, payment, and tracking.

Sp3ndPay should not be described as a marketplace itself. A more accurate description is: Sp3ndPay is a crypto checkout and fulfillment interface for supported retail links.

## 2. Core Features

### Product Link Checkout

The main flow starts with a product URL. Users can paste Amazon product links, Amazon short links, or eBay item URLs. The dashboard should support examples such as:

```txt
https://www.amazon.com/dp/B0CDEMO123
https://amzn.to/example
https://www.ebay.com/itm/256000000000
```

After the user submits a link, Sp3ndPay prepares a cart preview. The preview can include the product title, image, source marketplace, quantity, subtotal, shipping estimate, tax estimate, service fee, and estimated total.

Important UX principle: the wallet should not be required before the user sees that the product can be loaded. The user should be able to paste a link and see the cart preview first. Wallet connection should happen only when the user is ready to continue toward payment.

### Marketplace Support

The initial public docs should focus on Amazon and eBay because those are the marketplaces shown in the landing page and dashboard. The language can leave room for more supported retailers later without overpromising.

Recommended wording:

```txt
Sp3ndPay currently focuses on Amazon and eBay product links. Support for additional retailers may be added over time.
```

Avoid saying "any online store" unless the backend really supports it. The landing can say "more retailers coming", but docs should be precise.

### Crypto Payments

Sp3ndPay supports crypto checkout with Solana ecosystem payments. Public docs should highlight SOL, USDC, and USDT as the primary supported payment options because these are the tokens exposed in the dashboard.

Recommended explanation:

```txt
When the cart is ready, users choose a supported payment asset, connect their wallet, and approve the transaction from their own wallet. Sp3ndPay displays the estimated total before payment, including available shipping, tax, and service fee information.
```

The payment flow should be described as non-custodial from the user's perspective: users keep control of their wallet and approve payment when ready. Do not claim that funds are escrowed, insured, or reversible unless those features exist.

### Delivery and Fulfillment

Delivery information is collected after the user is ready to continue with checkout. The dashboard supports delivery fields such as full name, phone number, country, address, address line 2, city, ZIP/postal code, state or region, and contact email.

The public docs can describe the fulfillment flow like this:

```txt
After payment confirmation, Sp3ndPay processes the order, coordinates purchase and fulfillment, and updates the order status as it moves through the lifecycle.
```

Supported delivery language should match the landing:

```txt
Sp3ndPay is designed for global checkout and supports delivery coverage across 48+ countries, depending on retailer availability, item restrictions, and destination-specific shipping rules.
```

This keeps it accurate without promising every product ships everywhere.

### Order Tracking

Every order should have a public tracking ID or order number that the user can use later. The dashboard includes a tracking panel where users can enter an order ID and see the order lifecycle.

Recommended lifecycle:

```txt
Created -> Paid -> Ordered -> Shipped -> Delivered
```

Optional terminal states:

```txt
Cancelled
Refunded
Failed
```

The docs should explain that users can track orders from the dashboard or through a direct tracking URL:

```txt
https://sp3ndpay.shop/track?order=SP3ND-123456
```

### Email Notifications

Sp3ndPay can send an email with the user's order ID and tracking link after checkout. This is important because the project currently avoids a full user account/database flow. The email acts as a simple recovery path for the order ID.

Recommended public wording:

```txt
After checkout, Sp3ndPay sends the order ID and tracking link to the email provided during delivery setup. Users can return to the tracking page anytime and enter the order ID to check progress.
```

Do not overpromise a full notification system unless it exists. For now, position email as order ID delivery and tracking recovery.

### Privacy and Wallet Screening

The landing page says:

```txt
No KYC under $10K. We screen wallets for OFAC compliance — nothing more, nothing less.
```

For docs, make this clearer and more careful:

```txt
For standard purchases below the published threshold, Sp3ndPay is designed to minimize unnecessary identity collection. Wallets may be screened for sanctions and compliance risk. Delivery information is collected only when needed to fulfill an order.
```

Avoid using terms like "anonymous" too strongly. A purchase still requires a shipping address, email, and wallet transaction. A better public phrase is "privacy-conscious checkout".

## 3. Recommended Mintlify Structure

The docs can be organized into 7 main sections. This is enough to feel complete without becoming bloated.

### Section 1: Introduction

Purpose: explain what Sp3ndPay is and who it is for.

Suggested pages:

- `overview.mdx` — What Sp3ndPay does.
- `how-it-works.mdx` — Link to cart to payment to delivery.
- `supported-marketplaces.mdx` — Amazon, eBay, and supported URL formats.

Key content:

- Sp3ndPay turns marketplace links into crypto checkout.
- Users do not need to connect a wallet just to preview a product.
- Supported assets include SOL, USDC, and USDT.
- Orders can be tracked by order ID.

### Section 2: Getting Started

Purpose: help a normal user complete their first order.

Suggested pages:

- `first-order.mdx` — Step-by-step user flow.
- `supported-wallets.mdx` — Solana wallet connection expectations.
- `payment-assets.mdx` — SOL, USDC, USDT and display currency.

Recommended first-order flow:

1. Open the Sp3ndPay dashboard.
2. Select Amazon or eBay.
3. Paste a product URL.
4. Review product preview and total.
5. Choose SOL, USDC, or USDT.
6. Connect wallet only when ready to continue.
7. Add delivery details.
8. Confirm the payment.
9. Save the order ID.
10. Track the order from the dashboard or tracking page.

### Section 3: Dashboard

Purpose: document the product UI that users interact with.

Suggested pages:

- `dashboard-overview.mdx` — Layout and panels.
- `cart-preview.mdx` — Product image, title, pricing, quantity.
- `delivery-details.mdx` — Address and email fields.
- `tracking-panel.mdx` — How to track an order ID.

Dashboard areas:

- Left panel: marketplace selector, product URL input, payment token, quantity.
- Center panel: waiting state, product preview, cart summary, delivery form.
- Right panel: order tracking, payment memo, supported tokens.

The dashboard should be described as a single-page checkout workspace rather than an account portal. Login can be introduced later if Privy or account history is added.

### Section 4: Orders and Tracking

Purpose: explain what happens after payment.

Suggested pages:

- `order-lifecycle.mdx` — Created, Paid, Ordered, Shipped, Delivered.
- `tracking-by-id.mdx` — How to use the order ID.
- `email-confirmations.mdx` — How tracking links are sent.
- `delivery-statuses.mdx` — Status definitions.

Status definitions:

- `Created`: the order has been created and is waiting for payment confirmation.
- `Paid`: payment has been detected and matched to the order.
- `Ordered`: the product has been sourced from the marketplace or fulfillment channel.
- `Shipped`: the order has shipment activity or carrier progress.
- `Delivered`: the order has reached the destination.
- `Cancelled`: the order could not be completed or was cancelled.
- `Refunded`: the order was refunded according to support review.
- `Failed`: the order could not be processed.

Tracking page behavior:

- User enters an order ID.
- The system returns the latest known status.
- The timeline highlights completed steps.
- If the ID is not found, the UI should show a clear error.

### Section 5: Security and Privacy

Purpose: set expectations without overclaiming.

Suggested pages:

- `non-custodial-payments.mdx` — Wallet-based payments.
- `privacy-first-checkout.mdx` — Minimal collection and delivery data.
- `wallet-screening.mdx` — Compliance checks.
- `safe-checkout-practices.mdx` — Tips for users.

Security points:

- Secret API keys are server-side only.
- Users approve payments from their wallet.
- Order IDs should be kept private enough to avoid unnecessary sharing.
- Delivery information is collected only when needed for fulfillment.
- Wallet screening may be required before processing.

Recommended caution:

```txt
Sp3ndPay will never ask users to share seed phrases, private keys, or wallet recovery phrases.
```

### Section 6: API Reference

Purpose: show a realistic public API surface that looks professional but does not expose private provider names or internal implementation.

This section can be written as a "Partner API" or "Checkout API" for future integrators. The examples can be realistic and stable, even if some endpoints are not publicly available yet.

Suggested pages:

- `api-reference/authentication.mdx`
- `api-reference/carts/create-cart.mdx`
- `api-reference/products/preview-product.mdx`
- `api-reference/orders/create-order.mdx`
- `api-reference/orders/get-order.mdx`
- `api-reference/payments/create-payment-intent.mdx`
- `api-reference/tracking/get-tracking-status.mdx`
- `api-reference/errors.mdx`

Recommended public base URL:

```txt
https://api.sp3ndpay.shop/v1
```

Recommended authentication:

```http
Authorization: Bearer sp3ndpay_live_xxxxxxxxx
Content-Type: application/json
```

Alternative if you want key-based partner auth:

```http
X-Sp3ndPay-Key: pk_live_xxxxxxxxx
X-Sp3ndPay-Secret: sk_live_xxxxxxxxx
Content-Type: application/json
```

Bearer auth is cleaner for public docs. Key + secret is more partner-style. Do not show the actual internal env variable names from the app.

### Section 7: Support and Roadmap

Purpose: explain where users go when something is unclear.

Suggested pages:

- `support.mdx` — Telegram, X, docs, support process.
- `faq.mdx` — Common questions.
- `roadmap.mdx` — Mobile dApp, browser extension, more retailers.

Official links:

- Documentation: `https://docs.sp3ndpay.shop`
- Telegram: `https://t.me/Sp3ndPay`
- X / Twitter: `https://x.com/Sp3ndPay`

Roadmap content can mention:

- Mobile dApp experience.
- Browser extension flow for shopping while browsing Amazon/eBay.
- More supported retailers.
- Account-based order history.
- Optional wallet login.
- Basic token swap before checkout.

## 4. Public API Reference Proposal

This API Reference is intentionally written as a polished public interface. It does not reveal internal infrastructure or provider names.

### Authentication

All API requests should be sent over HTTPS and authenticated with a server-side API key.

Example:

```bash
curl https://api.sp3ndpay.shop/v1/carts \
  -H "Authorization: Bearer sp3ndpay_live_xxxxxxxxx" \
  -H "Content-Type: application/json"
```

API keys should never be exposed in browser code. Frontend applications should call their own backend, and the backend should call Sp3ndPay.

### Product Preview

Use this endpoint to fetch basic product information from a supported marketplace URL.

```http
POST /v1/products/preview
```

Request:

```json
{
  "url": "https://www.amazon.com/dp/B0CDEMO123"
}
```

Response:

```json
{
  "product": {
    "marketplace": "amazon",
    "title": "Example Gaming Laptop",
    "image_url": "https://cdn.sp3ndpay.shop/products/example.jpg",
    "product_url": "https://www.amazon.com/dp/B0CDEMO123",
    "currency": "USD",
    "price": 124.99,
    "availability": "in_stock"
  }
}
```

Notes:

- The preview endpoint should not create an order.
- Product data can change between preview and checkout.
- Some URLs may fail if the item is unavailable, region-restricted, or unsupported.

### Create Cart

Creates a checkout cart from one or more marketplace URLs.

```http
POST /v1/carts
```

Request:

```json
{
  "items": [
    {
      "product_url": "https://www.amazon.com/dp/B0CDEMO123",
      "quantity": 1
    }
  ],
  "ship_to_country": "US",
  "ship_to_postal_code": "10001"
}
```

Response:

```json
{
  "cart": {
    "id": "cart_7K2pQ9",
    "status": "ready",
    "currency": "USD",
    "subtotal": 124.99,
    "shipping": 9.95,
    "tax": 9.06,
    "service_fee": 3.12,
    "total": 147.12,
    "expires_at": "2026-05-03T22:15:00Z",
    "items": [
      {
        "id": "item_01",
        "marketplace": "amazon",
        "title": "Example Gaming Laptop",
        "image_url": "https://cdn.sp3ndpay.shop/products/example.jpg",
        "quantity": 1,
        "unit_price": 124.99
      }
    ]
  }
}
```

Notes:

- Carts should expire after a short time because prices and availability can change.
- Shipping and tax may be estimated until a complete delivery address is provided.

### Update Shipping Address

Adds or updates delivery details for a cart.

```http
PATCH /v1/carts/{cart_id}/shipping
```

Request:

```json
{
  "shipping_address": {
    "name": "Alex User",
    "phone": "+1 555 123 4567",
    "line1": "123 Market Street",
    "line2": "Apt 4B",
    "city": "New York",
    "region": "NY",
    "postal_code": "10001",
    "country": "US"
  }
}
```

Response:

```json
{
  "cart": {
    "id": "cart_7K2pQ9",
    "status": "ready",
    "currency": "USD",
    "subtotal": 124.99,
    "shipping": 9.95,
    "tax": 9.06,
    "service_fee": 3.12,
    "total": 147.12,
    "shipping_address_status": "verified"
  }
}
```

### Create Order

Creates an order from a ready cart. This should happen after the user has reviewed the cart and provided delivery details.

```http
POST /v1/orders
```

Request:

```json
{
  "cart_id": "cart_7K2pQ9",
  "customer_email": "customer@example.com",
  "shipping_address": {
    "name": "Alex User",
    "phone": "+1 555 123 4567",
    "line1": "123 Market Street",
    "line2": "Apt 4B",
    "city": "New York",
    "region": "NY",
    "postal_code": "10001",
    "country": "US"
  }
}
```

Response:

```json
{
  "order": {
    "id": "ord_8nJ42rA",
    "number": "SP3ND-184920",
    "status": "created",
    "currency": "USD",
    "total": 147.12,
    "tracking_url": "https://sp3ndpay.shop/track?order=SP3ND-184920"
  }
}
```

Notes:

- The order starts as `created`.
- The order is not considered paid until payment is confirmed.
- The order number should be shown to the user and sent by email.

### Create Payment Intent

Creates payment instructions for the order.

```http
POST /v1/payment-intents
```

Request:

```json
{
  "order_id": "ord_8nJ42rA",
  "asset": "USDC",
  "network": "solana",
  "payer_wallet": "CsQc...mLFs"
}
```

Response:

```json
{
  "payment_intent": {
    "id": "pi_5sM1Lz8",
    "order_number": "SP3ND-184920",
    "asset": "USDC",
    "network": "solana",
    "amount": "147.12",
    "recipient": "sp3ndpay_destination_wallet",
    "memo": "SP3ND-184920",
    "status": "requires_payment",
    "expires_at": "2026-05-03T22:25:00Z"
  }
}
```

Notes:

- The frontend should display the payment amount, asset, recipient, and memo.
- The wallet transaction must include the correct memo or reference.
- The docs should not expose any fixed internal recipient address unless the production product truly intends that address to be public.

### Get Order

Fetches the latest order details.

```http
GET /v1/orders/{order_id_or_number}
```

Response:

```json
{
  "order": {
    "id": "ord_8nJ42rA",
    "number": "SP3ND-184920",
    "status": "ordered",
    "currency": "USD",
    "total": 147.12,
    "created_at": "2026-05-03T21:55:00Z",
    "updated_at": "2026-05-03T22:08:00Z",
    "tracking": {
      "current_step": "ordered",
      "steps": [
        {
          "name": "created",
          "completed": true,
          "timestamp": "2026-05-03T21:55:00Z"
        },
        {
          "name": "paid",
          "completed": true,
          "timestamp": "2026-05-03T22:01:00Z"
        },
        {
          "name": "ordered",
          "completed": true,
          "timestamp": "2026-05-03T22:08:00Z"
        },
        {
          "name": "shipped",
          "completed": false,
          "timestamp": null
        },
        {
          "name": "delivered",
          "completed": false,
          "timestamp": null
        }
      ]
    }
  }
}
```

### Track Order

Public tracking endpoint for order status lookups.

```http
GET /v1/tracking/{order_number}
```

Response:

```json
{
  "tracking": {
    "order_number": "SP3ND-184920",
    "status": "shipped",
    "status_label": "Shipped",
    "last_updated": "2026-05-04T15:20:00Z",
    "estimated_delivery": "2026-05-08",
    "steps": [
      "created",
      "paid",
      "ordered",
      "shipped",
      "delivered"
    ],
    "completed_steps": [
      "created",
      "paid",
      "ordered",
      "shipped"
    ]
  }
}
```

Public tracking should avoid exposing sensitive delivery address fields. It can show order status, item summary, and estimated delivery without returning full personal data.

### Error Format

Use one consistent error shape.

```json
{
  "error": {
    "code": "cart_expired",
    "message": "This cart has expired. Create a new cart to continue.",
    "request_id": "req_9Qt6mN3"
  }
}
```

Recommended error codes:

- `invalid_request`
- `unauthorized`
- `unsupported_marketplace`
- `product_unavailable`
- `cart_expired`
- `shipping_unavailable`
- `order_not_found`
- `payment_not_found`
- `rate_limited`
- `internal_error`

## 5. User Workflow for Docs

This workflow should be used consistently across user-facing docs and marketing pages.

### Before Wallet Connection

The user can:

- Open the dashboard.
- Select Amazon or eBay.
- Paste a product URL.
- Load a product preview.
- Review title, image, quantity, and estimated total.
- Choose a preferred payment asset.

This phase proves the product works before asking for wallet access.

### After Wallet Connection

The user can:

- Continue to delivery details.
- Add contact email.
- Confirm shipping address.
- Create a payment instruction.
- Approve the payment from their wallet.

### After Checkout

The user receives:

- Order ID.
- Tracking URL.
- Payment memo or confirmation details.
- Email with the tracking link if email sending succeeds.

The user can then:

- Return to `/track`.
- Enter the order ID.
- See status progression.

## 6. Copy Blocks for Mintlify Pages

### Short Product Description

```txt
Sp3ndPay lets you buy from Amazon and eBay with crypto. Paste a product link, review the cart, pay with SOL, USDC, or USDT, and track delivery from one dashboard.
```

### Developer Description

```txt
Sp3ndPay provides a checkout API and dashboard for turning supported marketplace URLs into crypto-payable orders. Developers can create carts, collect delivery details, generate payment instructions, and expose order tracking using a simple order ID.
```

### Security Description

```txt
Sp3ndPay is designed around non-custodial wallet payments, server-side API credentials, and privacy-conscious checkout. Users approve payments from their own wallet, while sensitive API credentials remain server-side.
```

### Tracking Description

```txt
Every order receives an order ID that can be used to check progress from Created to Delivered. Users can track from the dashboard, the public tracking page, or the link sent by email.
```

## 7. FAQ Ideas

### Do I need to connect my wallet to preview a product?

No. You can paste a supported Amazon or eBay link and preview the cart before connecting your wallet.

### Which tokens can I use?

Sp3ndPay currently focuses on SOL, USDC, and USDT for checkout.

### Which marketplaces are supported?

The current flow focuses on Amazon and eBay product URLs. Additional retailers may be added over time.

### How do I track my order?

Use your Sp3ndPay order ID on the tracking page. If you entered an email during checkout, the tracking link can also be sent to your inbox.

### Is Sp3ndPay custodial?

No. Users approve payments from their own wallet. Sp3ndPay does not ask for seed phrases, private keys, or wallet recovery phrases.

### Why do I need to enter a shipping address?

Delivery information is required to fulfill physical products. Sp3ndPay should only ask for delivery details when they are needed for checkout.

### What happens if a product cannot be shipped?

The checkout should return a clear unavailable or shipping-unavailable message. Users may need to choose another item, destination, or marketplace link.

## 8. What Not to Include Publicly

Do not include:

- Internal provider names.
- Private API base URLs.
- Real production secrets.
- Fixed payment recipient addresses unless intentionally public.
- Internal environment variable names from the production app.
- Claims that every Amazon/eBay product is supported.
- Claims that shipping is guaranteed to every country.
- Claims that purchases are fully anonymous.

Use public-facing terms instead:

- "Sp3ndPay Checkout API"
- "Sp3ndPay fulfillment network"
- "supported marketplace links"
- "supported payment assets"
- "privacy-conscious checkout"
- "order tracking by ID"

## 9. Suggested Mintlify Navigation

```json
{
  "navigation": [
    {
      "group": "Get Started",
      "pages": [
        "overview",
        "how-it-works",
        "first-order",
        "supported-marketplaces"
      ]
    },
    {
      "group": "Dashboard",
      "pages": [
        "dashboard-overview",
        "cart-preview",
        "delivery-details",
        "tracking-panel"
      ]
    },
    {
      "group": "Orders",
      "pages": [
        "order-lifecycle",
        "tracking-by-id",
        "email-confirmations"
      ]
    },
    {
      "group": "Security",
      "pages": [
        "non-custodial-payments",
        "privacy-first-checkout",
        "wallet-screening"
      ]
    },
    {
      "group": "API Reference",
      "pages": [
        "api-reference/authentication",
        "api-reference/products/preview-product",
        "api-reference/carts/create-cart",
        "api-reference/carts/update-shipping",
        "api-reference/orders/create-order",
        "api-reference/payments/create-payment-intent",
        "api-reference/tracking/get-tracking-status",
        "api-reference/errors"
      ]
    },
    {
      "group": "Support",
      "pages": [
        "faq",
        "support",
        "roadmap"
      ]
    }
  ]
}
```

