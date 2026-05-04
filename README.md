# Sp3ndPay Documentation

Official documentation for [Sp3ndPay](https://sp3ndpay.shop) - a crypto checkout layer for buying from Amazon and eBay with Solana payments.

## About Sp3ndPay

Sp3ndPay lets you buy real-world products from Amazon and eBay using SOL, USDC, or USDT. Paste a product link, review the cart, pay from your wallet, and track delivery with a single order ID.

## Documentation Structure

- **Get Started** - Overview, how it works, first order guide
- **Features** - Marketplaces, payments, tracking, delivery
- **Security** - Privacy practices and wallet screening
- **Support** - FAQ, contact info, roadmap
- **API Reference** - Partner API (coming soon)

## Local Development

This documentation is built with [Mintlify](https://mintlify.com).

### Prerequisites

Install Mintlify CLI:

```bash
npm i -g mintlify
```

### Run Locally

Start the development server:

```bash
mint dev
```

The docs will be available at `http://localhost:3000`.

### Check Links

Verify all internal and external links:

```bash
mint broken-links
```

## Project Structure

```
.
├── docs.json                 # Mintlify configuration
├── overview.mdx              # Landing page
├── how-it-works.mdx          # Process explanation
├── first-order.mdx           # Getting started guide
├── features/                 # Feature documentation
│   ├── marketplaces.mdx
│   ├── payments.mdx
│   ├── tracking.mdx
│   └── delivery.mdx
├── security/                 # Security and privacy
│   ├── privacy.mdx
│   └── wallet-screening.mdx
├── support/                  # Support resources
│   ├── faq.mdx
│   ├── contact.mdx
│   └── roadmap.mdx
└── api-reference/            # API documentation
    └── introduction.mdx
```

## Writing Guidelines

See [AGENTS.md](./AGENTS.md) for:
- Terminology standards
- Style preferences
- Content boundaries
- Brand voice guidelines

Key principles:
- Use active voice and second person ("you")
- Keep content concise and direct
- Be realistic, not marketing-heavy
- State facts confidently without overselling
- Be transparent about limitations

## Contributing

Contributions are welcome! Please:

1. Follow the style guide in AGENTS.md
2. Test locally with `mint dev`
3. Check for broken links with `mint broken-links`
4. Keep content under 70vh per page (40vh for simple pages)
5. Use realistic examples and avoid fake-sounding content

## Official Links

- **Website**: [sp3ndpay.shop](https://sp3ndpay.shop)
- **Documentation**: [docs.sp3ndpay.shop](https://docs.sp3ndpay.shop)
- **Telegram**: [t.me/Sp3ndPay](https://t.me/Sp3ndPay)
- **X/Twitter**: [@Sp3ndPay](https://x.com/Sp3ndPay)

## License

See [LICENSE](./LICENSE) for details.
