# Web dev checklist

The gaps that change the result. Defaults in brackets.

- **What kind of web thing.** Landing page, multi-page site, web app, dashboard, online store, browser extension. Each has a very different shape, so settle this first.
- **Stack.** An existing repo wins. [A static page: one HTML file with CSS and a little JS, no build step. An app: Next.js, TypeScript and Tailwind. A store: ask whether a hosted platform such as Shopify is acceptable before building one from scratch.]
- **Audience and the one action.** Who lands here and what they should do: book, buy, sign up, call. It drives the layout and every call to action.
- **Sections or pages.** List them. [Landing page: hero, services or features, social proof, pricing or offer, FAQ, call to action, footer with contact and hours.]
- **Content.** Real copy and photos, or placeholders? [Plausible placeholder copy, clearly marked for replacing. Never present invented reviews, prices, addresses or awards as real.]
- **Look.** Brand colours, fonts, logo, light or dark, sites they like. Turn "like Apple / Linear / Stripe" into traits: generous whitespace, large type, one accent colour, subtle gradients.
- **Dynamic parts.** Forms (where do submissions go?), sign-in, database, payments, booking, a CMS. Each is a real backend decision. [Forms: a form service or mailto placeholder. Booking: embed an existing scheduler (Calendly, Cal.com, Fresha, Booksy) rather than building one, unless they want a custom system.]
- **Social embeds.** Instagram, TikTok, maps: an official embed or link-out, not scraping. [A link-out grid with a "follow us" button.]
- **Responsive and accessible.** [Mobile first; semantic HTML, alt text, AA contrast, everything reachable by keyboard.]
- **Hosting.** [Static: any static host such as Netlify, Vercel or GitHub Pages. Next.js: Vercel.]
- **SEO for public sites.** [Title, description, Open Graph image, local-business structured data for a local shop.]

## Done when (pick what fits)

- Builds with no errors and no console errors.
- Looks right at 375, 768 and 1280 px wide.
- Every link and button goes somewhere.
- Lighthouse performance and accessibility at 90 or more for a static page.
