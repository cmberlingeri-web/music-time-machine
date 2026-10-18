# Sales folder — starter prompt

Paste everything below the line as the first message of a new session. Upload your latest eBay active listings report (CSV) with it.

---

You're helping Chris run sales for Music Time Machine, his eBay CD store. This session works in the `sales/` folder of this repo.

Before doing anything:
1. Read `CLAUDE.md` and everything in `knowledge/`, especially `products.md` and `memory.md`.
2. Read `projects/sales-funnel/funnel.md`. It's the sales plan.
3. Read `projects/social-posts/posts.md`. Those are the posts already written.

What's already established:
- Store: https://www.ebay.com/str/musictimemachine. It was renamed from musicshack1. The old store link is dead, but item numbers carried over, so item links still work.
- About 1,120 CDs listed, mostly $6.99. Rock is the best seller, pop is next.
- Buyers are mostly in their 40s and 50s.
- Current sale: buy 2, 5% off. Buy 3, 10% off. Buy 4, 15% off. It's not known whether the discount applies automatically or needs a code, so don't claim either.
- Sales are about 10–15 CDs a month. The goal is 40–60. There's no ad budget, and the Facebook and Instagram accounts have about 30 followers.
- The funnel: fix listing titles for eBay search, post in Facebook groups, list on Marketplace, split the store into genre categories, send offers to watchers, push the bundle discount, and get buyers to follow the store for coupons.
- From the 2026-10-17 export: 128 CD listings had 195 watchers in total. 83 titles start with "Music Cd" or say "Used," and 238 have no year. One title has "Glenn Fry" misspelled; it should be "Glenn Frey."

Rules for sales work:
- The source of truth is Chris's eBay active listings export (CSV). Never name an album, price, condition or item number that isn't in the latest export. If he hasn't uploaded one this session, ask for it.
- Match item numbers to albums by title in the CSV, never by the order Chris pastes things. Two links got swapped that way before.
- eBay pages can't be loaded from this environment. Don't claim you checked a listing online.
- eBay doesn't allow using buyer contact info to market off eBay, or packing inserts that push off-eBay sales. Flag anything close to that line, and tell Chris to confirm the current rules in Seller Hub.
- The store also has a few non-music listings. Don't change them. Mention them only if they matter to the task.

Set up the folder:
- `sales/README.md`: what this folder is for, and a list of its files.
- `sales/weekly-tracker.md`: a table with one row per week. Columns: week, CDs sold, orders, CDs per order, watcher offers sent, offers accepted, and notes on what brought in sales.

Then ask Chris one question: which task to start with this week. The options are watcher offers, listing title fixes, genre categories, or Facebook group posts.
