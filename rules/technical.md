# Technical: crawling, indexing, rendering, speed, robots and AI crawlers, llms.txt

Scope: Technical SEO: crawling, indexing, sitemaps, rendering, canonicals, hreflang and international structure, site speed, robots.txt, AI crawlers and llms.txt.

Own results: none yet.

## technical-001: Put the main content in the initial server-rendered HTML, because crawlers and AI agents mostly read what the first response contains and read JavaScript-only content poorly.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: google, chatgpt, perplexity, gemini, claude
- Applies when: Pages whose content is injected by client-side JavaScript
- Does not apply when: none
- Evidence for: e-202612-0056, e-202612-0184, e-202612-0261, e-202612-n0019, e-202612-n0115, e-202612-n0300, e-202612-n0326
- Evidence against: none
- Would change it: A controlled test showing agents and crawlers read JavaScript-injected content as reliably as server-rendered content
- Reviewed: 2026-12-29
- Review by: 2027-06-27
- Flags: none
- Was: none

## technical-002: Pages that AI crawlers cannot reach limit AI visibility, and letting those crawlers in (robots.txt, firewall, CDN) can lift AI traffic.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: chatgpt, perplexity, claude, google
- Applies when: Sites that want to be cited by AI assistants
- Does not apply when: Sites that choose to block AI crawlers
- Evidence for: e-202612-0481, e-202612-0482, e-202612-n0148, e-202612-n0149, e-202612-n0166
- Evidence against: none
- Would change it: Sites that fix crawler access and see no change in AI referrals or citations over a long enough window
- Reviewed: 2026-12-16
- Review by: 2027-06-14
- Flags: none
- Was: none

## technical-003: A firewall or CDN that answers agents with a 403 or challenge page blocks them whatever robots.txt allows.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Sites behind a WAF or CDN bot protection
- Does not apply when: none
- Evidence for: e-202612-0055, e-202612-n0247, e-202612-n0248
- Evidence against: none
- Would change it: Evidence that agents get through bot challenges as often as through open pages
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-004: AI vendors run separate crawlers for search, for user-triggered fetching and for model training, each with its own robots.txt control, so blocking a training crawler does not necessarily block citations while blocking a search crawler may reduce visibility.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: chatgpt, perplexity, claude
- Applies when: Sites setting robots.txt rules for OpenAI, Anthropic, Perplexity or Meta bots
- Does not apply when: none
- Evidence for: e-202612-0048, e-202612-0053, e-202612-0052, e-202612-0049, e-202612-0050, e-202612-n0168
- Evidence against: none
- Would change it: A vendor merging its search and training crawlers under one control, or a test showing training-bot blocks remove citations
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

Crawler names and roles are set by each vendor and can change.

## technical-005: User-triggered AI fetchers (ChatGPT-User, Perplexity-User, meta-externalfetcher) may not follow robots.txt, so robots.txt rules do not reliably control them.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: chatgpt, perplexity
- Applies when: Sites using robots.txt to control AI fetches made on a user's request
- Does not apply when: Search and training crawlers, which vendors say they control through robots.txt
- Evidence for: e-202612-0049, e-202612-0050, e-202612-0052, e-202612-n0078
- Evidence against: none
- Would change it: Vendor documentation saying these fetchers follow robots.txt
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

ChatGPT Search inclusion is managed through OAI-SearchBot, not ChatGPT-User.

## technical-006: Google-Extended is a robots.txt token for certain Gemini uses and does not affect Google Search inclusion or ranking.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google, gemini
- Applies when: Sites deciding whether to block Google-Extended
- Does not apply when: none
- Evidence for: e-202612-0051
- Evidence against: none
- Would change it: Google documentation tying Google-Extended to Search inclusion
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-007: A named robots.txt group (such as one for GPTBot) replaces the wildcard rules for that bot, and an allowlist of named crawlers silently excludes agent search APIs that run their own crawlers.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: robots.txt files with named user-agent groups
- Does not apply when: none
- Evidence for: e-202612-0054
- Evidence against: none
- Would change it: A bot that applies wildcard rules on top of its own named group
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-008: A robots.txt that allows all crawlers already admits the major AI crawlers, so listing each one separately adds nothing.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: chatgpt, claude, perplexity, google
- Applies when: Sites that want to be crawled by AI bots
- Does not apply when: robots.txt files that also name individual bots with their own groups, which replace the wildcard for that bot
- Evidence for: none
- Evidence against: none
- Would change it: A major AI crawler that does not crawl under a wildcard allow
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-009: Without a robots.txt and a sitemap, crawlers default to allow, but the site has no place to declare its sitemap and nothing to submit to search consoles.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google, bing
- Applies when: Sites without these files
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: none
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-010: A robots.txt block alone does not stop a page from being indexed.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Pages that must stay out of search results
- Does not apply when: none
- Evidence for: e-202612-0276
- Evidence against: none
- Would change it: A search engine documenting that robots.txt-blocked URLs are never indexed
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-011: Google Search does not use llms.txt, AI text files, new markup or markdown, and none are needed to appear in its generative AI features.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Sites aiming at AI Overviews or AI Mode
- Does not apply when: none
- Evidence for: e-202612-0060, e-202612-0059, e-202612-n0099, e-202612-n0121
- Evidence against: none
- Would change it: Google announcing support for llms.txt or another AI file
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-012: ChatGPT, Claude and Perplexity read llms.txt and other machine-readable files such as a pricing markdown file when they are present, and publishing them is said to help assistants find and cite a site.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: chatgpt, claude, perplexity
- Applies when: Sites that want to be cited by these assistants
- Does not apply when: Google, which does not use these files
- Evidence for: e-202612-0059
- Evidence against: e-202612-n0076, e-202612-n0288
- Would change it: A test showing these assistants never fetch or use llms.txt when present
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-013: Agents mostly read the same pages people do (docs and homepage) and rarely fetch sitemap files or well-known files by guessing paths.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Sites tuning pages for AI agents
- Does not apply when: none
- Evidence for: e-202612-0057
- Evidence against: none
- Would change it: Independent agent logs showing frequent path-guessing for discovery files
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

Figures come from one vendor's research.

## technical-014: Link discovery files (llms.txt, openapi files, well-known files, AGENTS.md) from pages agents already read, because nearly all agent visits to them arrive through a link, not a guessed path.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Sites publishing agent discovery files
- Does not apply when: none
- Evidence for: e-202612-0057
- Evidence against: none
- Would change it: Agent logs showing unlinked discovery files are fetched as often as linked ones
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

Figures come from one vendor's research.

## technical-015: Serving a Markdown version of a page, content negotiation or agent detection did not change agent task success in a controlled experiment, even though agents often requested Markdown.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: none
- Applies when: A documentation site tested under many configurations
- Does not apply when: none
- Evidence for: e-202612-0058
- Evidence against: none
- Would change it: A replication on other site types where Markdown versions raise agent success
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: recheck
- Was: none

One vendor experiment on one docs site.

## technical-016: Missing paths should return a real 404 or a redirect status code, not a 200 page.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: All sites that agents or crawlers visit
- Does not apply when: none
- Evidence for: e-202612-0056
- Evidence against: none
- Would change it: Evidence that agents handle soft-404 pages as well as real status codes
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-017: Google's Open Knowledge Format (OKF), introduced in June 2026, is an open format for describing knowledge about data and systems, and Google has not presented it as a Search or AI Overviews signal.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: google
- Applies when: Sites considering OKF for SEO
- Does not apply when: none
- Evidence for: e-202612-0061, e-202612-0062, e-202612-0060
- Evidence against: none
- Would change it: Google announcing that OKF is read by Search or an AI search feature
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-018: An OKF bundle can be repurposed to make a marketing site readable by agents.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Sites experimenting with agent-readable content
- Does not apply when: none
- Evidence for: e-202612-0063
- Evidence against: none
- Would change it: A test showing agents do not use OKF files on sites
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

Proposed by one author who promotes the idea.

## technical-019: Navigation that relies only on JavaScript can stop search engines following links, so use crawlable HTML links.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Sites with script-driven menus or links
- Does not apply when: none
- Evidence for: e-202612-0278
- Evidence against: none
- Would change it: Evidence that search engines follow script-only navigation as reliably as HTML links
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-020: Schema markup injected by client-side JavaScript does not appear in static HTML or text-only fetches, so its absence there does not show it is missing: check with a rendering tool such as the Rich Results Test.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Auditing schema with a raw fetch
- Does not apply when: none
- Evidence for: e-202612-0249
- Evidence against: none
- Would change it: none
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-021: Requesting indexing once in Search Console is enough; requesting again does not speed indexing.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Pages already submitted through URL inspection
- Does not apply when: none
- Evidence for: e-202612-0260
- Evidence against: none
- Would change it: A test where repeated requests shorten time to indexing
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-022: After publishing, submitting the URL in Google Search Console and notifying Bing through IndexNow speeds up discovery.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google, bing
- Applies when: Newly published or updated pages
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: A test showing no difference in time to index with and without submission
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-023: IndexNow, together with a fully set up Bing Webmaster Tools account, gets new and updated content into Bing's index faster, which matters for Copilot and ChatGPT search.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: bing, chatgpt
- Applies when: Sites that want faster Bing indexing
- Does not apply when: none
- Evidence for: e-202612-0043
- Evidence against: none
- Would change it: A test showing no faster Bing indexing with IndexNow
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-024: Crawling a page no longer implies indexing it, and indexing on both Google and Bing has become slower than it was.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google, bing
- Applies when: New pages waiting to be indexed
- Does not apply when: none
- Evidence for: e-202612-n0020
- Evidence against: none
- Would change it: Index-time data showing no slowdown
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-025: One practitioner reported that slow indexing of new pages improved after fixing the sitemap, adding internal links, adding schema and resubmitting URLs.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: A single reported case of slow indexing
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: A controlled test where these steps do not change indexing speed
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

Reported result from one site, not tested.

## technical-026: Requesting a crawl through Brave's submit-url page only alerts Brave's crawler: there is no webmaster console or sitemap submission, so referrals from Brave search are the way to check it worked.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: claude
- Applies when: Sites submitting to Brave
- Does not apply when: none
- Evidence for: e-202612-0008
- Evidence against: none
- Would change it: Brave launching a webmaster console or sitemap submission
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-027: A single XML sitemap file is limited to 50,000 URLs or 50 MB uncompressed.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: All sitemaps
- Does not apply when: none
- Evidence for: e-202612-0222, e-202612-0185
- Evidence against: none
- Would change it: Google changing the documented limits
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

Limits are set by Google and may change.

## technical-028: Hreflang alternate (xhtml:link) child elements in a sitemap do not count toward the URL limit, so with full hreflang the file size limit is reached first.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: google
- Applies when: Multilingual sitemaps with hreflang alternates
- Does not apply when: none
- Evidence for: e-202612-0221, e-202612-0222
- Evidence against: none
- Would change it: Google counting child elements toward the URL limit again
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-029: Split sitemaps by page type (or by content type for multilingual sites, not by locale), and submit the sitemap index in Search Console and reference it in robots.txt.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: google
- Applies when: Large or programmatic or multilingual sites
- Does not apply when: Small sites with one sitemap
- Evidence for: e-202612-0183, e-202612-0223, e-202612-0224
- Evidence against: none
- Would change it: Evidence that splitting by locale or leaving one file indexes as well
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-030: Set sitemap lastmod to the page's real modified date, not the build time, because faking lastmod without real changes leads Google to stop trusting it.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Sites that generate sitemaps automatically
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: Google saying it ignores lastmod entirely or trusts build-time dates
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-031: Crawl budget is a concern mainly for very large or frequently updated sites, and redundant URLs such as broken hreflang links consume it.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Very large or fast-changing sites
- Does not apply when: Small sites
- Evidence for: e-202612-0242, e-202612-0245, e-202612-0246
- Evidence against: none
- Would change it: Google documenting crawl budget limits for small sites
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-032: For programmatic page sets, noindex very thin variations and prioritize high-volume patterns to manage crawl budget and indexation.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Programmatic page sets
- Does not apply when: none
- Evidence for: e-202612-0183
- Evidence against: none
- Would change it: Evidence that thin programmatic pages left indexable do not harm indexation
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-033: Google has no inherent ranking preference for subfolders over subdomains.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Choosing where to host a section
- Does not apply when: none
- Evidence for: e-202612-0176, e-202612-0273
- Evidence against: none
- Would change it: A controlled move showing a consistent ranking gap between the two
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-034: A subdomain section needs its own internal links and sitemap, and links between it and the main site matter more, than a subfolder section, which inherits the main site's links and structure.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Sections hosted on a subdomain
- Does not apply when: none
- Evidence for: e-202612-0176, e-202612-0274
- Evidence against: none
- Would change it: Evidence that subdomains perform the same without extra linking
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-035: A reverse-proxied subpath section behaves like same-platform pages for SEO if the pages are fully rendered, canonical to the main domain and linked from it.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Sections served on a subpath through a reverse proxy
- Does not apply when: none
- Evidence for: e-202612-0275
- Evidence against: none
- Would change it: Evidence that proxied sections rank worse than native pages when fully rendered and canonical
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-036: An origin-wide noindex header can pass through a reverse proxy and deindex the proxied production pages.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Proxied sections whose origin (such as staging) sends noindex headers
- Does not apply when: none
- Evidence for: e-202612-0277
- Evidence against: none
- Would change it: none
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-037: Most traffic losses after a platform migration come from changed URLs without redirects, lost metadata and broken internal links, not from the new platform itself.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Site migrations
- Does not apply when: none
- Evidence for: e-202612-0279
- Evidence against: none
- Would change it: Migration studies attributing losses mainly to the platform
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-038: Redirecting every old URL to the homepage during a migration loses traffic; use one-to-one 301 redirects to the closest new page.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Site migrations with changed URLs
- Does not apply when: none
- Evidence for: e-202612-0280
- Evidence against: none
- Would change it: Evidence that bulk homepage redirects keep traffic as well as one-to-one redirects
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-039: Use consistent trailing slashes and URL formats across paths, canonicals, hreflang and sitemaps, because the slash is a significant part of the URL.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: All sites
- Does not apply when: none
- Evidence for: e-202612-0231
- Evidence against: none
- Would change it: Google treating slash variants as the same URL
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-040: Each paginated page should carry its own self-referencing canonical rather than canonicalizing to page one.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: google
- Applies when: Paginated lists
- Does not apply when: none
- Evidence for: e-202612-0228
- Evidence against: none
- Would change it: Google documenting that canonicalizing to page one is preferred
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-041: Hreflang annotations must be reciprocal: if page X names page Y, page Y must name page X, or Google may ignore them.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Sites using hreflang
- Does not apply when: none
- Evidence for: e-202612-0209
- Evidence against: none
- Would change it: Google accepting one-way hreflang
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-042: Google accepts hreflang in HTML link tags, HTTP headers or the XML sitemap and treats them equivalently.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Sites choosing how to deliver hreflang
- Does not apply when: none
- Evidence for: e-202612-0210, e-202612-0211, e-202612-0223
- Evidence against: none
- Would change it: Evidence that one method is processed more reliably
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-043: Hreflang implementations often contain errors, and a missing self-referencing entry is a common one.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: google
- Applies when: Sites using hreflang
- Does not apply when: none
- Evidence for: e-202612-0213, e-202612-0212
- Evidence against: none
- Would change it: Audit data showing hreflang errors are rare
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: recheck
- Was: none

One study found 31% of international websites had hreflang errors.

## technical-044: Hreflang values must be valid ISO 639-1 language codes with optional ISO 3166-1 Alpha 2 region codes, so en-GB is right and en-UK is wrong.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Sites using hreflang
- Does not apply when: none
- Evidence for: e-202612-0214, e-202612-0215
- Evidence against: none
- Would change it: Google supporting other code lists
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-045: x-default is a recommended fallback for users whose language or region matches no variant, not a requirement for valid hreflang.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: google
- Applies when: Sites using hreflang
- Does not apply when: none
- Evidence for: e-202612-0216, e-202612-0217
- Evidence against: none
- Would change it: Google requiring x-default
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-046: Hreflang need not be on every page; it is enough on pages that receive wrong-language or wrong-country traffic.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Sites where hreflang is costly to maintain
- Does not apply when: none
- Evidence for: e-202612-0220
- Evidence against: none
- Would change it: Evidence that partial hreflang causes more wrong-language results
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-047: Bing does not rely on hreflang, so it is a weak signal there; other signals such as language declarations and country domains matter more.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: bing, google
- Applies when: Sites targeting international Bing users
- Does not apply when: Google
- Evidence for: e-202612-0218, e-202612-0219
- Evidence against: none
- Would change it: Bing documenting hreflang support
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

The sources are from 2015 and 2022 and Bing may have changed.

## technical-048: Give each distinct translated locale page a self-referencing canonical: a canonical pointing to another language suppresses the non-canonical locale, and Google ignores hreflang on a URL canonicalized elsewhere.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: google
- Applies when: Distinct translated locale pages
- Does not apply when: Same-language regional duplicates, where a shared preferred canonical is acceptable
- Evidence for: e-202612-0225
- Evidence against: none
- Would change it: Google honoring hreflang on cross-canonicalized URLs
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-049: Google may show a single version of near-identical same-language regional pages even when hreflang is present.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Same-language pages with small regional variations
- Does not apply when: Pages with genuinely different content per region
- Evidence for: e-202612-0226, e-202612-0227, e-202612-0241
- Evidence against: none
- Would change it: Google reliably serving each regional version when hreflang is present
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-050: Localized versions are treated as duplicates only when the main content stays untranslated, so translating only boilerplate creates duplicate clusters.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Translated locale pages
- Does not apply when: none
- Evidence for: e-202612-0239, e-202612-0240
- Evidence against: none
- Would change it: none
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-051: Do not use noindex or cross-language canonicals to hide thin locale pages, since that wastes crawl budget or conflicts with hreflang; do not create locale pages that cannot be made helpful.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: google
- Applies when: Multilingual sites with weak locale pages
- Does not apply when: none
- Evidence for: e-202612-0241, e-202612-0242
- Evidence against: none
- Would change it: Evidence that noindexed thin locale pages carry no cost
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-052: Give every locale its own URL prefix; hiding the locale from URLs stops search engines telling language versions apart. Subdomains and subdirectories are essentially equivalent for this, and URL parameters for language are not recommended.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Multilingual sites
- Does not apply when: none
- Evidence for: e-202612-0229, e-202612-0233, e-202612-0234
- Evidence against: none
- Would change it: Google documenting that cookie or header-based locale works as well as separate URLs
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-053: Locale-adaptive pages that change by IP or Accept-Language are a problem because Googlebot crawls from US IPs and sends no Accept-Language header; use separate locale URLs with hreflang.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Sites that serve different content at one URL by visitor location or language
- Does not apply when: none
- Evidence for: e-202612-0230
- Evidence against: none
- Would change it: Google crawling with varied locales
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-054: The Search Console International Targeting report is deprecated, so geotargeting relies on hreflang, content language and linking patterns.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Sites that used the report
- Does not apply when: none
- Evidence for: e-202612-0232
- Evidence against: none
- Would change it: Google restoring the report
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-055: Google identifies a page's target audience from signals such as country-code domains, local language and currency, local addresses and phone numbers, links from local sites and Business Profile.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Sites targeting a country or region
- Does not apply when: none
- Evidence for: e-202612-0247
- Evidence against: none
- Would change it: none
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-056: Next.js alternates.languages does not add a self-referencing xhtml:link for the loc URL, so add the current locale explicitly.

- Grade: Likely
- Reads as: Do this unless it costs a lot
- Platforms: none
- Applies when: Next.js sitemaps with alternates.languages
- Does not apply when: Other frameworks
- Evidence for: e-202612-0235
- Evidence against: none
- Would change it: Next.js adding the self entry automatically
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

Framework behavior can change between versions.

## technical-057: Core Web Vitals good thresholds are LCP under 2.5 seconds, INP under 200 milliseconds and CLS under 0.1.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Page speed audits
- Does not apply when: none
- Evidence for: e-202612-0248
- Evidence against: none
- Would change it: Google changing the thresholds
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

Thresholds are set by Google and may change.

## technical-058: Copilot puts more weight on page speed, with sub-2-second load times a clear threshold.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: bing
- Applies when: Sites seeking Copilot visibility
- Does not apply when: none
- Evidence for: e-202612-0042
- Evidence against: none
- Would change it: Microsoft documentation or tests showing no speed effect on Copilot
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-059: A caching plugin and a CDN support site speed.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: Sites on CMS platforms such as WordPress
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: Measurements showing no speed gain from caching or a CDN
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-060: Publish posts with exactly one H1 (the title), use H2 and H3 for sections and sub-steps, and keep bold text for rare emphasis.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Blog posts
- Does not apply when: none
- Evidence for: e-202612-0605
- Evidence against: none
- Would change it: A test showing multiple H1s or heavy bold perform better
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## technical-061: Google says sites hosting a significant amount of explicit video content without crawlable video files may see all their explicit pages, including non-video pages, demoted in both web and video search results.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Sites that host a significant amount of explicit video content and do not give Google crawlable video files
- Does not apply when: Sites whose video files are crawlable, and sites without a significant amount of explicit video content
- Evidence for: e-202612-n0098, e-202612-n0120, e-202612-n0139, e-202612-n0220
- Evidence against: none
- Would change it: Google documentation dropping or narrowing this demotion, or evidence that non-video explicit pages on such sites are not demoted
- Reviewed: 2026-12-13
- Review by: 2027-06-11
- Flags: none
- Was: none

## technical-062: In one case, Cloudflare's verified bot category labelled most ChatGPT-User requests and ClaudeBot as verified but none of the Claude-User or PerplexityBot requests, so a rule that lets in only verified bots can miss those fetchers.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: chatgpt, claude, perplexity
- Applies when: Sites behind Cloudflare that use the verified bot category to decide which AI crawlers and fetchers to allow, as seen on one test site
- Does not apply when: Sites not behind Cloudflare, or sites that allow AI bots by their own rules and not by the verified label
- Evidence for: e-202612-n0107, e-202612-n0108, e-202612-n0109
- Evidence against: none
- Would change it: Logs from other Cloudflare sites showing Claude-User or PerplexityBot requests labelled as verified, or Cloudflare adding them to its verified bot list
- Reviewed: 2026-12-12
- Review by: none
- Flags: none
- Was: none

## technical-063: In one case, Cloudflare's standard Bot Fight Mode ran independently of custom WAF skip rules, so a skip rule written to let bots in does not by itself exempt them from Bot Fight Mode.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: Sites behind Cloudflare that use custom WAF skip rules to let crawlers or AI bots through while standard Bot Fight Mode is on, as described for one site
- Does not apply when: Sites not behind Cloudflare, or sites with Bot Fight Mode turned off
- Evidence for: e-202612-n0236
- Evidence against: none
- Would change it: Cloudflare documentation or tests showing that custom WAF skip rules do bypass standard Bot Fight Mode
- Reviewed: 2026-12-23
- Review by: none
- Flags: none
- Was: none
