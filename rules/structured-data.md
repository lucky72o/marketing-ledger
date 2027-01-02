# Structured data

Scope: Structured data (schema markup, JSON-LD): which types Google still rewards, how markup must match the page, and whether it affects AI citations.

Own results: none yet.

## structured-data-001: Structured data must match the visible page content, and markup for content that is not on the page risks being treated as spam.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: any page that carries structured data
- Does not apply when: none
- Evidence for: e-202612-0206
- Evidence against: none
- Would change it: Google stating that markup may differ from the visible content without any penalty.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

One practical way to keep them in step is to generate the markup and the visible text from the same source.

## structured-data-002: Valid structured data does not guarantee a Google rich result: the type must be one Google supports for search appearances, and Google decides whether to show it.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: any markup that passes validation
- Does not apply when: none
- Evidence for: e-202612-0204, e-202612-0207
- Evidence against: none
- Would change it: Google documenting that valid markup of any Schema.org type always earns a rich result.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-003: Google recommends JSON-LD as the format for structured data.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: none
- Does not apply when: none
- Evidence for: e-202612-0205
- Evidence against: none
- Would change it: Google recommending another format over JSON-LD.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-004: Google says structured data is not required for generative AI search and no special markup is needed, but it is still worth keeping for overall SEO.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Google generative AI search
- Does not apply when: none
- Evidence for: e-202612-0039
- Evidence against: none
- Would change it: Google documenting a markup type that generative AI search requires.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-005: Adding schema markup has no meaningful effect on how often a page is cited in AI answers.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google, chatgpt
- Applies when: AI Overviews, AI Mode and ChatGPT, in one Ahrefs study
- Does not apply when: none
- Evidence for: e-202612-0371
- Evidence against: none
- Would change it: A controlled study showing a repeatable citation gain from schema changes.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-006: FAQPage markup is associated with more citations in Perplexity answers, according to third-party analyses that Perplexity has not confirmed.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: perplexity
- Applies when: Perplexity
- Does not apply when: none
- Evidence for: e-202612-0037, e-202612-0121
- Evidence against: none
- Would change it: A controlled test showing no citation difference with and without FAQPage markup.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-007: A post with a visible FAQ block can carry FAQPage JSON-LD for that block, but Google no longer shows FAQ rich results, so any value is for other engines and is unproven.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: blog posts with an FAQ section, where the markup is wanted for engines other than Google
- Does not apply when: Google Search, where the FAQ rich result is no longer shown
- Evidence for: e-202612-0604
- Evidence against: e-202612-0810, e-202612-0201
- Would change it: Evidence that engines ignore FAQPage markup entirely, or evidence that some engine uses it.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

Earlier advice to add FAQ schema to win Google results is out of date: Google ended the feature in May 2026.

## structured-data-008: FAQ markup no longer earns a Google rich result on any site.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: Google Search
- Does not apply when: none
- Evidence for: e-202612-0201, e-202612-0810
- Evidence against: none
- Would change it: Google bringing FAQ rich results back.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-009: FAQPage markup should mirror the visible FAQ questions one to one, with plain-text answers that contain no links.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: pages with FAQPage JSON-LD
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: Google documenting that FAQ answers may differ from the page or must include links.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-010: On affiliate and informational blogs, FAQ schema is enough for a post and complex schema is not needed, though Google no longer shows FAQ rich results.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: affiliate and informational blogs
- Does not apply when: Expecting a Google FAQ rich result, which Google no longer shows
- Evidence for: none
- Evidence against: e-202612-0810
- Would change it: A test showing Article or other markup improves visibility on such blogs.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-011: BreadcrumbList structured data helps search engines understand a site's hierarchy, including the page set of a programmatic site.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: sites with a page hierarchy, including programmatic page sets
- Does not apply when: none
- Evidence for: e-202612-0287, e-202612-0186
- Evidence against: none
- Would change it: Evidence that engines ignore breadcrumb markup when building site structure.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-012: Organization schema with sameAs links to the brand's official profiles, used consistently across the site, helps establish the brand as one entity.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google, chatgpt, perplexity, gemini
- Applies when: brand sites
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: A test showing no change in entity recognition after adding sameAs links.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-013: Person markup with sameAs links to the founders' profiles lets machines connect a person's name to the business.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: businesses whose name is shared with unrelated entities
- Does not apply when: none
- Evidence for: none
- Evidence against: none
- Would change it: A test showing no disambiguation gain from Person markup.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-014: Self-serving LocalBusiness review markup does not earn review stars just because the business shows testimonials on its own site.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: google
- Applies when: LocalBusiness pages with the business's own testimonials
- Does not apply when: none
- Evidence for: e-202612-0268
- Evidence against: none
- Would change it: Google documenting stars for self-served review markup.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-015: A vendor-run study of agent runs publishes practices for AI-agent-readable pages, based on measured agent behaviour.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: pages read by AI agents
- Does not apply when: none
- Evidence for: e-202612-0041
- Evidence against: none
- Would change it: An independent study contradicting the vendor's measurements.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-016: A competitor audit that compares schema markup is treated as one page factor among many, with no schema types named as decisive.

- Grade: Unproven
- Reads as: A claim to watch
- Platforms: none
- Applies when: pages in a competitor audit
- Does not apply when: none
- Evidence for: e-202612-0704
- Evidence against: none
- Would change it: Evidence that matching competitors' schema types changes rankings.
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: none

## structured-data-017: Google showed FAQ rich results, limited to government and health sites after 2023, until it ended the feature in May 2026.

- Grade: Retired
- Reads as: Kept, with the date it stopped
- Platforms: google
- Applies when: none
- Does not apply when: none
- Evidence for: e-202612-0040, e-202612-0810
- Evidence against: e-202612-0201
- Would change it: none
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: Likely, retired 2026-05-07

## structured-data-018: Google showed HowTo rich results.

- Grade: Retired
- Reads as: Kept, with the date it stopped
- Platforms: google
- Applies when: none
- Does not apply when: none
- Evidence for: none
- Evidence against: e-202612-0202
- Would change it: none
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: Likely, retired 2023-09-13

## structured-data-019: Google showed a sitelinks search box in results, and adding SearchAction markup could enable it.

- Grade: Retired
- Reads as: Kept, with the date it stopped
- Platforms: google
- Applies when: none
- Does not apply when: none
- Evidence for: none
- Evidence against: e-202612-0203
- Would change it: none
- Reviewed: 2026-12-04
- Review by: 2027-06-02
- Flags: none
- Was: Likely, retired 2024-11-21

## structured-data-020: Google says it uses structured data to understand a page's content and to show that content as a rich result, a richer appearance in search results.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: pages in Google Search that carry structured data
- Does not apply when: search and AI engines other than Google
- Evidence for: e-202701-n0007
- Evidence against: none
- Would change it: Google documentation saying it no longer uses structured data to understand page content or to show rich results
- Reviewed: 2027-01-02
- Review by: 2027-07-01
- Flags: none
- Was: none

## structured-data-021: Google says to indicate paywalled content on a site to help it differentiate that content from cloaking, which violates its spam policies.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: sites with paywalled content that Google crawls
- Does not apply when: sites with no paywalled content
- Evidence for: e-202701-n0008
- Evidence against: none
- Would change it: Google documentation dropping this advice or saying paywalled content is no longer at risk of being read as cloaking
- Reviewed: 2027-01-02
- Review by: 2027-07-01
- Flags: none
- Was: none

## structured-data-022: Google says information about an organization, such as logo, legal name, address, contact information and company identifiers, can show up in knowledge panels.

- Grade: Confirmed
- Reads as: Do this
- Platforms: google
- Applies when: organization sites that give Google this information
- Does not apply when: search and AI engines other than Google
- Evidence for: e-202701-n0009
- Evidence against: none
- Would change it: Google documentation saying organization information no longer shows up in knowledge panels
- Reviewed: 2027-01-02
- Review by: 2027-07-01
- Flags: none
- Was: none
