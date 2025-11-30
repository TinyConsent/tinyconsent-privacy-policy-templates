# Embedding Your Privacy Policy

Learn how to display your TinyConsent privacy policy on your website.

**Generate your policy**: [tinyconsent.com/privacy-policy-generator](https://tinyconsent.com/privacy-policy-generator)

## Embedding Options

### Option 1: Link to Hosted Policy (Recommended)

Simply link to your hosted privacy policy:

```html
<a href="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display">
  Privacy Policy
</a>
```

**Pros:**
- Easiest to implement
- Automatically updated when you edit
- No maintenance required

**Cons:**
- Opens on TinyConsent domain

### Option 2: Embed with iframe

Display the policy directly on your site:

```html
<iframe 
  src="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display" 
  width="100%" 
  height="800" 
  frameborder="0"
  title="Privacy Policy"
  style="border: none;"
></iframe>
```

**Responsive iframe:**
```html
<div style="position: relative; padding-bottom: 100%; height: 0; overflow: hidden;">
  <iframe 
    src="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display" 
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: none;"
    title="Privacy Policy"
  ></iframe>
</div>
```

**Pros:**
- Stays on your domain
- Seamless user experience
- Auto-updates when you edit

**Cons:**
- May have styling differences
- iframe limitations on some platforms

### Option 3: Download and Self-Host

1. Log into your [TinyConsent Dashboard](https://tinyconsent.com/dashboard)
2. Find your privacy policy
3. Click "Download"
4. Host the HTML file on your own server

**Pros:**
- Full control over styling
- No external dependencies
- Works offline

**Cons:**
- Manual updates required
- You manage the file

## Finding Your Policy ID

1. Go to your [TinyConsent Dashboard](https://tinyconsent.com/dashboard)
2. Click on your privacy policy
3. Find the policy URL or ID in the details

The URL format is:
```
https://tinyconsent.com/api/privacy-policies/[YOUR_POLICY_ID]/display
```

## Platform-Specific Guides

- [WordPress](./wordpress.md)
- [Shopify](./shopify.md)
- [Webflow](./webflow.md)
- [Wix](./wix.md)
- [Squarespace](./squarespace.md)
- [React / Next.js](./react.md)
- [Plain HTML](./html.md)

## Best Practices

### 1. Make It Easy to Find
- Link in website footer
- Link in navigation menu
- Link in signup/checkout flows

### 2. Use Clear Link Text
```html
<!-- Good -->
<a href="...">Privacy Policy</a>

<!-- Also good -->
<a href="...">Read our Privacy Policy</a>

<!-- Avoid -->
<a href="...">Click here</a>
```

### 3. Keep It Updated
- Review policy quarterly
- Update when practices change
- Update "Last modified" date

### 4. Pair with Cookie Banner
Use [TinyConsent's cookie banner](https://tinyconsent.com/cookie-banner-generator) and link to your privacy policy from the banner.

## Troubleshooting

### iframe Not Displaying
- Check the policy ID is correct
- Ensure no CSP headers blocking iframes
- Try the direct link first

### Policy Not Updating
- If self-hosted, re-download the file
- If embedded, clear your browser cache
- Check dashboard for the latest version

### Styling Issues
- iframe inherits some parent styles
- Consider self-hosting for full control
- Contact support if issues persist

## Related Resources

- [Privacy Policy Generator](https://tinyconsent.com/privacy-policy-generator)
- [Cookie Banner Generator](https://tinyconsent.com/cookie-banner-generator)
- [Dashboard](https://tinyconsent.com/dashboard)

