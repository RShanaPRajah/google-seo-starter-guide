# Maintaining and Improving Website SEO

## Overview

After learning the basics of SEO, there are additional technical steps you can take to help Google discover, crawl, understand, and display your website correctly.

Maintaining website SEO involves managing crawling and indexing, handling duplicate pages, supporting international audiences, migrating URLs, improving performance, and monitoring your site's appearance in Google Search.

This guide covers practical techniques for managing these tasks as your website grows.

## 1. Manage Crawling and Indexing

Understanding how Google discovers pages, crawls content, indexes information, and serves search results is essential for diagnosing technical SEO problems.

### Duplicate Content and Canonical URLs

Duplicate or very similar pages can make it harder for Google to determine which URL should represent the content in Search.

A **canonical URL** identifies the preferred version of a page when multiple URLs contain duplicate or similar content.

Best practices:

- Identify duplicate URLs on your website.
- Use canonical tags when appropriate to indicate the preferred version.
- Link internally to your preferred URLs consistently.
- Avoid creating unnecessary duplicate pages.
- Remember that canonical tags are signals, not absolute instructions; Google may select a different canonical URL.

### Make Important Resources Accessible

Google needs access to the content and resources required to understand your pages.

Check that important pages and resources, including images, CSS, and JavaScript files, are accessible to the relevant Google crawlers.

If essential resources are blocked, Google may not be able to render or interpret a page as expected.

Use the URL Inspection tool in Google Search Console to:

- Inspect individual URLs.
- Check whether Google can crawl a page.
- Test the live page.
- Review the rendered result and identify potential resource-access problems.

Blocked pages or resources may not appear in reports in the same way as accessible URLs, so use URL Inspection when investigating specific crawling issues.

### Use `robots.txt` Correctly

The `robots.txt` file provides rules that tell crawlers which URLs they may request.

You can use it to manage crawling of areas that do not need to be crawled, including certain duplicate URLs or unimportant resources.

However, **`robots.txt` is not a reliable way to prevent a page from being indexed**. A blocked URL can sometimes still appear in Search if Google discovers it through other sources.

If you need to prevent a page from appearing in Search, use an appropriate `noindex` directive or restrict access through authentication.

Remember the difference:

- `robots.txt` controls crawling.
- `noindex` controls indexing when Google can crawl the page and process the directive.
- Authentication restricts access to protected content.

### Submit XML Sitemaps

An XML sitemap helps Google discover URLs that are important to your website.

Sitemaps are especially useful for large websites, recently updated pages, and content that may be difficult to discover through internal links.

A sitemap can include information such as the last significant modification date.

Best practices:

- Include canonical URLs that you want indexed.
- Update the sitemap when relevant content changes.
- Use accurate modification dates.
- Submit the sitemap through Google Search Console.
- Check for errors in sitemap processing.

Submitting a sitemap does not guarantee that Google will crawl or index every listed URL. Google can also discover pages that are not included in a sitemap.

## 2. Manage Multilingual and Multiregional Websites

If your website serves users in different countries or languages, make it clear which version is intended for each audience.

### Recommended Practices

- Create appropriate language or regional versions of your content.
- Use `hreflang` annotations to indicate the relationships between localized versions.
- Ensure each localized page has the correct content and URL.
- Provide links between language versions so visitors can navigate easily.
- Avoid relying only on automatic redirects based on a visitor's location or browser settings.

If your website changes content according to a user's location, test how Googlebot accesses and sees the page. Locale-dependent content can affect crawling if the crawler cannot discover all relevant versions.

A multilingual website should help both users and search engines understand which version is appropriate.

## 3. Move or Migrate Website URLs

Changing a URL or moving an entire website requires careful planning to preserve a good user experience and help Google process the changes.

### Migrating a Single URL

If a page permanently moves to another URL, configure a permanent redirect, usually a `301` redirect.

If the move is temporary, a `302` redirect is generally more appropriate.

After moving a page:

1. Redirect the old URL to the most relevant destination.
2. Update internal links to use the new URL.
3. Update canonical tags where necessary.
4. Update sitemap entries.
5. Check that the destination page works correctly.

If a page has been permanently removed and has no suitable replacement, return a genuine `404` or `410` status when appropriate.

A custom error page can help visitors find useful alternatives, but the server should still return the correct HTTP status. Avoid soft 404 errors, where a missing page returns a normal success status.

### Migrating an Entire Website

A full site migration may involve changing domains, URL structures, or both.

Before migrating:

- Map old URLs to their corresponding new URLs.
- Set up the necessary redirects.
- Update internal links and canonical tags.
- Prepare and submit the new sitemap.
- Verify that the new site is accessible to Google.
- Monitor indexing and traffic after the move.

Use Google's site-move guidance and Search Console tools where applicable to help Google discover the new URLs and transfer relevant signals.

Avoid redirecting every old page to the homepage if more relevant destinations exist.

## 4. Follow Additional Crawling and Indexing Best Practices

### Make Links Crawlable

Use standard HTML links with meaningful destinations so Google can discover other pages through your site's navigation and content.

Internal links should help users and search engines understand how pages relate to one another.

### Qualify Outbound Links

Use appropriate link attributes when linking to paid placements, user-submitted content, or sources you do not want to endorse.

Common options include:

- `rel="sponsored"` for advertisements and paid placements.
- `rel="ugc"` for user-generated content, such as forum posts or comments.
- `rel="nofollow"` when other applicable attributes do not fit or when you do not want to imply endorsement.

Choose the attribute that accurately describes the relationship.

### Manage Crawl Budget on Large Websites

Crawl budget is mainly a concern for very large websites or sites that publish and update substantial numbers of URLs frequently.

If Google cannot crawl all important pages as often as needed, help it prioritize by:

- Including important and recently updated canonical URLs in sitemaps.
- Improving internal linking to important pages.
- Reducing unnecessary URL variations and duplicate content.
- Preventing crawling of low-value URL spaces when appropriate.

Do not assume every small website needs crawl-budget optimization.

### Handle JavaScript Carefully

Google can process many JavaScript-based websites, but rendering and indexing may be more complicated than for straightforward HTML pages.

Make sure important content, navigation, and links are available to Google.

Test representative pages with URL Inspection and review Google's JavaScript SEO recommendations if content does not appear as expected.

### Support Paginated Content and Infinite Scroll

If an article or collection spans several pages, provide crawlable links between the pages.

For infinite-scroll layouts, ensure that individual content items are also accessible through distinct URLs or a crawlable paginated structure when appropriate.

Do not rely exclusively on scrolling interactions that a crawler may not perform.

### Prevent Crawling of Action URLs

URLs that trigger actions, such as submitting comments, adding items to a cart, or creating accounts, generally should not be exposed as crawlable navigation destinations.

Use appropriate application design, authentication, and access controls. Where appropriate, `robots.txt` can help prevent crawling of action-related URL patterns.

Do not rely on `robots.txt` as a security mechanism or as a substitute for preventing unauthorized actions.

### Other Technical Considerations

- Check which file types Google can index if your site publishes documents or media.
- Investigate unusual crawler activity if it creates a genuine server problem.
- Use HTTPS to protect communication between your site and visitors.
- Keep server responses and important URLs reliable.

## 5. Help Google Understand Your Content

Make important information available as readable text rather than embedding all essential details inside images.

Google can understand many file types, but clear text is often the most straightforward way to communicate a page's meaning.

### Use Structured Data Where Appropriate

Structured data provides machine-readable information about a page's content.

Depending on the supported content type and eligibility requirements, it may help Google understand details about products, articles, events, recipes, and other entities.

Best practices:

- Choose a structured data type that accurately describes the page.
- Ensure the markup matches the content users can see.
- Follow Google's general structured data policies.
- Validate the markup with appropriate testing tools.
- Keep structured data updated when the page changes.

Valid markup does not guarantee that Google will display a rich result.

### Structured Data Tools

If you are comfortable with HTML and coding, you can add structured data directly to your pages.

You can also use Google's supported documentation and testing tools to understand the required properties and validate implementations.

Google's former Data Highlighter tool may not be available in current Search workflows, so check the latest official documentation before relying on older instructions.

## 6. Follow Content-Specific SEO Guidelines

Different types of content may require additional optimization.

### Video

Help Google discover and understand videos by following video SEO best practices.

Ensure that important video pages are accessible, provide useful contextual information, and meet the requirements for relevant video search features.

### Images

To improve image discoverability:

- Use clear, descriptive image filenames where practical.
- Provide useful alt text.
- Place images near relevant explanatory text.
- Ensure that important images can be crawled.
- Add appropriate image metadata when useful and supported.

If you want to prevent an image from appearing in Google Images, follow Google's image-specific blocking instructions.

### Content Intended for Children

If a website or particular pages are specifically directed at children, review Google's guidance on identifying child-directed content and the relevant privacy requirements, including COPPA where applicable.

### Adult Content

If a website contains adult-only material, review Google's SafeSearch documentation and consider the applicable methods for identifying explicit content.

### News Websites

News publishers should review Google's current news and publisher guidance.

Useful practices include:

- Maintaining accurate publication and modification information.
- Using an appropriate news sitemap when it fits the site's publishing workflow.
- Following relevant spam and abuse prevention policies.
- Providing appropriate access to subscription content.
- Using paywalled content structured data when applicable.
- Managing snippets and previews with supported directives.

AMP and Web Stories are optional technologies, not universal SEO requirements. Evaluate them based on your publishing needs and the current support available.

### Other Content Types

Businesses, authors, app developers, book publishers, and academic organizations may have additional ways to provide information to Google.

Check whether Google offers a supported Search feature or another relevant Google service for your type of content.

## 7. Improve User Experience

A website should be useful and easy to navigate for its visitors. Page experience is one part of Google's broader ranking systems, but no single user-experience metric guarantees higher rankings.

### Use HTTPS

HTTPS encrypts communication between a website and its visitors.

It helps protect information in transit and prevents common forms of interception or tampering. Use a valid HTTPS configuration and redirect HTTP URLs to their secure equivalents when appropriate.

### Improve Page Speed

Slow pages can frustrate visitors, especially on mobile connections.

Use tools such as PageSpeed Insights and the Core Web Vitals report in Search Console to identify performance issues.

Potential improvements include:

- Optimizing image sizes and formats.
- Reducing unnecessary JavaScript.
- Improving server response times.
- Loading resources efficiently.
- Avoiding intrusive elements that interrupt users.

Core Web Vitals provide useful performance measurements, but passing them does not guarantee top search rankings.

### Optimize for Mobile

Google primarily uses the mobile version of a site's content for indexing.

Ensure the mobile version contains the same important content and metadata as the desktop version.

Check that:

- Text is readable without unnecessary zooming.
- Navigation works on smaller screens.
- Images and layouts adapt to different devices.
- Important content is not missing from mobile pages.
- Google can access the resources required to render the mobile experience.

## 8. Manage Your Search Appearance

Google Search supports different presentation features, depending on the type of content and the page's eligibility.

Consider these opportunities where appropriate:

- **Structured data and rich results:** Help Google interpret eligible content types.
- **Favicons:** Provide an appropriate favicon so your site's identity can appear in Search.
- **Publication dates:** Supply clear and accurate date information when relevant.
- **Title links:** Write descriptive page titles that accurately summarize the content.
- **Search snippets:** Provide useful page content and meta descriptions to help Google generate relevant previews.

Google may generate title links and snippets automatically. It does not guarantee that the exact title or description you provide will always be displayed.

You can also use supported robots directives to limit snippet length or prevent snippets from appearing, depending on your needs.

## 9. Use Google Search Console

Google Search Console provides reports and tools for monitoring how Google discovers, indexes, and displays your website.

Useful areas include:

- **Page indexing:** Review known indexing issues.
- **URL Inspection:** Investigate individual pages and test live URLs.
- **Sitemaps:** Submit and monitor sitemap processing.
- **Core Web Vitals:** Review field performance data where available.
- **Search performance:** Analyze clicks, impressions, click-through rates, and average positions.
- **Enhancements and rich results:** Review supported structured data reports when available.

Use the reports to identify problems, prioritize improvements, and measure changes over time.

Remember that reports may not include every URL or every aspect of Google's systems, and changes can take time to appear.

## 10. Website SEO Maintenance Checklist

Use this checklist during routine technical SEO reviews.

### Crawling and Indexing

- [ ] Important pages are accessible to Googlebot.
- [ ] Important images, CSS, and JavaScript resources are accessible.
- [ ] `robots.txt` rules do not block essential content unintentionally.
- [ ] `noindex` is used only on pages that should be excluded from Search.
- [ ] Canonical tags point to appropriate preferred URLs.
- [ ] XML sitemaps contain relevant canonical URLs.
- [ ] Important pages have crawlable internal links.

### International SEO and Migrations

- [ ] Language and regional versions are configured correctly.
- [ ] `hreflang` annotations are appropriate and consistent.
- [ ] Permanent URL changes use suitable redirects.
- [ ] Removed pages return appropriate HTTP status codes.
- [ ] Site migrations include redirect, canonical, and sitemap updates.

### Content and Search Appearance

- [ ] Important information is available as text.
- [ ] Structured data accurately reflects visible page content.
- [ ] Images have useful alt text.
- [ ] Titles and descriptions accurately represent their pages.
- [ ] Content-specific SEO requirements have been reviewed.

### Performance and Monitoring

- [ ] The site uses HTTPS correctly.
- [ ] Mobile pages contain the important content available on desktop.
- [ ] Performance issues are reviewed with appropriate tools.
- [ ] Search Console reports are checked regularly.
- [ ] Technical errors are investigated and corrected.

## Key Takeaway

Maintaining website SEO requires more than adding keywords. You need to ensure that Google can access your important content, understand the structure of your website, identify the right URLs, and present useful information to searchers.

**Prioritize crawlability, correct indexing signals, helpful content, mobile usability, secure connections, and regular monitoring.** Apply advanced techniques when they solve a real problem on your website rather than implementing every possible SEO tactic unnecessarily.

## Official References

- [Maintaining Your Website's SEO — Google Search Central](https://developers.google.com/search/docs/fundamentals/get-started-developers)
- [Google Search Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [How Google Search Works](https://developers.google.com/search/docs/fundamentals/how-search-works)
- [Consolidate Duplicate URLs](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)
- [Robots.txt Introduction](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
- [Sitemap Overview](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview)
- [Managing Multilingual and Multiregional Sites](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)
- [Localized Versions of Pages](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects)
- [Site Moves with URL Changes](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
- [JavaScript SEO Basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics)
- [Structured Data Introduction](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)
- [Google Images SEO Best Practices](https://developers.google.com/search/docs/appearance/google-images)
- [Video SEO Best Practices](https://developers.google.com/search/docs/appearance/video)
- [Mobile-First Indexing Best Practices](https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing)
- [Core Web Vitals](https://web.dev/articles/vitals)
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [Search Console Help](https://support.google.com/webmasters/)
