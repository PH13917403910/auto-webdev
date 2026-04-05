# Nebula — AI Startup Landing Page

## Meta

| Key | Value |
|-----|-------|
| type | landing |
| framework | next.js |
| styling | tailwind-v4 |
| design | dark-glass |
| deploy | vercel |

## Capabilities

- [ ] realtime
- [ ] auth
- [ ] database
- [ ] email
- [ ] pdf
- [ ] 3d-webgl
- [ ] payment
- [ ] file-upload
- [x] i18n

## Routes

| Route | Purpose | Access |
|-------|---------|--------|
| `/` | Hero + feature showcase + testimonials + CTA | public |
| `/pricing` | Pricing tiers with comparison table | public |
| `/about` | Team and company story | public |
| `/blog` | Blog listing (static MDX) | public |
| `/blog/[slug]` | Individual blog post | public |
| `/contact` | Contact form | public |

## Features

1. Hero Section — animated headline, subtitle, primary CTA button, background gradient with particle effect
2. Feature Showcase — 3-column grid of product features with icons and hover animations
3. Social Proof — customer logos marquee + 3 testimonial cards with avatar and quote
4. Pricing Table — 3 tiers (Free / Pro / Enterprise) with feature comparison, highlighted recommended tier
5. About Page — team member cards with photo, role, and social links
6. Blog System — MDX-based blog with frontmatter, syntax highlighting, reading time estimate
7. Contact Form — name, email, message fields with client-side validation and success toast
8. 国际化 — zh-CN / en toggle in navigation, all static text localized
9. SEO 优化 — meta tags, Open Graph, JSON-LD structured data, sitemap.xml
10. 页面动画 — scroll-triggered fade-in animations, smooth section transitions

## Constraints

- Mobile-first responsive design
- Lighthouse performance ≥ 95
- Support: Chrome, Safari, Firefox, Edge (latest 2 versions)
- Language: zh-CN default, en available via toggle
- All images use next/image with lazy loading
- No JavaScript required for above-the-fold content (SSG)
