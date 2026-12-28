# SEO Project: Salt Oral Care website

> Teardown 02. Independent analysis based on public information. Not affiliated with Salt Oral Care.

A look at how easy it is to find the Indian oral care brand Salt Oral Care (saltoralcare.com) on Google, what the website does well for search, and what it could try next. I used only what anyone can see from outside: Google results, page source, PageSpeed Insights and rough keyword estimates.

**Snapshot date:** 21 Dec 2026. Results change over time.

## What I found

### Seven checks

| Check | What I saw |
|---|---|
| Indexing | About 166 results in a `site:` search (Google's estimate), homepage first |
| Titles and meta descriptions (18 pages) | All titles are different. 9 are over 60 characters |
| H1 heading (homepage) | One H1, on the logo. It holds only the brand name |
| Mobile speed (PageSpeed) | Performance 65 to 89 in two runs. SEO check 100. Core Web Vitals: Failed, because of layout shift (CLS 0.11) |
| Images (homepage) | 136 images: 83 with alt text, 53 with empty alt |
| Keywords (5 phrases) | Salt seen for 1 of 5 |
| Content | 10 articles on the first blog page. 1 looks like a question people search |

The PageSpeed SEO score is a basic technical check. It is not a Google ranking.

### Keywords

| Phrase | Rough monthly searches (India) | Salt seen in my search? |
|---|---|---|
| whitening toothpaste India | 590 | No |
| best mouthwash India | 390 | No |
| natural toothpaste India | 260 | No |
| sensitivity toothpaste India | 90 | No |
| premium toothpaste India | 10 | Yes, mixed with other brands |

![Rough monthly searches per phrase](charts/keyword_searches.png)

### Strengths

1. **Every sampled page has its own title.** Many titles include product words, for example toothpaste and mouthwash, and the mobile SEO check scored 100.
2. **Collections match customer problems.** There are separate pages for sensitivity, gum care, bad breath, cavity protection and whitening, which are things people look for.

### Suggestions

1. **Add a visible main heading with a product word.** The only H1 is on the logo and says just the brand name. A text heading such as "Premium toothpaste and mouthwash" would tell visitors and Google what is sold. The logo can stay a normal link.
2. **Tidy the short and long titles and descriptions.** The Kids collection is titled only "Kids" and has no meta description. 5 of the 6 product pages I checked have descriptions of about 320 characters, which Google may cut. A good starting point is 50 to 60 characters for titles and 140 to 160 for descriptions.
3. **Write more articles that answer customer questions.** Most articles seem to be about the brand, sustainability and lifestyle. Topics such as "how to choose a sensitivity toothpaste" or "how to choose a mouthwash" are closer to the phrases where I did not see Salt.

## Limits of this analysis

- Seen from outside only. I have no traffic, ranking or sales data.
- Google results change by person, place and time. "Not seen" means not seen in my search, not that Salt does not rank.
- Search volumes are Ubersuggest estimates. The 166 results figure is Google's estimate.
- The speed score is a lab test and changed between two runs on the same evening.
- Titles and descriptions come from 18 pages, not the whole site. Blog topics were judged from titles and URLs.
- Empty alt text is fine for decorative images, so not all 53 are a problem.

## How this was done

Done by me with AI help.

- **Me:** chose the brand, searched the five phrases on Google and noted which brands showed up, and reviewed the findings.
- **AI:** helped read the page source, titles, images and speed reports, looked up the search volumes, drafted the strengths and suggestions, and helped with wording.

## Files

- [`data/seo_checks.csv`](data/seo_checks.csv): the seven checks with sources
- [`data/keywords.csv`](data/keywords.csv): the five phrases with rough volumes and what I saw
- [`charts/keyword_searches.png`](charts/keyword_searches.png): rough monthly searches per phrase
