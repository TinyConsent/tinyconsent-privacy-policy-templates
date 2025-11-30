# React / Next.js Privacy Policy Integration

Add your TinyConsent privacy policy to React or Next.js apps.

**Generate your policy**: [tinyconsent.com/privacy-policy-generator](https://tinyconsent.com/privacy-policy-generator)

## Next.js (App Router)

### Link to Hosted Policy

```tsx
// app/page.tsx or any component
import Link from 'next/link';

export default function Footer() {
  return (
    <footer>
      <Link 
        href="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display"
        target="_blank"
        rel="noopener noreferrer"
      >
        Privacy Policy
      </Link>
    </footer>
  );
}
```

### Embed on a Page

```tsx
// app/privacy-policy/page.tsx
export const metadata = {
  title: 'Privacy Policy',
  description: 'Our privacy policy',
};

export default function PrivacyPolicyPage() {
  return (
    <main className="container mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-6">Privacy Policy</h1>
      
      <iframe 
        src="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display"
        className="w-full min-h-[800px] border-0"
        title="Privacy Policy"
      />
    </main>
  );
}
```

### With Tailwind CSS

```tsx
// app/privacy-policy/page.tsx
export default function PrivacyPolicyPage() {
  return (
    <div className="max-w-4xl mx-auto px-4 py-12">
      <h1 className="text-4xl font-bold text-gray-900 mb-8">
        Privacy Policy
      </h1>
      
      <div className="bg-white rounded-lg shadow-sm overflow-hidden">
        <iframe 
          src="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display"
          className="w-full h-[800px] border-0"
          title="Privacy Policy"
        />
      </div>
      
      <p className="mt-6 text-sm text-gray-500">
        Questions? Contact us at privacy@yoursite.com
      </p>
    </div>
  );
}
```

## React (Create React App / Vite)

### Privacy Policy Page Component

```tsx
// src/pages/PrivacyPolicy.tsx
import React from 'react';

const PrivacyPolicy: React.FC = () => {
  return (
    <div className="privacy-policy-page">
      <h1>Privacy Policy</h1>
      
      <iframe 
        src="https://tinyconsent.com/api/privacy-policies/YOUR_POLICY_ID/display"
        width="100%"
        height="800"
        frameBorder="0"
        title="Privacy Policy"
        style={{ border: 'none', minHeight: '800px' }}
      />
    </div>
  );
};

export default PrivacyPolicy;
```

### With React Router

```tsx
// src/App.tsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';
import PrivacyPolicy from './pages/PrivacyPolicy';

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/privacy-policy">Privacy Policy</Link>
      </nav>
      
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/privacy-policy" element={<PrivacyPolicy />} />
      </Routes>
      
      <footer>
        <Link to="/privacy-policy">Privacy Policy</Link>
      </footer>
    </BrowserRouter>
  );
}
```

## Reusable Privacy Policy Component

```tsx
// src/components/PrivacyPolicyEmbed.tsx
import React from 'react';

interface PrivacyPolicyEmbedProps {
  policyId: string;
  height?: number;
  className?: string;
}

const PrivacyPolicyEmbed: React.FC<PrivacyPolicyEmbedProps> = ({
  policyId,
  height = 800,
  className = '',
}) => {
  return (
    <iframe 
      src={`https://tinyconsent.com/api/privacy-policies/${policyId}/display`}
      width="100%"
      height={height}
      frameBorder="0"
      title="Privacy Policy"
      className={className}
      style={{ border: 'none' }}
    />
  );
};

export default PrivacyPolicyEmbed;

// Usage:
// <PrivacyPolicyEmbed policyId="YOUR_POLICY_ID" />
```

## Environment Variables

Store your policy ID in environment variables:

```env
# .env
NEXT_PUBLIC_PRIVACY_POLICY_ID=your-policy-id
# or for CRA
REACT_APP_PRIVACY_POLICY_ID=your-policy-id
```

```tsx
// Next.js
const policyUrl = `https://tinyconsent.com/api/privacy-policies/${process.env.NEXT_PUBLIC_PRIVACY_POLICY_ID}/display`;

// Create React App
const policyUrl = `https://tinyconsent.com/api/privacy-policies/${process.env.REACT_APP_PRIVACY_POLICY_ID}/display`;
```

## Adding Cookie Banner

Add the [TinyConsent cookie banner](https://tinyconsent.com/cookie-banner-for-react) to your app:

**Next.js:**
```tsx
// app/layout.tsx
import Script from 'next/script';

export default function RootLayout({ children }) {
  return (
    <html>
      <head>
        <Script
          src="https://scripts.tinyconsent.com/api/scripts/YOUR_SCRIPT_ID"
          strategy="afterInteractive"
        />
      </head>
      <body>{children}</body>
    </html>
  );
}
```

## Related Resources

- [Privacy Policy Generator](https://tinyconsent.com/privacy-policy-generator)
- [Cookie Banner for React](https://tinyconsent.com/cookie-banner-for-react)
- [Cookie Banner for Next.js](https://tinyconsent.com/cookie-banner-for-nextjs)
- [SaaS Privacy Policy Template](../templates/saas.md)

