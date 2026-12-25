# Google Search Technical Requirements

## Introduction

Google has three minimum technical requirements that a web page must meet to be eligible for indexing in Google Search. These requirements help Google access a page, receive its content successfully, and process that content.

Meeting these requirements does not guarantee that Google will index or display the page in search results.

## Google Search's Three Technical Requirements

### Googlebot Can Access the Page

Googlebot is Google's web crawler, which discovers and accesses publicly available web pages.

For Google to crawl a page, the page must be accessible and must not be blocked by crawling restrictions. Pages that require users to log in or that prevent Googlebot from accessing them generally cannot be crawled normally.

**What to check:**
- Review `robots.txt` to identify rules that block important pages.
- Ensure important pages are publicly accessible when they are intended for Search.
- Use Google Search Console's Page Indexing and Crawl Stats reports to investigate access issues.
- Use the URL Inspection tool to check individual pages.

### The Page Returns a Successful HTTP Status

Google expects an eligible page to return an HTTP `200 (success)` status code. This indicates that the server successfully responded to the request.

Pages returning client or server error responses are generally not indexed as normal web pages.

**What to check:**
- Confirm that important URLs return HTTP `200`.
- Investigate broken pages and server errors.
- Use the URL Inspection tool to examine a page's status and accessibility.

### The Page Contains Indexable Content

After accessing a working page, Google evaluates whether its content can be processed for indexing.

The content must use a file format that Google Search supports and must comply with Google's spam policies.

**What to check:**
- Make sure important pages contain meaningful, accessible content.
- Check that the content uses a file format supported by Google Search.
- Review the content against Google's spam policies.
- Investigate indexing problems using Google Search Console.

## Important Difference: Crawling and Indexing

Crawling means Googlebot accesses a page to discover its content. Indexing means Google processes and may store that content in its search index.

Blocking a page with `robots.txt` prevents crawling but does not necessarily prevent its URL from appearing in search results.

If a page should not be indexed, Google's `noindex` directive may be appropriate. Google must be allowed to crawl the page to see that directive.

## Technical SEO Checklist

- [ ] Check whether Googlebot can access important pages.
- [ ] Review `robots.txt` rules.
- [ ] Confirm that important pages return HTTP `200`.
- [ ] Check that pages contain indexable content.
- [ ] Review the Page Indexing report in Search Console.
- [ ] Review the Crawl Stats report when investigating crawling issues.
- [ ] Inspect important URLs using the URL Inspection tool.
- [ ] Check whether any unwanted `noindex` directives are present.

## Key Takeaway

Technical eligibility is the first step toward appearing in Google Search. Website owners should ensure that Google can access important pages, that those pages respond successfully, and that their content can be processed. However, meeting these conditions does not guarantee indexing or ranking.

## Official References

- [Google Search Technical Requirements](https://developers.google.com/search/docs/essentials/technical)
- [Googlebot Documentation](https://developers.google.com/search/docs/crawling-indexing/googlebot)
- [Robots.txt Introduction](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
- [Google Search Console — Page Indexing Report](https://support.google.com/webmasters/answer/7440203)
- [Google Search Console — Crawl Stats Report](https://support.google.com/webmasters/answer/9679690)
- [URL Inspection Tool](https://support.google.com/webmasters/answer/9012289)
- [Google Search Spam Policies](https://developers.google.com/search/docs/essentials/spam-policies)
