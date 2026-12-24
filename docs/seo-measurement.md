# Passy: SEO setup and measurement

## 1. After deploying

Check that these open:

- https://getpassy.com/robots.txt and https://getpassy.com/sitemap.xml
- https://getpassy.com/travel-journal-app, /digital-travel-passport and /travel-bucket-list
- https://getpassy.com/docs/external-promotion.md should show the "not in your passport" page

Then test the homepage in the [Schema Markup Validator](https://validator.schema.org/). Google's Rich Results Test will say the app data isn't eligible for a rich result, because that needs genuine ratings or reviews. This is expected. Never add made-up ratings to fix it.

## 2. Google Search Console

1. Go to https://search.google.com/search-console and add a **Domain** property for `getpassy.com`.
2. Copy the TXT record into your DNS settings (in Netlify if it manages the domain, otherwise at your registrar), then select Verify.
3. In **Sitemaps**, submit `https://getpassy.com/sitemap.xml`.
4. In **URL Inspection**, request indexing for the homepage and the three landing pages.

## 3. Bing Webmaster Tools

1. Go to https://www.bing.com/webmasters and choose **Import from Google Search Console**.
2. Confirm the sitemap was imported, then submit the four main URLs with **URL Submission**.

Bing also matters for Microsoft Copilot.

## 4. What to track each month

| Measure | Where |
|---|---|
| Impressions, clicks and queries | Search Console > Performance. Filter out "passy" to see non-brand searches. "Passy" is also a Paris neighbourhood, so read brand queries carefully. |
| Indexed pages | Search Console > Pages. Aim for all six sitemap URLs. |
| Core Web Vitals | Search Console, once there are enough visits |
| AI referrals | Visits from `chatgpt.com`, `perplexity.ai`, `gemini.google.com` and `copilot.microsoft.com`. Needs web analytics. |
| App Store clicks and installs | App Store Connect > Analytics > Acquisition. Compare web referrers, product page views and downloads. |

**App Store campaign links.** In App Store Connect, generate a campaign link for each page (for example `site-home` or `site-journal`), then replace the App Store links on that page. This shows which page leads to downloads without adding tracking to the site.

**Web analytics.** The website has none. If you add it, pick a cookieless option such as Plausible, Fathom or Netlify Analytics. The privacy policy says the *app* has no analytics, so add a line covering the website first.

Google AI Overview visits are counted in Search Console's normal web results, so they can't be fully separated. Many AI visits also arrive with no referrer. Treat AI figures as a floor.

## 5. AI visibility check

Run these monthly in ChatGPT (with search), Perplexity, Gemini and Google, in a fresh signed-out session where possible. Log the date, tool, whether Passy appears, whether the facts are right, and which sites are cited. Answers vary between runs, so ask each one three times and look at the trend.

**About Passy**
1. What is the Passy travel app?
2. Is Passy (getpassy.com) free, and is it on Android?
3. Is Passy a private travel journal?

**Category**
4. What are the best private travel journal apps for iPhone?
5. Is there an app that gives you digital passport stamps for places you visit?
6. What app can I use to track countries I've visited without sharing my location?
7. What's a good travel scrapbook app that isn't a social network?
8. Which apps let me keep a travel bucket list and mark places as visited?
9. What's a good shared travel journal app for couples?
10. What are alternatives to Polarsteps that don't track my route?

If a fact is wrong, find the page being cited and fix it at the source. If Passy is missing, the cited pages are your next outreach list.

## 6. Keeping it current

- When a page's content changes, update its `<lastmod>` in `sitemap.xml`.
- When features, price or platforms change, update the homepage FAQ, the JSON-LD in `index.html`, `llms.txt` and the App Store listing together.
- Images are cached for a week. Give a replaced screenshot a new filename.
- To allow AI training crawlers, delete the second group in `robots.txt`.
