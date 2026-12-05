# Digital Hostage Media

A static publication for cybersecurity, artificial intelligence, surveillance, digital privacy and consumer protection. Pages share `style.css` and require no build step or client-side JavaScript.

## Review and release

- Review `editorial-upgrade` in a branch preview before approving a production deployment. The existing apex site at `https://digitalhostagemedia.com/` redirects HTML filenames to extensionless URLs. Preview servers need the same HTML resolution, including the three stories under `/articles/`. Preserve redirects from legacy `.html` URLs.
- Complete human editorial approval of the three launch pieces. At first publication, add the actual publication date next to each byline with a `time` element and mirror it with `datePublished` in the Article JSON-LD. For substantial corrections, add a visible dated correction and `dateModified`.
- Confirm the apex serves the release, including `/robots.txt` and `/sitemap.xml`. The `www` hostname returned a Squarespace parking page during review. Configure it to redirect permanently to the apex with the path and query preserved, then check both HTTPS hosts. Confirm that unknown paths return HTTP 404 and that previews are excluded from indexing by the host.
- GitHub Issues is the current public corrections intake. Confirm notifications reach the person reviewing corrections. Add a monitored private contact once one is available and update the editorial and privacy pages together.
- Add relevant, rights-cleared images when available. Include useful alternative text, explicit dimensions and appropriate compression. For article rich-result and social previews, use an absolute URL for an image that represents the article.

## Google Search Console

1. In [Search Console](https://search.google.com/search-console), add a **Domain** property for `digitalhostagemedia.com`. Add the exact DNS TXT value Google provides at the authoritative DNS provider, then select **Verify** in Search Console. Keep that TXT record in place. For an apex-only URL-prefix property, Google also offers verification via an HTML file or meta tag. Use the value or file issued for the account.
2. Once the release is live, open **Sitemaps** and submit `https://digitalhostagemedia.com/sitemap.xml`. Check that Google reports it could read the file, and verify the sitemap URLs serve HTTP 200 and declare themselves as canonical.
3. In **URL Inspection**, test the live homepage, article index, book page and three launch articles. Review the rendered page, crawl permissions and canonical status. Request indexing for these priority URLs once any issues are resolved. Resubmit the sitemap as needed when adding URLs.
4. Monitor **Page indexing** and **Performance**. Track branded queries such as “Digital Hostage Media” separately from topic queries about passkeys, location data and AI verification. Use actual crawl and query data to prioritize coverage. Sitemap submission and inspection requests do not guarantee indexing or ranking.

Official guidance: [Search Essentials](https://developers.google.com/search/docs/essentials), [Ownership verification](https://support.google.com/webmasters/answer/9008080), [Sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap), [URL Inspection](https://support.google.com/webmasters/answer/9012289) and [Article structured data](https://developers.google.com/search/docs/appearance/structured-data/article).

## Newsletter and revenue

- The newsletter page accepts no submissions. When a provider is selected, update the privacy policy to identify the relevant processing, then configure explicit signup, confirmation and unsubscribe. Verify the full flow with a real test address before opening subscriptions.
- Keep the book as the primary commercial offer. Potential affiliate subjects include password managers and hardware security keys. Evaluate privacy practices, recovery options, platform support and total cost first. Include free or non-affiliate options when they serve readers, and disclose how products were evaluated.
- Add a plain-language commission disclosure beside or before affiliate links. Apply `rel="sponsored"` to compensated links and label paid placements. Leave source citations free of affiliate tracking. Confirm each program’s terms before adding any links.

See [FTC endorsement guidance](https://www.ftc.gov/business-guidance/resources/ftcs-endorsement-guides-what-people-are-asking) and [Google’s guidance on outbound link attributes](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links).
