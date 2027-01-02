# Passy: content guide

Saved 27 December 2026. Read this before adding a page, blog post, FAQ or store text, so new content sounds and looks like the rest.

## The mood

A cozy, nostalgic scrapbook: stamps, tickets, paper, handwritten captions. Personal and calm, never salesy. Small places matter as much as big trips.

- **Headline:** Every place you go *gets a stamp.*
- **What it is, in one line:** Passy is a private travel journal and digital passport app for iPhone.
- **What makes it different:** a private passport that stamps your local café as readily as a new country, with no followers and no tracking.
- **Privacy line:** A scrapbook, *not* a feed.
- **Closing line:** Keep the places. Keep the people. Keep the memories.

## Voice

- Talk to one person: "you", "your people", "your passport".
- Short sentences and everyday words. Answer the question first, then add detail.
- Use small, specific details: "the bakery you went to every morning", not "unforgettable experiences".
- British spelling on the website (favourite, colour, organised).
- Be honest about limits: iPhone only, stamps are keepsakes, not for people who want automatic route tracking.
- Headings are short and warm: "From someday to stamped." "Good questions."

Avoid: hype ("ultimate", "revolutionary"), keyword stuffing, made-up reviews or numbers, and generic travel advice.

## Words to use

| Use | Meaning |
|---|---|
| Place | Anything saved, from a café to a city |
| Stamp | What you get when you mark a place as visited |
| Passport | Your whole collection |
| Our Passport | A passport shared with someone |
| Wishlist | The bucket list inside the app |
| Only Me | The default privacy setting |
| Your people | Friends, partner and family you connect with |

## Facts to keep straight

- iPhone only, iOS 18 or later. Not on Android.
- Free, with space for 20 photos. Passy Plus: US$2.99 a month or US$24.99 a year, for unlimited photo space, extra passport colours and shared trips for groups of any size.
- Stamps are not automatic. You mark a place as visited yourself.
- Say "Passy doesn't record your route or keep a history of your movements." Don't say it never uses or stores location: saved places include their map location, and Nearby wishlist uses live location on the iPhone.
- An account is optional. Sign in with Apple adds backup and sharing.
- Stamps are not official travel documents.

If one of these changes, update the homepage FAQ and structured data, the guide pages, `llms.txt`, the privacy policy and the App Store listing together.

## Look

- **Colours:** cream `#FBF8F2`, brown `#5B3A29`, lilac `#DDD3F3`, pink `#F7DFE5`, sage `#E4EFD9`, purple `#7E6BB5`
- **Fonts:** M PLUS Rounded 1c for text, Instrument Serif italic for accents, DotGothic16 for small labels
- **Photos:** real moments with people outdoors in warm, natural light. Avoid empty postcard views.
- **Details:** dotted paper background, brown outlines, rounded cards, ink stamps
- **Accessibility:** use brown, not the muted tan, for small labels on pink

## Pages so far

| Page | Its job |
|---|---|
| `/` | What Passy is, screenshots, FAQ |
| `/travel-journal-app` | Recording places, photos, notes and trips |
| `/digital-travel-passport` | Stamps, badges and counting countries |
| `/travel-bucket-list` | Wishlist and trip planning |
| `/blog/` | Blog index |

New content should cover a question these pages don't already answer.

## Blog

Started 27 December 2026. Aim for about one post a month. Posts live in `blog/`, one HTML file each, and need a card on `blog/index.html` and a line in the other posts' "Keep reading" list.

Published:

- `/blog/places-to-visit-in-portugal`: eight places, each with one thing to write down; for the January Portugal pins
- `/blog/romantic-places-to-visit-together`: eight places for couples; for the late January pins
- `/blog/start-a-travel-journal-after-your-trip`: rebuilding past trips from photos, tickets and memory
- `/blog/what-to-write-in-a-travel-journal`: 30 short prompts for people who hate writing
- `/blog/how-to-count-countries-visited`: layovers, territories and other arguments
- `/blog/travel-bucket-list-2027`: a short bucket list for the year, in three sizes

Still to write:

1. **Why I built a travel app with no followers.** Needs Blessing's own story, and can be reused for Product Hunt and pitches.
2. **Travel journal ideas for couples.** Links to Our Passport.
3. Once 1.2 is live, add the Photos import to the "after your trip" post.

## Checklist for a new page

- [ ] Its own title, description, canonical URL and social tags
- [ ] One H1, then H2s and H3s in order
- [ ] A real answer in the first two sentences
- [ ] Links to at least one guide page, and a link to it from somewhere on the site
- [ ] Alt text and sizes on images, saved as WebP
- [ ] Breadcrumb structured data, plus Article for blog posts
- [ ] Added to `sitemap.xml` with today's date, and to `llms.txt` if it's a main page
