# Webflow Privacy Policy Integration

Add your TinyConsent privacy policy to Webflow.

**Generate your policy**: [tinyconsent.com/privacy-policy-generator](https://tinyconsent.com/privacy-policy-generator)

## Method 1: Link to Hosted Policy

### In Footer

1. Open your Webflow project
2. Select your footer section
3. Add a **Text Link** element
4. Set the URL to: `https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display`
5. Set link text to: "Privacy Policy"
6. Publish

### In Navigation

1. Select your navigation component
2. Add a new nav link
3. Set URL and text as above

## Method 2: Embed on a Page

### Create Privacy Policy Page

1. Create a new page called "Privacy Policy"
2. Add an **Embed** element to the page
3. Paste:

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

4. Style the embed element:
   - Width: 100%
   - Min Height: 800px
5. Publish

### Responsive Embed

For better responsiveness:

```html
<div style="position: relative; width: 100%; padding-bottom: 100%; min-height: 600px;">
  <iframe 
    src="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display" 
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: none;"
    title="Privacy Policy"
  ></iframe>
</div>
```

## Method 3: Download and Use Rich Text

1. Download your policy from [TinyConsent Dashboard](https://tinyconsent.com/dashboard)
2. Create a privacy policy page in Webflow
3. Add a **Rich Text** element
4. Paste the content (you may need to reformat)
5. Style to match your site

## Adding to Footer Navigation

1. Select your footer
2. Add a **Link Block** or **Text Link**
3. Link to your privacy policy page: `/privacy-policy`
4. Or link directly: `https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display`

## Webflow CMS (Optional)

If using Webflow CMS, you can create a Legal Pages collection:

1. Create a CMS collection for legal pages
2. Add fields: Title, Content (Rich Text)
3. Create a template page
4. Add your privacy policy as a CMS item

## Adding Cookie Banner

Don't forget to add [TinyConsent's cookie banner](https://tinyconsent.com/cookie-banner-for-webflow) via Project Settings → Custom Code.

## Common Issues

### Embed Not Showing
- Webflow embeds require publishing to preview
- Check the policy ID is correct

### Height Issues
Adjust the iframe height or use the responsive embed code above.

## Related Resources

- [Privacy Policy Generator](https://tinyconsent.com/privacy-policy-generator)
- [Cookie Banner for Webflow](https://tinyconsent.com/cookie-banner-for-webflow)
- [Agency Privacy Policy Template](../templates/agency.md)

