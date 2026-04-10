# UUEA Marketplace Documentation

Comprehensive documentation for the USA-Uzbekistan Entrepreneurs Association B2B Marketplace.

## Documentation Structure

This documentation is built with [Mintlify](https://mintlify.com).

## Content Organization

### Documentation (`/en`)

#### Getting Started
- `introduction.mdx` - Platform overview and key features
- `quickstart.mdx` - 5-minute setup guide
- `features.mdx` - Comprehensive feature list

#### Marketplace
- `marketplace/overview.mdx` - Marketplace introduction and statistics
- `marketplace/browsing.mdx` - How to browse and discover companies
- `marketplace/search-filters.mdx` - Advanced search techniques
- `marketplace/company-profiles.mdx` - Understanding company profiles

#### Vendor Features
- `vendors/profile-setup.mdx` - Creating your business profile
- `vendors/shop-management.mdx` - Managing your online shop
- `vendors/product-showcase.mdx` - Displaying products effectively
- `vendors/messaging.mdx` - Communication best practices

#### Dashboard
- `dashboard/overview.mdx` - Dashboard navigation and features

#### Membership
- `membership/plans.mdx` - Plan comparison and pricing

## Screenshots

Documentation includes UI screenshots from the actual platform:

- `Home.png` - Homepage with hero section
- `Marketplace.png` - Marketplace browse view
- `Business Profile.png` - Company profile page
- `Vendor Shop.png` - Vendor shop with products
- `Vendor Dashboard.png` - Analytics dashboard
- `Membership Subscription.png` - Membership plans

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

```bash
# Install Mintlify CLI
npm i -g mintlify

# Navigate to docs directory
cd docs

# Start development server
mintlify dev
```

### Development

The documentation will be available at `http://localhost:3000`

### Building for Production

```bash
mintlify build
```

## Writing Documentation

### File Structure

Each documentation page is a `.mdx` file with frontmatter:

```mdx
---
title: Page Title
description: 'Brief description for SEO'
---

## Content starts here

Your markdown content with MDX components...
```

### Available Components

Mintlify provides rich components:

- `<Card>` - Feature cards
- `<CardGroup>` - Card containers
- `<Accordion>` - Collapsible sections
- `<AccordionGroup>` - Accordion containers
- `<Tabs>` - Tabbed content
- `<Steps>` - Step-by-step guides
- `<CodeGroup>` - Code examples
- `<Note>` - Information callouts
- `<Warning>` - Warning messages
- `<Tip>` - Helpful tips
- `<Check>` - Checkmarks
- `<Info>` - Info boxes

### Adding Images

Place images in the docs root and reference them:

```mdx
<img src="/Marketplace.png" alt="Marketplace" />
```

## Customization

### Brand Colors

Defined in `mint.json`:

```json
{
  "colors": {
    "primary": "#1EB53A",
    "light": "#1EB53A",
    "dark": "#002868"
  }
}
```

### Navigation

Update `mint.json` to modify navigation structure:

```json
{
  "navigation": [
    {
      "group": "Getting Started",
      "pages": [
        "en/introduction",
        "en/quickstart"
      ]
    }
  ]
}
```

## Analytics

Add analytics tracking in `mint.json`:

```json
{
  "analytics": {
    "ga4": {
      "measurementId": "G-XXXXXXXXXX"
    }
  }
}
```

## Search

Mintlify includes built-in search. No configuration needed.

## Mobile Support

Documentation is fully responsive and mobile-optimized.

## Contributing

### Adding New Pages

1. Create `.mdx` file in appropriate directory
2. Add frontmatter with title and description
3. Write content using MDX components
4. Add to navigation in `mint.json`
5. Test locally with `mintlify dev`

### Updating Existing Pages

1. Edit the `.mdx` file
2. Test locally with `mintlify dev`
3. Commit changes

## Deployment

### Mintlify Hosting

```bash
# Deploy to Mintlify
mintlify deploy
```

### Custom Hosting

Build static files and deploy to any hosting:

```bash
mintlify build
# Deploy /out directory to your hosting
```

## Useful Links

- [Mintlify Documentation](https://mintlify.com/docs)
- [MDX Documentation](https://mdxjs.com/)
- [UUEA Marketplace](https://usa-uzb.com)
- [Support Email](mailto:support@usa-uzb.com)

## License

© 2024 USA-Uzbekistan Entrepreneurs Association. All rights reserved.

## Support

For documentation issues or questions:

- Email: support@usa-uzb.com

## Completion Status

### Documentation
- Introduction
- Quick Start
- Features Overview
- Marketplace Overview
- Marketplace Browsing Guide
- Search & Filters
- Company Profiles
- Vendor Profile Setup
- Shop Management
- Product Showcase
- Messaging Guide
- Dashboard Overview
- Membership Plans

---

**Built with Mintlify** - Modern documentation for modern products.
