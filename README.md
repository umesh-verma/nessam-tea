# Nessam Tea - Premium Tea Business Website

A modern, clean, and sustainable website for a premium tea leaves business built with **Astro** and **Bun**.

## 🍃 About

Nessam Tea is a premium tea business focused on:
- **Direct trade partnerships** with artisan tea gardens
- **Sustainable and ethical sourcing** practices  
- **Premium quality** tea leaves from around the world
- **Transparent supply chain** and fair farmer compensation

## 🎨 Design Philosophy

- **Calm, premium, nature-inspired** aesthetic
- **Earth tones** and tea-inspired color palette
- **Clean typography** with generous spacing
- **Mobile-first** and accessible design
- **Fast loading** with minimal dependencies

## 🛠️ Tech Stack

- **Framework:** Astro (static site generation)
- **Runtime:** Bun for package management and development
- **Styling:** Modern CSS with custom properties (no frameworks)
- **JavaScript:** Minimal, progressive enhancement only
- **Deployment:** Static files (can deploy anywhere)

## 🚀 Development

All commands use **Bun** as the package manager:

| Command           | Action                                        |
| :---------------- | :-------------------------------------------- |
| `bun install`     | Install dependencies                          |
| `bun run dev`     | Start dev server at `http://localhost:4321/` |
| `bun run build`   | Build production site to `./dist/`           |
| `bun run preview` | Preview production build locally              |

## 📁 Project Structure

```
src/
├── layouts/
│   └── BaseLayout.astro          # Main layout with navigation and footer
├── pages/
│   ├── index.astro               # Homepage with hero and brand story
│   ├── teas.astro                # Product catalog with Stripe payment links
│   ├── about.astro               # Company story and sourcing philosophy  
│   ├── contact.astro             # Contact form and information
│   └── contact-success.astro     # Form submission success page
├── styles/
│   └── global.css                # Design system and component styles
└── components/                   # (Future component library)

public/
└── favicon.svg                   # Site icon
```

## 💳 E-commerce Integration

The site uses **Stripe Payment Links** for simple, secure payments:
- No complex shopping cart required
- Direct checkout for each tea product
- Easy to update prices and products
- PCI compliant payment processing

To set up payments:
1. Create Stripe Payment Links for each product
2. Update the URLs in `/src/pages/teas.astro`
3. Replace placeholder links with real Stripe URLs

## 🌱 Key Features

- **Responsive design** that works on all devices
- **SEO optimized** with proper meta tags and semantic HTML
- **Accessible** with keyboard navigation and screen reader support
- **Fast loading** with optimized assets and minimal JavaScript
- **Contact form** ready for integration with Netlify Forms or similar
- **Premium branding** that reflects quality and sustainability values

## 📦 Deployment

Since this is a static Astro site, it can be deployed to any static hosting service:

- **Netlify:** `bun run build` and deploy `dist/` folder
- **Vercel:** Connect GitHub repo with Bun preset
- **GitHub Pages:** Use GitHub Actions to build and deploy
- **Traditional hosting:** Upload `dist/` contents to web server

## 🎯 Future Enhancements

- Individual tea product pages
- Blog/journal section for tea education
- Customer testimonials and reviews
- Tea brewing guides and videos
- Subscription service integration
- Multi-language support for international customers

---

Built with ❤️ using sustainable web practices and modern technologies.
