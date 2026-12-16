# Rank report checklist: why two local reports disagree

Two local rank reports for the same business, keyword and day. One says the average rank is 11.04. The other says 3.56. Before you report the better number or decide a tool is broken, ask one question:

**Did the rankings change, or did the measurement change?**

Use this checklist before you report a ranking change to a client. It comes from Niladri Sarkar, CMO at Synup. [Watch the video and read the full article](https://synup.com/blog/local-rank-tracking-reports-disagree?utm_source=github&utm_medium=syndication&utm_campaign=seed_content), or download the [one-page PDF](https://synup.com/blog-media/local-rank-tracking-reports-disagree/rank-report-reconciliation-checklist.pdf).

Every number below comes from a made-up example: a fictional business with fixed ranks and no real searches. It isn't a comparison of vendors or of any real tool.

## 1. Check the setup first

A rank is a snapshot. It depends on which listing was checked, which keyword was searched, where the search ran from, the device and when it ran. Change any of these and you're looking at a different measurement.

- [ ] **Same keyword, copied exactly.** "Plumber", "plumber near me" and "emergency plumber San Diego" are different searches.
- [ ] **Same listing.** The name isn't enough. Match the Maps link, address and pin.
- [ ] **Same search setup.** Google Maps or the local pack in regular search, desktop or mobile, any filters. If a report doesn't show a setting, don't assume it matches.
- [ ] **Same pin locations and spacing.** Compare where the pins actually sit, not the city name or the radius setting.
- [ ] **Same timing.** Record when each scan ran, not when the report was exported. Local results can change with opening hours.
- [ ] **Same results depth and scoring.** Ask how each tool scores a pin where the business didn't show up. Keep real ranks, not found, failed and excluded pins apart, keep each tool's own score and write down your own formula.

## 2. Watch for the radius trap

On a 5×5 grid with pins one mile apart, the middle pin on each edge (north, south, east and west) is two miles from the center, but the corner pins are about 2.8 miles out. Two reports can both say "two-mile radius" and still search from different spots.

The same made-up business in two reports:

| | Report A: full 5×5 | Report B: central 3×3 |
|---|---|---|
| Pins | 25, one mile apart | 9, the same spacing |
| Average rank | 11.04 | 3.56 |
| Top-three share | 20% (5 of 25 pins) | 55.6% (5 of 9 pins) |
| Top-three pins | The same five pins | The same five pins |

No ranking improved. Only the pins counted changed. Report B left out the weaker pins near the edge. Top-three share is a share of pins on the map, not of customers, calls or traffic.

- [ ] **Compare only the pins both reports share,** matched by location. A match near the center tells you nothing about the outer edge.
- [ ] **Log the grid and save the setup,** so you can run both tools on the same pins next time.

## 3. Separate "not found" from "failed"

| Pin result | What happened | What it tells you |
|---|---|---|
| Found | The business showed up and you get a rank. | Where it ranks from that spot. |
| Not found | The search worked, but the business wasn't in the results the tool checked. | Something about the business. |
| Failed | The search failed or timed out. There's no data. | Nothing. |

On a grid, "not found" and "failed" can look like the same dash. In a second example, both reports cover the full 25-pin grid and three of Report B's searches failed: 22 of 25 pins came back (88% coverage), and every other pin matches Report A.

- [ ] **Check how many pins came back** before you trust any average.
- [ ] **Rerun failed pins** if the tool allows it.
- [ ] **Don't copy last month's data into the gaps** and report it.
- [ ] **Tell the client what happened** and what you don't know.

## 4. When one pin still disagrees

Even with matching setups, one pin can differ. Common causes: tiny moves in location, a different center point, different data providers, Google data centers returning different results, pins collected minutes or hours apart, volatile results during updates, the device, and personalization when a client checks on their own phone.

- [ ] **Keep both results.** Don't average them or pick the one you like.
- [ ] **Check the basics:** the same listing, the same time, any errors on that pin.
- [ ] **Run it again with both tools, close together,** before you report on that pin.

## 5. Get a second opinion from Search Console

[Google Search Console](https://search.google.com/search-console/about) data comes from real searches by real people. It covers your website in Google Search, not the map grid, and it blends every location and device. It still gives you a direction.

- [ ] **Compare with Search Console for the same period.** Filter for local queries, such as your service plus a city name, or "near me".
- [ ] **Multi-location brands: group by location page,** then track clicks and impressions month over month.
- [ ] **If the grid is up but Search Console is flat, question the grid first.**

## 6. Land on one verdict

| Verdict | When it applies |
|---|---|
| **Explained** | The gap comes from a setup difference, such as grid size or missing pins. |
| **Real difference** | The setups match and the ranks still differ on shared pins. |
| **Inconclusive** | Something important can't be confirmed yet. That's an honest answer. |

Call it inconclusive when you can't confirm the keyword or the listing, when the two reports barely overlap, or when the missing pin sits right where the client cares most. Don't blame an algorithm update, or credit your own SEO work, without more evidence.

Save the pins and the rules, and reuse them next time. If you change the setup, call it a new baseline; don't join it to an older trend.

## Copy this into your notes

```text
Rank report comparison
Business / listing (Maps link):
Keyword (exact):
Search setup (Maps or local pack, device, filters):
Grid and pin spacing, Report A:
Grid and pin spacing, Report B:
Scan time, Report A:
Scan time, Report B:
Pins returned (A / B):
Failed pins rerun? (yes / no):
Shared pins compared:
Search Console, same period:
Verdict (explained / real difference / inconclusive):
What we told the client:
```

## Read the full guide

[Local rank tracking: why two reports disagree, and how to compare them](https://synup.com/blog/local-rank-tracking-reports-disagree?utm_source=github&utm_medium=syndication&utm_campaign=seed_content) has the 11-minute video, the full worked example, what Niladri tells clients about each case and why rank tracking is getting harder.
