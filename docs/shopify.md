# Shopify Privacy Policy Integration

Add your TinyConsent privacy policy to Shopify.

**Generate your policy**: [tinyconsent.com/privacy-policy-generator](https://tinyconsent.com/privacy-policy-generator)

## Method 1: Link to Hosted Policy (Easiest)

### Add to Footer Navigation

1. Go to **Online Store → Navigation**
2. Click on your footer menu
3. Click **Add menu item**
4. Add:
   - Name: `Privacy Policy`
   - Link: `https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display`
5. Save

### Add to Policy Links (Checkout)

1. Go to **Settings → Legal**
2. In the Privacy Policy section, add a link:

```
For our full privacy policy, visit: https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display
```

## Method 2: Create a Policy Page

### Using Shopify Pages

1. Go to **Online Store → Pages**
2. Click **Add page**
3. Title: "Privacy Policy"
4. In the content editor, click the HTML button (`<>`)
5. Paste:

```html
<iframe 
  src="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display" 
  width="100%" 
  height="800" 
  frameborder="0"
  title="Privacy Policy"
  style="border: none; min-height: 800px;"
></iframe>
```

6. Save the page
7. Add to your footer navigation

## Method 3: Download and Paste

1. Download your policy from [TinyConsent Dashboard](https://tinyconsent.com/dashboard)
2. Go to **Settings → Legal → Privacy Policy**
3. Paste the content
4. Save

This uses Shopify's built-in legal pages feature.

## Checkout Privacy Policy

Shopify requires a privacy policy for checkout:

1. Go to **Settings → Legal**
2. Add your privacy policy content or link
3. This appears during checkout

## Adding to Cookie Banner

Use [TinyConsent's cookie banner](https://tinyconsent.com/cookie-banner-for-shopify) which automatically links to your privacy policy.

## Common Issues

### iframe Not Full Width
Add this CSS to your theme:
```css
.page-content iframe {
  width: 100%;
  min-height: 800px;
}
```

### Policy Not in Checkout
Use Shopify's built-in legal pages feature (Settings → Legal) for checkout compliance.

## Related Resources

- [Privacy Policy Generator](https://tinyconsent.com/privacy-policy-generator)
- [Cookie Banner for Shopify](https://tinyconsent.com/cookie-banner-for-shopify)
- [E-commerce Privacy Policy Template](../templates/ecommerce.md)

