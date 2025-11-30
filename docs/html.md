# HTML Privacy Policy Integration

Add your TinyConsent privacy policy to any HTML website.

**Generate your policy**: [tinyconsent.com/privacy-policy-generator](https://tinyconsent.com/privacy-policy-generator)

## Method 1: Link to Hosted Policy

Add a link in your footer or navigation:

```html
<footer>
  <nav>
    <a href="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display">
      Privacy Policy
    </a>
  </nav>
</footer>
```

## Method 2: Embed with iframe

### Basic Embed

Create a `privacy-policy.html` page:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Privacy Policy - Your Site Name</title>
  
  <!-- TinyConsent Cookie Banner -->
  <script src="https://scripts.tinyconsent.com/api/scripts/YOUR_SCRIPT_ID" async></script>
  
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      margin: 0;
      padding: 0;
    }
    .container {
      max-width: 900px;
      margin: 0 auto;
      padding: 2rem;
    }
    h1 {
      margin-bottom: 1rem;
    }
    .policy-embed {
      width: 100%;
      min-height: 800px;
      border: none;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Privacy Policy</h1>
    
    <iframe 
      src="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display" 
      class="policy-embed"
      title="Privacy Policy"
    ></iframe>
  </div>
  
  <footer>
    <p><a href="/">Back to Home</a></p>
  </footer>
</body>
</html>
```

### Responsive Embed

```html
<style>
  .policy-wrapper {
    position: relative;
    width: 100%;
    padding-bottom: 100%;
    min-height: 600px;
  }
  .policy-wrapper iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border: none;
  }
</style>

<div class="policy-wrapper">
  <iframe 
    src="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display"
    title="Privacy Policy"
  ></iframe>
</div>
```

## Method 3: Download and Self-Host

1. Download your policy from [TinyConsent Dashboard](https://tinyconsent.com/dashboard)
2. Save as `privacy-policy.html`
3. Upload to your web server
4. Link to it from your site

### Example Downloaded Policy Page

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Privacy Policy - Your Site Name</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      max-width: 800px;
      margin: 0 auto;
      padding: 2rem;
      line-height: 1.6;
      color: #333;
    }
    h1, h2, h3 { color: #111; }
    h1 { border-bottom: 2px solid #eee; padding-bottom: 0.5rem; }
    h2 { margin-top: 2rem; }
    a { color: #0066cc; }
  </style>
</head>
<body>
  <!-- Your downloaded privacy policy content here -->
  
  <h1>Privacy Policy</h1>
  <p><em>Last updated: [Date]</em></p>
  
  <!-- ... rest of policy content ... -->
  
</body>
</html>
```

## Complete Example Site

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Website</title>
  
  <!-- TinyConsent Cookie Banner -->
  <script src="https://scripts.tinyconsent.com/api/scripts/YOUR_SCRIPT_ID" async></script>
</head>
<body>
  <header>
    <nav>
      <a href="/">Home</a>
      <a href="/about.html">About</a>
      <a href="/contact.html">Contact</a>
    </nav>
  </header>
  
  <main>
    <h1>Welcome to My Website</h1>
    <p>Your content here...</p>
  </main>
  
  <footer>
    <nav>
      <a href="/privacy-policy.html">Privacy Policy</a>
      <a href="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display">
        Privacy Policy (Hosted)
      </a>
    </nav>
    <p>&copy; 2024 Your Company</p>
  </footer>
</body>
</html>
```

## Adding Cookie Banner

Add the [TinyConsent cookie banner](https://tinyconsent.com/cookie-banner-generator) to your `<head>`:

```html
<script src="https://scripts.tinyconsent.com/api/scripts/YOUR_SCRIPT_ID" async></script>
```

## Related Resources

- [Privacy Policy Generator](https://tinyconsent.com/privacy-policy-generator)
- [Cookie Banner Generator](https://tinyconsent.com/cookie-banner-generator)
- [Cookie Banner HTML Guide](https://tinyconsent.com/cookie-banner-html)

