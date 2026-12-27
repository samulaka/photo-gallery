# My Series — Videos & Photo Stories

A public starter page for showcasing video series and photo stories. It is not a working membership paywall yet: the cards are placeholders, and no payment or private video access is configured.

## Customize the page

Edit `index.html` to change the title, descriptions, series names, and photos. Replace the sample Unsplash image URLs with photos you have permission to publish. Do not put private videos, passwords, or payment API keys in this public repository.

## Free site hosting

The included workflow deploys to GitHub Pages on pushes to `main`. The first run tries to enable Pages. If GitHub asks you to choose a source, go to **Settings → Pages** and select **GitHub Actions**. The public URL is `https://samulaka.github.io/photo-gallery/` after a successful deployment.

## Before taking subscriptions

A real paywall needs a payment API integration, server-side payment verification, member accounts, and private video delivery. The website must never unlock videos just because a browser says payment succeeded. Confirm with MTN that your Rwanda merchant account can use online MoMo Collection API and how monthly payments work. Keep API credentials in a secure backend's secret settings, never in this repository. Payment processing and private video storage may have fees.
