# System plugin: agentready

### History
- 2026-12-01: `link_mcp_server_card` also links when plg_system_publicmcp is enabled (`hasMcpServerCard()`), not only when the file exists (issue #000)
- 2026-11-07: page created with the first version: Markdown for Agents merged with the agent discovery Link headers of the gehandicaptenvalkenswaard.nl plugin (issue #1)
- 2026-11-07: `tidy()` leaves one space after the `#` of a heading (issue #1)
- 2026-11-07: closer to Cloudflare: `MarkdownHeaders` (strip list, 6 MiB limit, site `Content-Signal` wins), site header/footer landmarks removed (issue #3)
- 2026-11-07: `link_ai_catalog`: the ARD manifest `.well-known/ai-catalog.json` (`AgentReady::AI_CATALOG`) as `rel="ai-catalog"` in the Link header and as `<link>` in the head (`onBeforeCompileHead`), when the file exists (issue #000)
- 2026-11-07: `link_mcp_server_card`: the MCP Server Card `.well-known/mcp/server-card.json` (`AgentReady::MCP_SERVER_CARD`) as `rel="describedby"` in the `Link` header, only when the file exists
- 2026-11-24: `mayConvert()` moved to `Negotiation\ConversionPolicy`; the Markdown alternate in the `Link` header now also needs `mayConvert()`, so noindex pages and logged-in users get no alternate they cannot fetch (issue #17)
- 2026-11-25: shop-page fixes from the Magento port: no indentation outside lists (no accidental code blocks), empty links get their `aria-label`/`title` or go, empty list items go, skip links and labels of removed controls go, link text trimmed (issue #000)
- 2026-12-01: `PageExtractor::prepare()` before `loadHTML`: `</` in script/style escaped, Alpine `@`-attributes become `x-on:`; `tidy()` moves a list continuation 4+ spaces past its item's content back to that content (port of Magento v26.49.1, issue #26)
- 2026-11-27: frontmatter has `url` (canonical, else `og:url`, made absolute) and `lang` (`<html lang>`), port of the Magento module (issue #21)

Last updated: 2026-12-01
Verified against: 25bffc2
Covers:
- Src/plugins/system/agentready/

## Purpose

A Joomla system plugin (group `system`, element `agentready`, namespace `HKweb\Plugin\System\AgentReady`) that makes a site readable for AI agents:

1. **Markdown for Agents**: a request with `Accept: text/markdown` gets a Markdown version of the page, in the layout of Cloudflare's Markdown for Agents (frontmatter, body, JSON-LD).
2. **Link headers** (RFC 8288) on HTML pages to `llms.txt`, the agent skills index, the ARD manifest (`ai-catalog.json`, also as `<link>` in the head), the sitemap and the Markdown alternate.

Design and reasoning: `docs/superpowers/specs/2026-11-07-agent-ready-design.md`.

## Files

| File | Role |
|---|---|
| `agentready.xml` | Manifest: `<files>` services, src, vendor, language (no `<languages>` block: language files stay in the plugin folder); settings in three fieldsets |
| `services/provider.php` | DI: creates `AgentReady` with the dispatcher and the plugin row, sets the application |
| `src/Extension/AgentReady.php` | The only class that touches Joomla: events, conditions, settings, headers |
| `src/Negotiation/AcceptHeader.php` | `prefersMarkdown(?string): bool` |
| `src/Negotiation/ConversionPolicy.php` | `allows(bool, bool, bool, string, list<string>): bool`, `isNoindex(string): bool` |
| `src/Html/Selector.php` | CSS subset → XPath: `toXPaths(string): list<string>` (list order), `toXPath(string): ?string` (union) |
| `src/Html/PageExtractor.php` | `extract(html, contentSelectors, removeSelectors, pageUrl): ?ExtractedPage` |
| `src/Html/ExtractedPage.php` | readonly: `meta` (title/description/image, only non-empty), `contentHtml`, `jsonLd` |
| `src/Html/UrlResolver.php` | `resolve(base, reference)`: RFC 3986 relative resolution |
| `src/Markdown/MarkdownRenderer.php` | `render(page, frontmatter, jsonLd)`, `tidy(markdown)`, `estimateTokens(markdown)` |
| `src/Http/VaryHeader.php` | `merge(existing, add = 'Accept')` |
| `src/Http/LinkHeader.php` | `link(uri, rel, type)`, `merge(existing, links)` |
| `src/Http/MarkdownHeaders.php` | `STRIP` (headers removed), `MAX_HTML_BYTES` (6 MiB), `fits(html)`, `contentSignal(existing, setting): ?string` |
| `composer.json`, `composer.lock`, `vendor/` | Bundled `league/html-to-markdown` 5.2 (MIT), platform PHP 8.3.0, classmap-authoritative; committed |

## Events

| Event | Priority | What |
|---|---|---|
| `onAfterRoute` | `HIGH` (before `plg_system_cache` serves a cached page) | Front end, Joomla gzip on, Markdown on, format html: switches Joomla's gzip off when `vary_html` is on or the request asks for Markdown. Reason: Joomla's `compress()` adds `Vary: Accept-Encoding` as a second value and `sendHeaders()` sends every value with `header(…, replace: true)`, so only the last value per name reaches the client. |
| `onPageCacheGetKey` | normal | Front end, Markdown on, request prefers Markdown: adds `agentready:markdown` to the page cache key. The HTML key is unchanged. `plg_system_cache` stores headers too, so a cache hit has the right `Content-Type`. |
| `onAfterRender` | `MIN` (after every plugin that changes the body) | See below. |
| `onBeforeCompileHead` | normal | Front end, HTML document, `aiCatalogEnabled()` (`link_headers`, `link_ai_catalog`, `JPATH_ROOT/.well-known/ai-catalog.json` exists): `addHeadLink()` of `{root path}/.well-known/ai-catalog.json`, `rel="ai-catalog"`, `type="application/json"`. Not limited to status 200, unlike the Link header. |

### onAfterRender

Stops unless: front end, `GET` or `HEAD`, document type `html`, status 200 (no `Status` header other than 200, response status 200).

With Markdown on (`markdown`):
1. If `AcceptHeader::prefersMarkdown()` and `mayConvert()` (`ConversionPolicy::allows()`: guest when `skip_logged_in`; no `noindex`/`none` in the robots meta or `X-Robots-Tag` when `skip_noindex`) and `convert()` succeeds: done, no Link headers.
2. Else, with `vary_html`: `Vary` gets `Accept` merged in (and Joomla gzip off).

With `link_headers`: `addLinks()`.

### convert()

Stops (HTML) when the body is larger than `MarkdownHeaders::MAX_HTML_BYTES`. Loads `vendor/autoload.php` lazily, runs `PageExtractor::extract()` on the body with `content_selector` (empty falls back to the default), `remove_selectors` and the current URL, then `MarkdownRenderer::render()` with `frontmatter` and `jsonld`. A `Throwable` is logged (`Log::WARNING`, category `agentready`) and leaves the HTML. An empty result leaves the HTML.

On success: body = Markdown; `mimeType` `text/markdown`, `charSet` utf-8; headers `Content-Type: text/markdown; charset=utf-8`, `x-markdown-tokens`, `Vary` with `Accept`, `Content-Signal` from `content_signal` unless the response already has one (`MarkdownHeaders::contentSignal`, no default); every `MarkdownHeaders::STRIP` header removed from the response; `modifiedDate` cleared so `respond()` adds no `Last-Modified` to a cacheable page (an uncachable page still gets Joomla's response-time `Last-Modified`, set after the plugin runs).

Deliberate differences from Cloudflare: `<title>` fallback for the frontmatter title, `x-markdown-tokens`, no default `Content-Signal`.

### addLinks()

One `Link` header (`setHeader(…, true)`), merged with existing `Link` values by `LinkHeader::merge()` (same URI + rel once):
- `<{root}llms.txt>; rel="describedby"; type="text/markdown"`: `link_llms` and `JPATH_ROOT/llms.txt` exists;
- `<{root}.well-known/agent-skills/index.json>; rel="describedby"; type="application/json"`: `link_agent_skills` and the file exists;
- `<{root}.well-known/ai-catalog.json>; rel="ai-catalog"; type="application/json"`: `aiCatalogEnabled()`;
- `<{root}.well-known/mcp/server-card.json>; rel="describedby"; type="application/json"`: `link_mcp_server_card` and the card exists: the file in the site root (a static file: the CloudPanel vhost serves `/.well-known/` without PHP) or `PluginHelper::isEnabled('system', 'publicmcp')` (`hasMcpServerCard()`; that plugin answers the URL from Joomla, so the webserver must pass `/.well-known/mcp/` to index.php, e.g. nginx `location ^~ /.well-known/mcp/ { try_files $uri /index.php?$args; }`; verify the card URL returns 200 before leaving `link_mcp_server_card` on; README documents this);
- `<{sitemap}>; rel="sitemap"; type="application/xml"`: `sitemap_url` set (relative → `Uri::root()` before it);
- `<{page URL}>; rel="alternate"; type="text/markdown"`: Markdown on, `link_markdown` and `mayConvert()` (the same rule as the conversion, so the header never promises Markdown the page does not deliver).

## Negotiation

`AcceptHeader::prefersMarkdown()`: parses ranges and `q` (invalid q = 0, a repeated range keeps its highest q). Markdown when `text/markdown` is listed with q > 0 and q ≥ the q of `text/html`, else `text/*`, else `*/*` (0 when none). Wildcards never ask for Markdown; ties go to Markdown.

## Extraction

`PageExtractor::extract()` parses with `DOMDocument::loadHTML` (UTF-8 via the `<?xml encoding>` prefix, libxml errors suppressed) after `prepare()`: libxml parses HTML4, so `</` inside `<script>`/`<style>` becomes `<\/` (else a `</div>` in a JS string ends the script and code leaks into the text; JSON-LD stays valid) and an attribute name starting with `@` (Alpine.js) becomes `x-on:` (else libxml ends the tag at the `>` of `() =>`); only attribute names change, not values or script contents. Then:
- **meta**: title = `meta[name=title]` → `og:title` → `<title>`; description = `meta[name=description]` → `og:description`; url = `link[rel=canonical]` → `og:url`, resolved against the base URL; lang = `<html lang>`; image = `og:image`; whitespace collapsed. Frontmatter order: title, description, url, lang, image.
- **JSON-LD**: every `script[type=application/ld+json]` in the document (case-insensitive type), trimmed.
- **content**: the first match of the content selectors in list order (not document order); null when none matches.
- **removeNodes**: comments, the site landmarks (`SITE_LANDMARKS`: `header`/`footer` without an `article`, `aside`, `main`, `nav` or `section` ancestor, and `[role=banner]`/`[role=contentinfo]`, as the HTML spec defines banner and contentinfo), every match of the remove selectors inside the content, and each `label` whose control (its `for` target, or the control it wraps) is removed (`orphanedLabels()`).
- **tidy**: removes `img[alt=""]`; removes skip links (`isSkipLink()`: a `#…` link with class token `sr-only`, `visually-hidden`, `screen-reader-text` or one with a `skip` part); unwraps other links to `#…` and `javascript:`; a link with no text and no `img` left gets its `aria-label`, else `title` (then removed), as text, or is removed without one; empty `li` (no text, no `img`) and `ul`/`ol` without `li` are removed; a link around block elements (clickable card) becomes a link around its texts joined with spaces; whitespace at the start and end of a link's text moves outside the link (`trimLinkText()`); two sibling elements with nothing between them get a space text node (name and job title in separate spans), unless one already has whitespace at that side.
- **absolutize**: `href` and `src` resolved against `<base href>` (itself resolved) or the page URL.

`Selector` supports `tag`, `*`, `#id`, `.class` (whole word), `[attr]`, `[attr=value]` (bare or quoted), compounds, descendant and `>` combinators, comma lists; a part with other syntax is skipped.

## Rendering

`MarkdownRenderer::render()`: league `HtmlConverter` with `header_style` atx, `strip_tags`, `remove_nodes` script/style/noscript/template, `strip_placeholder_links`, `hard_break` false (a `<br>` becomes two spaces + newline), `list_item_style` `-`, plus `TableConverter`. Then `tidy()` outside fenced code: whitespace-only lines emptied, links without text (`[ ](url)`, not `![](src)`) removed with one surrounding space, leading whitespace removed outside lists (a list item and the indented lines after it keep theirs when it is four spaces or a tab: nesting and continuation; a continued line four or more spaces past its item's content column moves back to that column, else it would be a code block inside the item), extra spaces after a heading's `#` and trailing spaces removed (two trailing spaces after text kept), runs of blank lines collapsed, HTML entities decoded except `&lt;`/`&gt;`. Empty body → `''`.

Layout: `---` frontmatter with JSON-encoded values (valid YAML), body, then ```` ```json ```` with each JSON-LD block on its own line; parts separated by a blank line, one trailing newline. `estimateTokens()` = ceil(characters / 4).

## Settings

| Fieldset | Name | Default |
|---|---|---|
| basic (Markdown) | `markdown`, `content_selector`, `remove_selectors`, `frontmatter`, `jsonld` | 1, `main, [role=main], article, body`, `AgentReady::DEFAULT_REMOVE_SELECTORS`, 1, 1 |
| links | `link_headers`, `link_llms`, `link_agent_skills`, `link_ai_catalog`, `link_mcp_server_card`, `sitemap_url`, `link_markdown` | 1, 1, 1, 1, 1, '', 1 |
| advanced | `skip_logged_in`, `skip_noindex`, `vary_html`, `content_signal` | 1, 1, 1, '' |

The defaults of `content_selector` and `remove_selectors` exist twice (manifest and class constants); `PluginContractTest` keeps them equal.

## Tests

`tests/unit/`: `AcceptHeaderTest`, `SelectorTest`, `UrlResolverTest`, `PageExtractorTest`, `MarkdownRendererTest`, `VaryHeaderTest`, `LinkHeaderTest`, `MarkdownHeadersTest`, `ConversionPolicyTest` (noindex in meta or `X-Robots-Tag`, logged-in users, settings off), `ConversionCasesTest` (end-to-end cases from gehandicaptenvalkenswaard.nl and momentsuntil.com) and `PluginContractTest` (manifest ↔ class settings ↔ en-GB/nl-NL strings, subscribed events, package version, the alternate link depends on `mayConvert()`). `AgentReady` itself has no unit test (it needs Joomla); test it on a DDEV site (`docs/Ontwikkelworkflow.md`).

## See also

- [pkg_agentready](pkg_agentready.md)
