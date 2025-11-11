# DailyGrid - Static Supermarket Specials Blog

This is a fully static, responsive blog website built with pure HTML and CSS. It's designed to be lightweight, fast, and easily deployable on free static hosting platforms.

## About The Project

**DailyGrid** is a blog platform dedicated to helping users find the best weekly supermarket specials. The design is clean, modern, and mobile-first, ensuring a great user experience on any device.

- **Language:** English
- **Theme:** DailyGrid (Clean, Grid-Based)
- **Font:** Inter (Sans-Serif)
- **Tone of Voice:** Informative & Straightforward

## Features

- **Pure HTML & CSS:** No JavaScript, frameworks, or external libraries (except Google Fonts).
- **Responsive Design:** Looks great on desktops, tablets, and mobile phones using CSS Grid and Flexbox.
- **SEO Optimized:** Semantic HTML, proper heading structure, and meta tags on every page.
- **Multi-Page Structure:** Includes Homepage, Offers, About, Contact, Category pages, and individual Article pages.
- **Easy to Deploy:** Simply upload the folder to any static hosting provider.

## Hosting Instructions

You can host this website for free on any of the following platforms:

1.  **Netlify:**
    - Sign up for a free account.
    - Drag and drop the entire project folder into the Netlify dashboard.
    - Your site will be live in seconds.

2.  **Vercel:**
    - Sign up for a free account.
    - Connect your GitHub/GitLab account.
    - Create a new project, import the repository, and deploy.

3.  **GitHub Pages:**
    - Create a new repository on GitHub.
    - Push the project files to the repository.
    - Go to `Settings > Pages` and select the `main` branch to deploy from the `/ (root)` directory.

4.  **Surge.sh:**
    - Install Surge via npm: `npm install -g surge`
    - Navigate to the project directory in your terminal.
    - Run the command `surge`.
    - Follow the prompts to publish your site.

5.  **Cloudflare Pages:**
    - Sign up for a free Cloudflare account.
    - Go to `Pages` and create a new project.
    - Connect your GitHub/GitLab account and select the repository.
    - The project will be built and deployed automatically.

## File Structure

```
/
|-- index.html
|-- offers.html
|-- about.html
|-- contact.html
|-- styles.css
|-- README.md
|
|-- categories/
|   |-- checkers.html
|   |-- shoprite.html
|   |-- pick-n-pay.html
|   |-- woolworths.html
|   |-- spar.html
|   |-- makro.html
|   |-- boxer.html
|   |-- foodlovers.html
|   |-- bluff-meat.html
|
|-- articles/
|   |-- checkers-weekly-deals.html
|   |-- checkers-xtra-savings.html
|   |-- checkers-sixty60-guide.html
|   |-- checkers-private-labels.html
|   |-- checkers-pantry-staples.html
|   |
|   |-- shoprite-smart-savings.html
|   |-- shoprite-ritebrand-guide.html
|   |-- shoprite-bulk-deals.html
|   |-- shoprite-money-market.html
|   |-- shoprite-meal-planning.html
|   |
|   |-- pick-n-pay-family-feasts.html
|   |-- pnp-smart-shopper.html
|   |-- pnp-fresh-produce.html
|   |-- pnp-bakery-deli.html
|   |-- pnp-hyper-vs-express.html
|   |
|   |-- woolworths-quality-finds.html
|   |-- woolworths-wrewards-analysis.html
|   |-- woolworths-organic-shopping.html
|   |-- woolworths-catalogue-gems.html
|   |-- woolworths-markdown-times.html
|   |
|   |-- spar-community-specials.html
|   |-- spar-local-advantage.html
|   |-- spar-brand-guide.html
|   |-- spar-butchery-bakery.html
|   |-- spar-rewards-card.html
|   |
|   |-- makro-bulk-bonanza.html
|   |-- makro-liquor-deals.html
|   |-- makro-general-merchandise.html
|   |-- makro-mcard-guide.html
|   |-- makro-online-shopping.html
|   |
|   |-- boxer-price-promise.html
|   |-- boxer-community-champion.html
|   |-- boxer-punch-deals.html
|   |-- boxer-fresh-produce.html
|   |-- boxer-money-kiosk.html
|   |
|   |-- flm-market-day.html
|   |-- flm-fresh-finds.html
|   |-- flm-gourmet-on-a-budget.html
|   |-- flm-bakery-deli-delights.html
|   |-- flm-weekly-specials.html
|   |
|   |-- bms-butchers-best.html
|   |-- bms-bulk-meat-savings.html
|   |-- bms-braai-masters.html
|   |-- bms-weekly-hampers.html
|   |-- bms-quality-cuts.html
```