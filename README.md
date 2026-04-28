# 🔍 Next.js SEO Wrapper

A drop-in `<SEO>` component for Next.js 14+ (Pages & App Router compatible) that automatically handles all necessary Open Graph, Twitter Cards, and schema.org metadata for perfect social sharing.

## 🚀 Usage
```tsx
import { SEO } from 'nextjs-seo-wrapper';

export default function BlogPost() {
  return (
    <>
      <SEO 
        title="Building AI Agents" 
        description="A deep dive into MCP..." 
        image="/og-image.png" 
      />
      <main>...</main>
    </>
  )
}
```
