# Rank tracking accuracy checklist: what to check when rankings drop

Imagine a Charlotte repair shop that ranked sixth or seventh for “brake repair” last week. Today the owner searches on a phone and can't find the shop. Before you rewrite the page, ask the owner one question. **Did fewer people get in touch about their brakes?**

Use this checklist from Niladri Sarkar, CMO at Synup, to check the alert and put together your monthly report. [Read the article and watch the video](https://synup.com/blog/rank-tracking-accuracy?utm_source=github&utm_medium=syndication&utm_campaign=seed_content). The video runs about 12 minutes.

## 1. Check what the tracker collected

- [ ] **Who else disappeared?** Pull up last week's first page. If several businesses vanished together, ask whether the tracker collected a full set of results.
- [ ] **How old is the ranking?** Some trackers keep the last known position while checking a change. Others may show the page as missing.
- [ ] **Which search ran?** Check the keyword, location, device and time. Ask how many results the tracker checks. That varies by provider.
- [ ] **Did the report change?** Make sure both reports cover the same pages and locations and ask the same questions.
- [ ] **Already edited or removed the page?** Check whether clicks and service inquiries were falling before the edit.

## 2. Compare the same searches in Google Search Console

- [ ] Open **Performance → Search results**. Click the date filter and choose **Compare**. Compare the last 28 completed days with the previous 28, or the last two full calendar months.
- [ ] Set **Page** to the service page URL. For the Charlotte example, set **Country** to **United States** and **Device** to **mobile**. This still includes searches outside Charlotte.
- [ ] Set **Query** to **Queries not containing** and enter the business name. Look for misspellings in the remaining queries.
- [ ] Turn on **Average position** alongside clicks and impressions. In **Queries**, compare all three measures for the same listed queries. Google omits some rare queries.
- [ ] Check the affected keyword even if page clicks held steady. Other searches can make up for lost clicks.
- [ ] Check exported zeros against the original report. Mark `~` or `-` as unavailable.

Google averages the position of your highest result for each recorded impression. That average can't predict where you'll appear on the next search.

In Synup, connect Google, choose the Search Console property and open **SEO → Search Analytics → Search results**.

## 3. Find out whether one page or the whole site lost visibility

- [ ] Run the URL through **URL Inspection**. Compare impressions for the same dates across the site, then by page.
- [ ] **Many pages lost visibility?** Check **Page indexing** for reasons and example URLs. Use **URL Inspection** to check a specific page.
- [ ] **Found an indexing problem?** Fix the cause, such as an unintended `noindex` tag or a wrong redirect. Choose **Request indexing** in **URL Inspection** and watch impressions in the **Performance** report.
- [ ] **Still indexed, but impressions fell?** Check whether fewer people searched for those queries or the page lost position. If rankings fell, compare competing results and review recent edits.
- [ ] **Impressions steady, clicks down?** Check whether ads or an AI Overview pushed the result farther down the page.

## 4. Compare Google Maps at the same points

- [ ] Use customer ZIP codes to choose neighborhoods. Run a fresh scan each month with the same keyword, grid center and point spacing.
- [ ] Count top-three appearances only at points where both scans returned results. In the Charlotte illustration, the shop went from 6 of 20 to 11 of 20.
- [ ] Put the grids side by side. Show where the business gained ground and which competitors still rank ahead elsewhere.
- [ ] Manually check a few services that bring in work. Record the date, location and device. Keep organic results, the local three-pack and Google Maps separate.

## 5. Separate Google AI Search from saved AI answers

- [ ] Use **Generative AI performance report (Search)** in Search Console for clicks, impressions and click-through rate from AI Overviews and AI Mode. Web search totals already include those clicks and impressions. Don't add them again.
- [ ] Ask staff what customers ask. Repeat the same questions periodically on each platform. Save the answer, date, platform and cited sources.
- [ ] Read which business gets the recommendation. An answer can cite your site and recommend another shop. If that keeps happening, compare the services and weekend availability on both sites and listings.
- [ ] Report recommendations as a sample. For example, “Recommended in 4 of 12 saved answers, from 6 questions asked once each on 2 platforms on December 1.”

Neither the AI report nor the Search Console API gives individual AI queries or AI-specific positions. Prompt volumes are rough estimates with no uniform measurement method. Keep them separate from keyword search volume. The sample can't tell you how many customers asked.

## 6. Follow calls through to completed jobs

- [ ] Compare Google Business Profile website clicks, direction requests and call clicks with inquiries. In Synup, open the location's **Analytics** for call clicks.
- [ ] Check the phone log for missed calls by day and hour. A call click counts a tap on the button. Did anyone answer?
- [ ] Match answered calls to appointments, then check repair orders for completed jobs and revenue. Trace bookings to their source where possible.

In the Charlotte illustration, call clicks rose but bookings fell. Half the weekend calls went unanswered while the only service advisor also helped walk-ins. Use the next client meeting to discuss how to reduce missed calls before spending more on rankings.

## Monthly report

Lead with completed work, revenue and what to do about missed calls. Revenue alone can't establish what SEO contributed.

| What to report | Where it comes from | What it can't tell you |
|---|---|---|
| Completed jobs and revenue by service | Repair orders | Which jobs came from search |
| Call clicks, missed calls and bookings | Business Profile, phone log and calendar | Why a call went unanswered |
| Service page clicks and impressions | Search Console | Where the next searcher will see the page |
| Top-three appearances at matching points | Monthly Google Maps scans | Position in the local three-pack |
| AI Search clicks and impressions | Generative AI performance report (Search) in Search Console | The exact question someone asked |
| Businesses recommended and sources cited | Saved AI answers | How many customers asked |

## Copy this into your notes

```text
Business / location / service:
Periods compared:
Completed jobs and revenue in each period:
Missed calls by day and hour / next step:
Call clicks / answered calls / bookings / known sources:
Service inquiries:
Keyword / location / device / time:
Scan complete? Other businesses missing?
Page URL / indexing status / recent edits:
Country / device / business name excluded:
Query / clicks / impressions / average position in each period:
Maps keyword / grid center / spacing:
Top-three points out of matching points in each month:
Neighborhoods improved / competitors still ahead:
AI Search clicks and impressions already in web totals:
Questions / platforms / dates / recommendations out of saved answers:
Sources cited:
What changed and what to check next:
```

## Read the full guide

Use the tracker as a **directional input** for spotting competitors and changes worth checking. Verify the drop against another source before rewriting a page or reporting a loss.

[Rank tracking accuracy: what to check when rankings drop](https://synup.com/blog/rank-tracking-accuracy?utm_source=github&utm_medium=syndication&utm_campaign=seed_content)
