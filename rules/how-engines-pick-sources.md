# How search and AI answer engines pick sources

Scope: How Google, Bing, ChatGPT, Perplexity, Gemini and Claude choose which pages to retrieve, rank and cite in search results and AI answers.

Own results: none yet.

## how-engines-pick-sources-001: Google's AI Overviews and AI Mode are built on its core ranking and quality systems, so ordinary SEO fundamentals apply and no special markup or AI-specific optimization is required.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Google AI Overviews and AI Mode
- Does not apply when: AI answer engines other than Google
- Evidence for: e-202612-0001, e-202612-0405, e-202612-0406, e-202612-0407
- Evidence against: e-202612-0408
- Would change it: Google documents a markup, file or format that is required, or a controlled test shows a special tactic lifts AI Overview inclusion without any change to ordinary ranking signals.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-002: A page that an engine's search index does not hold cannot be cited by that engine, and a site submitted only to Google is often missing from the Bing and Brave indexes.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: AI answer engines that retrieve through a third-party search index
- Does not apply when: none
- Evidence for: e-202612-0005
- Evidence against: none
- Would change it: An engine is shown citing a page that is absent from every index it is known to use.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-003: ChatGPT search and Copilot draw on Bing's index, so a page Bing has not indexed cannot be cited by either.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: chatgpt, bing
- Applies when: ChatGPT search and Copilot
- Does not apply when: none
- Evidence for: e-202612-0006, e-202612-0263
- Evidence against: none
- Would change it: ChatGPT or Copilot is shown citing a page that Bing's index does not contain.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-004: Pages that rank higher in Google are more likely to be included in AI Overviews, ChatGPT and Perplexity answers, so AI optimization works as a layer on top of SEO.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google, chatgpt, perplexity
- Applies when: none
- Does not apply when: none
- Evidence for: e-202612-0036, e-202612-0035, e-202612-0358, e-202612-0359, e-202612-0360, e-202612-0361, e-202612-0362
- Evidence against: e-202612-0363, e-202612-0364, e-202612-0365, e-202612-0366, e-202612-0367
- Would change it: A controlled comparison shows pages with strong Google rankings are cited no more often than pages with none.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

Even the supportive evidence says ranking first is at best a coin flip for an AI Overview citation.

## how-engines-pick-sources-005: The share of Google AI Overview citations that come from pages in the Google top 10 fell from about 76% in July 2025 to about 38% by March 2026, so top 10 ranking is a weaker direct source of citations than before.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Google AI Overviews, one data set measured in July 2025 and March 2026
- Does not apply when: ChatGPT, Perplexity and other engines
- Evidence for: e-202612-0355, e-202612-0356, e-202612-0363, e-202612-0035, e-202612-0357
- Evidence against: none
- Would change it: A later measurement on a comparable set of queries shows the top 10 share back near its 2025 level.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

Both main figures come from one vendor's data and the share may keep moving.

## how-engines-pick-sources-006: AI engines expand one user question into several related sub-queries, and the sources retrieved for those sub-queries decide which sites are named in the answer.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google, chatgpt
- Applies when: Google AI features and ChatGPT answers to buyer questions
- Does not apply when: none
- Evidence for: e-202612-0010, e-202612-0594, e-202612-n0003
- Evidence against: none
- Would change it: Logs of an engine's searches show it sends one query per answer with no related sub-queries.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-007: A post should target one main query and cover that query's fan-out sub-questions as H2 sections, instead of publishing a separate post for each sub-question.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: chatgpt
- Applies when: Posts aimed at answers that expand into sub-questions
- Does not apply when: none
- Evidence for: e-202612-0595
- Evidence against: none
- Would change it: A comparison shows separate posts per sub-question are cited more often than one post with those sub-questions as sections.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-008: ChatGPT cites only about half of the URLs it retrieves, so being retrieved and being cited are different outcomes.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: chatgpt
- Applies when: ChatGPT search answers
- Does not apply when: none
- Evidence for: e-202612-0368, e-202612-0369
- Evidence against: none
- Would change it: A larger measurement shows ChatGPT cites nearly all or very few of the URLs it retrieves.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-009: Sites operated by the business itself take the largest share of AI citations: about 57% overall in one vendor study, with ChatGPT at 47% and Gemini at 69%, and Gemini reported near 60% elsewhere.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: chatgpt, gemini
- Applies when: Gemini and ChatGPT citations in the measured studies
- Does not apply when: none
- Evidence for: e-202612-0021, e-202612-0022
- Evidence against: none
- Would change it: A comparable study of citations finds company-operated sites well below half of Gemini citations.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

The figures come from vendor research and practitioner reports and may change with each model release.

## how-engines-pick-sources-010: Google AI Overviews appear mostly on informational queries and rarely on shopping, navigational or local ones.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Google AI Overviews
- Does not apply when: none
- Evidence for: e-202612-0402, e-202612-0403
- Evidence against: e-202612-0404
- Would change it: Measurement shows commercial and transactional queries trigger AI Overviews as often as informational ones.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

One later study reports the informational share falling over 2025 as commercial queries rose.

## how-engines-pick-sources-011: Perplexity combines its own index with Google's and runs results through several reranking passes, including a machine-learning quality check that can discard a whole result set.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: perplexity
- Applies when: Perplexity
- Does not apply when: none
- Evidence for: e-202612-0009
- Evidence against: none
- Would change it: Perplexity documents a different retrieval design, or testing shows no reranking or result-set discarding.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

Described by third-party analysts, not confirmed by Perplexity.

## how-engines-pick-sources-012: Claude's web search citations track Brave Search results, but Anthropic does not document Brave as its only source and also runs its own crawler.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: claude
- Applies when: Claude web search
- Does not apply when: none
- Evidence for: e-202612-0007
- Evidence against: none
- Would change it: Anthropic documents its search sources, or tests show Claude citing pages that Brave does not index.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-013: ChatGPT runs about 1.4 to 2 searches per answer, like Perplexity and Copilot, but its search queries are far less repeatable: 91% were unique across repeated runs, against 14% for Perplexity and 47% for Copilot.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: chatgpt, perplexity, bing
- Applies when: One observational study of 10,000 prompts over 14 days
- Does not apply when: none
- Evidence for: e-202612-0067
- Evidence against: none
- Would change it: A repeat study finds ChatGPT's queries as repeatable as Perplexity's.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-014: A brand can start appearing in AI search answers within days, which is faster than traditional rankings usually move.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: chatgpt, perplexity, claude
- Applies when: ChatGPT, Perplexity and Claude answers
- Does not apply when: none
- Evidence for: e-202612-0409, e-202612-0410
- Evidence against: none
- Would change it: Tracked new pages take weeks or longer to appear in AI answers, as in classic SEO.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-015: A brand name shared with unrelated products makes search engines and AI chats confuse entities unless the site plainly states what kind of business it is.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google, chatgpt, claude, perplexity
- Applies when: brand names shared with other products
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: Tests show engines tell apart same-named brands without any clarifying statement on the site.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-016: AI answer engines favour sources that are authoritative, fresh, unbiased and easy to digest.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: none
- Does not apply when: none
- Evidence for: e-202612-0606, e-202612-n0073
- Evidence against: none
- Would change it: A study of cited pages finds these four traits do not separate cited pages from uncited ones.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-017: AI answers lift short, self-contained declarative sentences that say what a thing is and is not, and Google AI Overviews tend to cite the clearest direct answer rather than the best ranked page.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: none
- Does not apply when: none
- Evidence for: e-202612-0611, e-202612-0607, e-202612-0608
- Evidence against: none
- Would change it: Tests show cited passages are no shorter or more self-contained than uncited ones.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-018: AI answers split recommendations by buyer type instead of naming one best option, so pages should say who each option is best suited to.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Software and tool recommendation queries
- Does not apply when: none
- Evidence for: e-202612-0609, e-202612-0610
- Evidence against: none
- Would change it: Repeated prompts show engines naming one best option regardless of buyer type.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-019: In AI answers to alternatives prompts, dedicated alternatives and versus pages make up roughly 34 to 43 percent of the cited URLs.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: chatgpt, perplexity, gemini
- Applies when: AI answers to alternatives prompts
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: A direct study of alternatives prompts finds such pages well outside that range.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

The figure is second-hand from a study with no link.

## how-engines-pick-sources-020: For comparison, alternatives and best-tool queries about niche software, Google results are dominated by vendor-written pages and software directories, and vendor domains keep outranking a newer neutral comparison for months.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Niche B2B software alternatives, versus and tool roundup queries
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: Result pages for these queries show independent editorial pages holding most top positions.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-021: Google's ranking systems prioritize helpful, reliable, people-first content over content made mainly to rank.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Google Search
- Does not apply when: none
- Evidence for: e-202612-0413, e-202612-0414, e-202612-0415, e-202612-0416
- Evidence against: none
- Would change it: Google states its systems no longer weigh whether content was made for people.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-022: Google rewards content that adds something original beyond what other pages already say, and content that adds nothing new risks not ranking, whether or not it was written by AI.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Google Search
- Does not apply when: none
- Evidence for: e-202612-0612, e-202612-0613, e-202612-0614, e-202612-n0129
- Evidence against: none
- Would change it: Pages that repeat existing content are shown ranking as well as original ones, or Google denies scoring new information.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

The new-information patent is asserted without a patent number.

## how-engines-pick-sources-023: In a 2026 survey of 131 SEO practitioners, relevance ranked first, backlinks second and content quality third among Google ranking factors.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: google
- Applies when: Opinion of surveyed practitioners
- Does not apply when: none
- Evidence for: e-202612-0411, e-202612-0412
- Evidence against: none
- Would change it: A later survey of comparable practitioners orders these factors differently.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

A survey of opinion, not a measurement of Google.

## how-engines-pick-sources-024: Small independent sites can still rank and earn in Google despite the dominance of large brands.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Google Search
- Does not apply when: none
- Evidence for: e-202612-0428, e-202612-0429, e-202612-0430, e-202612-n0129
- Evidence against: e-202612-0431
- Would change it: Ranking data shows new small sites almost never reach top results in their niche.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

Large media brands owned most first-place content results in one large data set.

## how-engines-pick-sources-025: A site with deep coverage of one narrow subject ranks better in Google than a site with a few articles on many subjects, and a small site can outrank large publishers by going deeper on one aspect.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Google Search
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: Sites with broad shallow coverage rank as well as focused ones in the same niche.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-026: A new site's early articles in a topic gain rankings only after the site reaches a threshold of articles on that topic, and that threshold varies widely by niche.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: new sites
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: New sites are shown ranking steadily from their first article with no threshold effect.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-027: Topical relevance carries across topics one step apart, so a site with many articles on one subject has a better chance of ranking for a closely adjacent subject than a site starting from nothing.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: none
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: Established topical sites rank no better on adjacent topics than new sites do.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-028: AI systems find and judge a YouTube video's content through its transcript.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: YouTube videos
- Does not apply when: none
- Evidence for: e-202612-0615
- Evidence against: none
- Would change it: Tests show videos without transcripts are cited as often as videos with them.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-029: Authority for AI search is expected to accrue on platforms where named experts put their reputation on the line, such as LinkedIn and YouTube.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: none
- Does not apply when: none
- Evidence for: e-202612-0617, e-202612-0618
- Evidence against: none
- Would change it: Citation data shows anonymous platforms are cited at least as often as named-expert platforms.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

Presented as a theory by its source, not a measured result.

## how-engines-pick-sources-030: A made-up blog post published in about 20 minutes can be repeated as fact by ChatGPT and Google within 24 hours.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: chatgpt, google
- Applies when: One reported experiment on an obscure topic
- Does not apply when: none
- Evidence for: e-202612-0616
- Evidence against: none
- Would change it: Repeating the experiment shows the engines do not repeat the false post.
- Reviewed: 2026-12-04
- Review by: 2027-03-04
- Flags: none
- Was: none

## how-engines-pick-sources-031: Content reportedly has to pass an eligibility gate to appear in the discovery feed: content that breaks policy is filtered out, and low-quality content gets an experience-and-trust check before it can be filtered.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Content that seeks to appear in the discovery feed
- Does not apply when: none
- Evidence for: e-202612-n0057
- Evidence against: none
- Would change it: Documentation or tests showing that policy-breaking or low-quality content reaches the feed without such a gate
- Reviewed: 2026-12-12
- Review by: none
- Flags: none
- Was: none

## how-engines-pick-sources-032: Data from the Google doc leak and Mark Williams-Cook's research are said to show that user signals play a role in Google ranking, so matching user intent has value.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Pages that aim to rank in Google Search
- Does not apply when: AI answer engines other than Google
- Evidence for: e-202612-n0124
- Evidence against: none
- Would change it: Evidence that Google does not use user signals in ranking, or that intent match does not affect how pages rank
- Reviewed: 2026-12-12
- Review by: none
- Flags: none
- Was: none

## how-engines-pick-sources-033: In one check of "best software" searches, vendor-first vendor lists fell from 37% of Google AI Overview links in June to 2% in December, while vendor product pages rose from 12% to 45%.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Google AI Overviews on "best software" searches, in one check comparing June and December
- Does not apply when: Other query types, other AI engines, and classic Google results
- Evidence for: e-202612-n0265
- Evidence against: none
- Would change it: A larger data set showing vendor-first lists still hold a large share of AI Overview links on best software searches, or that product pages did not gain share
- Reviewed: 2026-12-25
- Review by: none
- Flags: none
- Was: none

## how-engines-pick-sources-034: Google uses mobile-first indexing and gives more weight to content that can be seen without scrolling.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: pages indexed by Google, judged by their mobile version
- Does not apply when: search and AI engines other than Google
- Evidence for: e-202701-n0003
- Evidence against: none
- Would change it: A Google statement or a test showing that content placed below the first screen is weighted the same as content seen without scrolling.
- Reviewed: 2027-01-02
- Review by: none
- Flags: none
- Was: none

## how-engines-pick-sources-035: Google says it generally presumes that individual pages, including new ones, match the overall quality of the other pages on their domain.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Pages in Google Search, including newly published pages on an existing domain
- Does not apply when: Search and AI engines other than Google
- Evidence for: e-202701-n0006
- Evidence against: none
- Would change it: Google documentation saying it judges each page's quality with no presumption from the rest of the domain
- Reviewed: 2027-01-02
- Review by: 2027-04-02
- Flags: none
- Was: none
