# WordPress Privacy Policy Integration

Add your TinyConsent privacy policy to WordPress.

**Generate your policy**: [tinyconsent.com/privacy-policy-generator](https://tinyconsent.com/privacy-policy-generator)

## Method 1: Link to Hosted Policy

### In Footer Menu

1. Go to **Appearance → Menus**
2. Select your footer menu
3. Click **Custom Links**
4. Add:
   - URL: `https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display`
   - Link Text: `Privacy Policy`
5. Click **Add to Menu**
6. Save Menu

### In Widget

1. Go to **Appearance → Widgets**
2. Add a **Text** or **Custom HTML** widget to your footer
3. Add:

```html
<a href="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display">
  Privacy Policy
</a>
```

## Method 2: Embed on a Page

### Create Privacy Policy Page

1. Go to **Pages → Add New**
2. Title: "Privacy Policy"
3. Add a **Custom HTML** block
4. Paste:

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

5. Publish the page

### Using Shortcode (Theme Dependent)

Add to your theme's `functions.php`:

```php
function tinyconsent_privacy_policy_shortcode() {
    return '<iframe src="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display" width="100%" height="800" frameborder="0" title="Privacy Policy" style="border: none;"></iframe>';
}
add_shortcode('tinyconsent_privacy', 'tinyconsent_privacy_policy_shortcode');
```

Then use `[tinyconsent_privacy]` in any page or post.

## Method 3: Download and Self-Host

1. Download your policy from [TinyConsent Dashboard](https://tinyconsent.com/dashboard)
2. Create a new page in WordPress
3. Paste the HTML content
4. Publish

## Setting as Default Privacy Policy

WordPress has a built-in privacy policy setting:

1. Go to **Settings → Privacy**
2. Select your privacy policy page
3. Save

This links your privacy policy in various WordPress features.

## Adding to Cookie Banner

If using [TinyConsent's cookie banner](https://tinyconsent.com/cookie-banner-generator), it will automatically link to your privacy policy.

## Common Issues

### iframe Height Too Short
Adjust the `height` attribute:
```html
height="1200"
```

### Policy Not Displaying
- Check the policy ID is correct
- Ensure no security plugins blocking iframes
- Try the direct link first

## Related Resources

- [Privacy Policy Generator](https://tinyconsent.com/privacy-policy-generator)
- [Cookie Banner for WordPress](https://tinyconsent.com/cookie-banner-for-wordpress)
- [Cookie Banner Generator](https://tinyconsent.com/cookie-banner-generator)

