# Control How Google Uses Website Content for Generative AI

## Overview

Google provides website owners with several controls for managing how their content is used across Google Search and other Google products that include generative AI.

When a website allows Googlebot to access its pages, that content may be eligible for traditional Google Search, AI-powered Search features, and certain non-Search products, subject to the applicable controls.

Website owners can use different settings to manage AI model training, the use of website content to support AI-generated answers, search previews, and whether pages can appear in Search.

**Important:** Allowing Googlebot to crawl a page does not guarantee that Google will index it or use it in Search or generative AI experiences.

## Understand the Two Main Uses of Website Content

Google describes two important ways that web content can support generative AI.

### AI Model Training

Training happens before a model is deployed. During this process, models learn general language patterns, reasoning capabilities, and information about the world.

Website content may contribute to the training of Google's foundation models, which power products such as the Gemini app and generative AI features.

### Grounding

Grounding happens when an already-trained AI model retrieves relevant information, such as current information from Google's Search index, to help answer a user's question.

This approach is also known as retrieval-augmented generation (RAG).

Grounding can help AI experiences provide more relevant information and links to supporting webpages. These links may help users discover a website and potentially visit it.

Training and grounding are separate processes. A setting that limits one does not necessarily control the other.

## Available Controls

Google provides several controls that website owners can use independently or in combination.

### A. Search Generative AI Control

This setting manages whether website content and links can be used in generative AI features within Google Search and Discover, including AI Overviews and AI Mode.

- **Where to configure it:** Google Search Console settings.
- **What it controls:** Use of content for grounding or display in covered Search and Discover AI experiences.
- **What it does not control:** AI model training.
- **Ranking impact:** This setting is not used as a ranking or inclusion signal for other parts of Google Search.

Use this control when you want to manage whether your site's content or links appear in Google's covered Search generative AI experiences.

### B. `Google-Extended`

`Google-Extended` is a control token that website owners can use in their `robots.txt` file.

It manages how content may be used to train and ground certain commercially available Google generative AI products and services, according to Google's documentation.

- **Where to configure it:** `robots.txt`.
- **What it controls:** Certain non-Search generative AI training and grounding uses.
- **What it does not control:** Whether your site is included in Google Search.
- **Ranking impact:** Its status is not a Search ranking signal.

Blocking `Google-Extended` does not, by itself, remove your pages from Google Search or prevent them from appearing in AI Overviews and AI Mode.

### C. `GoogleOther`

`GoogleOther` is a general-purpose Google crawler used for certain non-Search tasks, including some research and development activities.

Website owners can manage its access through `robots.txt`.

- **Where to configure it:** `robots.txt`.
- **What it controls:** Access by this crawler for the uses described in Google's crawler documentation.
- **What it does not control:** Google's normal Search crawling through other relevant crawlers.

Blocking `GoogleOther` is not the same as blocking Googlebot.

### D. Robots Meta Tags and HTTP Headers

Website owners can use robots directives to manage how page content is presented in Search and whether certain content can be used directly for covered AI features.

Common options include:

- **`nosnippet`:** Prevents Google from showing a text snippet or video preview in Search results and restricts the page's content from being used as a direct input for AI Overviews and AI Mode.
- **`max-snippet`:** Limits the length of text snippets Google may show and can limit direct use of content as input for AI Overviews and AI Mode.
- **`data-nosnippet`:** Excludes designated portions of a page's text from snippets and the applicable direct-input uses.
- **`X-Robots-Tag`:** An HTTP response header that can carry supported robots directives, including for non-HTML resources.

These controls have different scopes. Choose the directive that matches the content you want to restrict.

### E. `noindex`

The `noindex` directive tells Google not to index a page.

If Google processes the directive, the page will not appear in Google Search results, including its generative AI Search experiences.

- **Where to configure it:** HTML robots meta tag or `X-Robots-Tag` HTTP header.
- **What it controls:** Search indexing and eligibility to appear in Search results.
- **Important:** Google must be able to crawl the page to discover and process the `noindex` directive. Do not block crawling in `robots.txt` if Google needs to read the directive.

Use `noindex` when a page should not appear in Google Search, rather than simply limiting its snippet.

## Choose Controls Based on Your Goal

The right configuration depends on how you want your content to be used.

| Goal | Recommended approach |
|---|---|
| Allow Google Search, Search AI features, model training, and applicable grounding uses | Keep the site accessible to Googlebot, do not opt out through the Search generative AI control, and do not disallow `Google-Extended`. |
| Remain in regular Search and allow model training, but opt out of Search generative AI features | Use the Search generative AI control in Search Console to exclude your site's content and links from covered Search AI features. Do not disallow `Google-Extended` if you want to retain the applicable training and grounding uses it controls. |
| Remain in Search, including AI Overviews and AI Mode, but restrict applicable non-Search AI training and grounding | Disallow `Google-Extended` in `robots.txt`. |
| Remain in regular Search but opt out of Search AI features and applicable non-Search AI uses | Combine the Search generative AI control with a `Google-Extended` restriction. |
| Limit the length of snippets | Use `max-snippet` with an appropriate value. |
| Exclude a specific passage from snippets and applicable direct AI input | Mark that passage with `data-nosnippet`. |
| Prevent snippets and applicable direct AI input for a page | Use `nosnippet`. |
| Keep a page out of Google Search completely | Use `noindex` and allow Google to crawl the page so it can process the directive. |
| Make eligible paywalled content accessible to Google while controlling what is previewed | Follow Google's paywalled content structured data guidance and configure snippet controls appropriately. |

**Note:** Controls are not interchangeable. For example, `Google-Extended` does not replace the Search generative AI control, and `noindex` is much broader than a snippet restriction.

## How These Controls Work Together

Think of the controls as managing different parts of the process:

1. **Crawling:** Can a relevant Google crawler access the page?
2. **Indexing:** Can the page be included in Google Search?
3. **Search AI usage:** Can the content or links be used in covered Search generative AI experiences?
4. **Non-Search AI usage:** Can content be used for applicable training or grounding in other Google AI products?
5. **Previews:** How much text or which passages can Google display or use as direct input for covered AI features?

A restriction at one stage does not automatically disable every other use. Always verify which crawler, product, and activity each directive affects.

## Paywalled Content

Publishers with subscription-based or paywalled content may want Google to understand that a page contains restricted material while still allowing eligible content to be discovered.

Google provides guidance on structured data for paywalled content. This can be combined with snippet directives to manage which text may appear in previews or be used as direct input for covered AI Search features.

Follow the current documentation carefully to ensure that the implementation accurately represents the page and complies with Google's policies.

## Practical Implementation Checklist

Before changing your site's AI content controls:

- [ ] Decide whether you want your content to appear in regular Google Search.
- [ ] Decide whether you want your content or links used in Search AI features.
- [ ] Decide whether you want to restrict applicable AI training or grounding in non-Search products.
- [ ] Review the purpose and scope of `Google-Extended` and `GoogleOther`.
- [ ] Check existing `robots.txt` rules before adding new crawler restrictions.
- [ ] Choose the correct robots meta tag or HTTP header for snippet restrictions.
- [ ] Use `data-nosnippet` when only specific passages should be excluded.
- [ ] Use `noindex` only when a page should not appear in Search.
- [ ] Test the implementation and confirm that Google can access the directives.
- [ ] Recheck Google's documentation periodically for changes.

## Key Takeaway

Google offers separate controls for Search generative AI features, certain non-Search AI uses, and the appearance of content in Search results.

**Choose a control based on the specific use you want to allow or restrict.** Blocking a crawler, restricting a snippet, opting out of Search AI features, and preventing indexing are different actions with different consequences.

## Official References

- [Control How Your Content Is Used for Generative AI at Google](https://developers.google.com/search/docs/fundamentals/gen-ai-controls)
- [Search Generative AI Control — Search Console Help](https://support.google.com/webmasters/answer/16908024)
- [`Google-Extended` Documentation](https://developers.google.com/crawling/docs/google-extended)
- [Google's Common Crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers)
- [Robots Meta Tags and Attributes](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag)
- [Block Search Indexing with `noindex`](https://developers.google.com/search/docs/crawling-indexing/block-indexing)
- [How Google Search Works](https://developers.google.com/search/docs/fundamentals/how-search-works)
- [Paywalled Content Structured Data](https://developers.google.com/search/docs/appearance/structured-data/paywalled-content)
