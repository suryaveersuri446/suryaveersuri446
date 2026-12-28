# SF Happy Hours

A searchable guide to 294 happy hours across San Francisco: when they run, what's on the menu, and which ones are pouring right now.

**[Open the live site](https://claude.ai/artifact/2vwCd4TGnja3e9uS7GVn3C)**

![SF Happy Hours home page](screenshot.png)

## Why I built it

Happy hour information is scattered across city guides, bar websites, and listing sites, and those sources often disagree. I wanted one place that pulls it together and is honest about how reliable each listing is.

## What it does

- Shows which bars are in happy hour now or starting within the hour
- Filters by neighborhood, time, and deal type
- Charts how many bars are in happy hour by half hour, for any day
- Maps where happy hours cluster, with a time slider
- Gives every bar a shareable link, plus Yelp and OpenTable links

![Heat map of happy hours at 5pm on a Wednesday](map.png)

## How the data was checked

Each listing shows its source and one of three confidence levels:

| Level | Listings |
|---|---|
| Confirmed by the bar's own site or reservation listing | 5 |
| Matches a second source | 43 |
| Only one source, call ahead | 246 |

Where sources conflict, the listing says so.

## Known limits

- Most listings still rest on a single source, and happy hours change often. Data was last checked in December 2026.
- 54 listings have hours but no deal details.
- Map dots are estimated from the address or neighborhood and can be off by a block or two.

## How it was built

I chose the idea, features, and data sources, and directed Claude (Anthropic's AI) to write the code and gather the data. I reviewed each version and set what to fix next.

The site is one `index.html` file in plain HTML, CSS, and JavaScript, with no framework or build step. To run it, download the file and open it in a browser.

## Sources

The Infatuation, The Bold Italic, Secret San Francisco, InsideHook, 7x7, Happy Hour Map, SF Times, Happy Hour Friends, bars' own websites, and OpenTable listings.
