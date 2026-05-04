# Sp3ndPay Documentation Instructions

## About this project

- This is the official documentation site for Sp3ndPay built on [Mintlify](https://mintlify.com)
- Sp3ndPay is a crypto checkout layer for buying from Amazon and eBay with Solana payments
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally
- Run `mint broken-links` to check links

## Terminology

Use these terms consistently:

- **"order ID"** not "order number" (though SP3ND-XXXXXX format is called "order number" in some contexts)
- **"marketplace"** not "store" or "retailer" when referring to Amazon/eBay
- **"wallet"** not "account" for crypto wallets
- **"checkout"** not "purchase flow" or "buying process"
- **"payment asset"** not "token" or "cryptocurrency" when referring to SOL/USDC/USDT
- **"delivery"** not "shipping" for the overall fulfillment process
- **"tracking"** not "monitoring" for order status
- **"cart preview"** not "product preview" for the pre-checkout view
- **"non-custodial"** not "self-custodial" or "decentralized"
- **"privacy-conscious"** not "anonymous" or "private"

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Connect Wallet**, Select **SOL**
- Code formatting for:
  - Order IDs: `SP3ND-184920`
  - URLs: `https://sp3ndpay.shop`
  - API endpoints: `/v1/products/preview`
  - Commands: `mint dev`
- Use realistic, professional tone (not marketing-heavy)
- State facts confidently without overselling
- Be transparent about limitations and restrictions

## Content boundaries

**Document:**
- User-facing features and workflows
- Supported marketplaces (Amazon, eBay)
- Payment options (SOL, USDC, USDT)
- Order tracking and delivery
- Privacy and security practices
- Public API (when available)

**Do NOT document:**
- Internal provider names or infrastructure
- Private API endpoints or internal tools
- Specific fulfillment partners
- Internal environment variables
- Admin or backend systems
- Exact service fee percentages (show in cart preview only)

## Brand voice

- **Realistic over marketing**: Sound like an engineer explaining, not selling
- **Concise over verbose**: Every sentence should earn its place
- **Technical credibility**: Use precise terms, not vague buzzwords
- **Neutral confidence**: State facts without overselling
- **Honest about limitations**: Don't hide restrictions or incomplete features

## Common patterns

**For introductions:**
```
[Product/Feature] is [what it is] for [who/what purpose].
```

**For feature descriptions:**
```
[What it does]. Perfect for [use case].
```

**For technical explanations:**
```
[How it works] — [why it matters].
```

## Links and references

Official Sp3ndPay links:
- Website: https://sp3ndpay.shop
- Telegram: https://t.me/Sp3ndPay
- X/Twitter: https://x.com/Sp3ndPay
- Docs: https://docs.sp3ndpay.shop (this site)
