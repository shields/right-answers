<!--
Copyright © 2026 Michael Shields

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Static sites

A static site is a directory of files that a build writes and Cloudflare serves.
Its tooling follows [TypeScript](typescript.md), its workflows follow
[CI](ci.md), and its pages follow [HTML](README.md#html).

## Hosting

Serve the site from an assets-only Cloudflare Worker (Workers Static Assets with
no Worker script), not from Cloudflare Pages.

Configure the Worker in `cloudflare.config.ts` and deploy it with the
[`cf`](https://developers.cloudflare.com/cf/) CLI, pinned as an exact dev
dependency and run as `./node_modules/.bin/cf`. `cf` runs on Node, so pin Node
in `.node-version` to a release inside `cf`'s `engines.node`.

```ts
import { defineConfig } from "cf/config";

export default defineConfig({
  worker: {
    name: "example-com",
    compatibilityDate: "YYYY-MM-DD",
    workersDev: false,
    previewUrls: true,
    assets: {
      htmlHandling: "drop-trailing-slash",
      notFoundHandling: "404-page",
    },
  },
});
```

Set `workersDev` and `previewUrls` explicitly. `workersDev` defaults to `true`
when the configuration names no route or domain, as here, and the `workers.dev`
address then serves a second public copy of the site that search engines can
index. `previewUrls` defaults to the value of `workersDev`, so turning that off
alone also turns previews off.

Preview URLs are on `workers.dev`, where Cloudflare adds
`X-Robots-Tag: noindex`; a custom preview domain would need Cloudflare Access to
stay out of search results. `previewUrls` also gives every uploaded version a
public `workers.dev` address, for which Cloudflare documents no such header, so
add it in [`_headers`](#headers):

```text
https://:version.:subdomain.workers.dev/*
  X-Robots-Tag: noindex
```

The site's repository owns only the Worker. The custom domain or route, DNS, the
redirects from `www` and from alias domains, and the zone settings belong to the
`cloudflare-config` repository's OpenTofu configuration, so the deploy token
needs access to one Worker and nothing else. Do not set `domains` or `triggers`
in `cloudflare.config.ts`.

## Deployment

GitHub Actions deploys `main`, and it deploys the files that the checks ran on,
not a rebuild. `cf deploy dist --dry-run` validates the build and writes
`.cloudflare/output`; the test job uploads that directory, and the deploy job
downloads it and runs `cf deploy --prebuilt`.

Provide these Make targets. `cloudflare.config.ts` has no setting for the assets
directory, so `cf` takes it as an argument.

| Target            | Command                                 | Depends on |
| ----------------- | --------------------------------------- | ---------- |
| `deploy-dry-run`  | `cf deploy dist --dry-run`, then `diff` | `build`    |
| `deploy-prebuilt` | `cf deploy --prebuilt`                  | nothing    |
| `deploy-preview`  | `cf previews deploy dist`               | `build`    |

`deploy-prebuilt` has no prerequisite: a `build` would replace the tested files,
and an install would run in the step that holds the deploy token. The deploy job
installs in an earlier step.

`cf` leaves a built file out of `.cloudflare/output` when its path matches one
of its default ignore rules, such as `/functions`, `/package.json`, or
`node_modules`, and only reports it. A check that reads `dist` would then pass a
file that is never deployed. `deploy-dry-run` therefore fails unless the assets
in `.cloudflare/output` match `dist`, apart from the `.DS_Store` files that
macOS writes and `cf` also leaves out:

```make
CF = ./node_modules/.bin/cf

deploy-dry-run: build
	$(CF) deploy dist --dry-run
	diff -r -x .DS_Store dist .cloudflare/output/v1/workers/default/assets
```

<!-- prettier-ignore -->
```yaml
jobs:
  test:
    name: Lint, test, and build
    runs-on: ubuntu-26.04
    timeout-minutes: 15
    steps:
      # Checkout, setup-node, and setup-bun as in the deploy job.
      - run: make install
        env:
          GH_TOKEN: ${{ github.token }}
      - run: make lint test deploy-dry-run
      - uses: actions/upload-artifact@vX.Y.Z
        if: github.ref == 'refs/heads/main'
        with:
          name: cloudflare-output
          path: .cloudflare/output
          include-hidden-files: true
          if-no-files-found: error

  deploy:
    name: Deploy
    needs: test
    if: github.ref == 'refs/heads/main'
    environment:
      name: production
      url: https://example.com
    runs-on: ubuntu-26.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@vX.Y.Z
        with:
          persist-credentials: false
      - uses: actions/setup-node@vX.Y.Z
        with:
          node-version-file: .node-version
          package-manager-cache: false
      - uses: oven-sh/setup-bun@vX.Y.Z
        with:
          bun-version-file: package.json
          no-cache: true
      - run: make bun-install
      - uses: actions/download-artifact@vX.Y.Z
        with:
          name: cloudflare-output
          path: .cloudflare/output
      - run: make deploy-prebuilt
        env:
          CLOUDFLARE_ACCOUNT_ID: ${{ vars.CLOUDFLARE_ACCOUNT_ID }}
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

Run every check that reads the built files in the job that uploads them. A check
in another job downloads the artifact; a second build there tests files that are
never deployed.

`CLOUDFLARE_API_TOKEN` is a secret of the `production` environment: an
account-owned token whose scope is this Worker alone, with the Editor role. Such
a token cannot exist before the Worker does, so make the first deploy by hand
with `make deploy-dry-run deploy-prebuilt`. Restrict the environment's
deployment branches to `main`; otherwise a workflow pushed to any branch can
name the environment and read the token. The test job runs dependency code and
holds no deploy credential. `CLOUDFLARE_ACCOUNT_ID` is a repository variable.

Do not connect the repository to Cloudflare Workers Builds, which deploys a push
to `main` without waiting for the checks. Deploy a branch preview by hand with
`make deploy-preview`.

## URLs

Addresses carry no trailing slash and no `.html`: `/support`, not `/support/`.
`htmlHandling: "drop-trailing-slash"` serves both `support.html` and
`support/index.html` at `/support` and answers every other form with a 307. Give
the generator the same rule (in Astro, `trailingSlash: "never"` with
`build.format: "file"`), and write internal links, canonical links, and sitemap
entries in the served form, so that none of them goes through a redirect. Hugo
writes the slash form in its sitemap, in `.Permalink`, and in the links it
renders from Markdown; override each.

Ship a `404.html`. With `notFoundHandling: "404-page"` and no such file, a
missing path gets a 404 with an empty body.

A site that should stay out of search sends `X-Robots-Tag: noindex, nofollow` on
`/*` and still allows crawling in `robots.txt`. A crawler that `Disallow` keeps
out never reads the `noindex`, and a search engine can still list the bare
address.

## Headers

The zone, not the site, sends `Strict-Transport-Security`,
`X-Content-Type-Options`, `X-Frame-Options`, and `Referrer-Policy`, on every
response including redirects and 404s. `zones-settings.tf` in
`cloudflare-config` holds their values, and its rule for the last two replaces
whatever the site sends. Do not repeat the four in `_headers`: a different value
there never reaches a visitor. To change one, change it for every zone there.
The same file sends every 404 with `Cache-Control: no-store`, whatever
`_headers` set.

The site's `_headers` sets `Cache-Control`, `Content-Security-Policy`,
`X-Robots-Tag`, and any `Content-Type` correction.

### How `_headers` rules apply

- A rule applies by request path to every response the asset handler produces,
  including a 404 and a redirect. A rule on `/_astro/*` therefore also marks the
  404 for a path under `/_astro/` that matches no file.
- Every matching rule applies, and a header that two of them set is sent with
  both values joined by a comma. To replace a value, detach it first with
  `! Cache-Control`; the space after `!` is required.
- Rules run in byte order of their patterns, not file order, and a detach
  removes only what a pattern that sorts earlier set. `*` sorts before letters,
  digits, `-`, `.`, and `_`, so `/*` runs first, and a directory's wildcard runs
  before the files in it.

### Caching

```text
/*
  Cache-Control: public, max-age=600

/_astro/*
  ! Cache-Control
  Cache-Control: public, max-age=31536000, immutable
```

Cache HTML and other unfingerprinted files for 10 minutes: a repeat visit needs
no request, and a deploy reaches every visitor within that time. Files whose
names carry a hash of their contents are immutable, by one rule on their
directory.

That rule also matches a path under the directory that names no file, such as a
file of an earlier version that a cached page still asks for. The zone's
`no-store` on every 404 keeps a browser from holding that answer for a year. It
does not apply to a `workers.dev` preview or to the local runtime, where such a
404 is still marked immutable.

Do not send `no-transform`: Cloudflare serves a response that carries it
uncompressed. What it guards against is a zone feature that rewrites pages, such
as email obfuscation; turn that off for the zone in `cloudflare-config` instead.

### Content security policy

Every page has a policy that starts from `default-src 'none'` and allows only
what the site uses, with `base-uri 'none'`, `form-action 'none'`, and
`frame-ancestors 'none'`. Allow inline scripts and style sheets by hash, which
the build computes; do not use `'unsafe-inline'`.

Send the policy as a header when the build writes `_headers`. Astro's
`security.csp` emits it as a `<meta>` element instead, with hashes for
`script-src` and `style-src` only: list the other directives in
`security.csp.directives`, and send `frame-ancestors 'none'` as a
`Content-Security-Policy` header in `_headers`, because browsers ignore that
directive in a `<meta>` policy.

Cloudflare skips a `_headers` line longer than 2,000 characters, and neither
`cf deploy --dry-run` nor the local runtime rejects it. A policy that lists a
hash for every page can pass that length, and the pages then have no policy, so
fail the build on a longer line.

A hash allows an inline event handler or a `style` attribute only with
`'unsafe-hashes'`, so pages have neither, including in generated markup such as
SVG figures and aligned Markdown table cells. Set a style from script through
the CSSOM (`style.setProperty`). Have the syntax highlighter emit classes: in
Hugo, `markup.highlight.noClasses = false`; in Astro,
`markdown.syntaxHighlight: "prism"`, because the default Shiki writes `style`
attributes. MathJax's SVG output sets `vertical-align` in a `style` attribute;
have the build move it into a class.

## Assets

- **No third-party requests.** Fonts, scripts, style sheets, and images come
  from the site's own origin, and the policy above enforces it. That excludes
  Cloudflare Web Analytics, whose beacon is a script from another origin. The
  site sets no cookies and stores nothing in the browser.
- **Style sheets are inlined** into each page, so that painting starts with the
  HTML: in Astro, `build.inlineStylesheets: "always"`.
- **Pages work without JavaScript**, and use no UI framework. Prefer native
  controls (`<details>`, radio inputs with `:has(:checked)`) to script.
- **Prefer system fonts.** A site that needs a typeface hosts WOFF2 files only:
  static instances with TrueType (`glyf`) outlines, the only kind that
  [Lockdown Mode](README.md#lockdown-mode) draws as designed. Subset the files,
  and fail the build on a character the subset lacks, so that new text cannot
  fall back to another font unnoticed.

  Subset, instance, or convert the outlines of a font yourself only if its
  license reserves no font name. Under the SIL Open Font License each of these
  makes a modified version, which may not use a Reserved Font Name without
  written permission. A reserved name appears in the copyright statements at the
  top of the license: IBM Plex reserves "Plex", and Inter reserves none. Read
  them in the author's own release, because a repackager's copy of the license
  can lack the name. For a font with a reserved name, serve the subset files
  that its author publishes, unmodified and with the author's `unicode-range`
  values, not the subsets that Fontsource or Google Fonts makes. If the author
  publishes no subsets, serve the author's complete files, compressed to WOFF2
  with no other change to the font data. If the author has no static TrueType
  files, choose another font.

- **Raster images in pages are WebP**, never AVIF or JPEG XL, which
  [Lockdown Mode](README.md#lockdown-mode) does not show and for which no
  fallback works. Icons and social cards may be PNG.
- **Derived assets are committed**: font subsets, diagrams, social cards, icons,
  and screenshot crops. A make target regenerates each from its committed
  source, and CI regenerates and compares those that pinned tools build
  reproducibly. The site build and the deploy then need none of the tools that
  make them.

## Checks

Targets that read the built files depend on `build`.

A site with more than one page tests routing and headers by serving the build
with [Miniflare](https://developers.cloudflare.com/workers/testing/miniflare/),
the local Workers runtime, because `_headers`, `_redirects`, and HTML handling
exist nowhere else: a file server and the generator's dev server show none of
them, and `cf dev` cannot serve an assets-only directory. Take Miniflare's
`htmlHandling` and `notFoundHandling` from `cloudflare.config.ts`, so that the
tests check what is deployed. Assert at least:

- the status and `Location` of the slash, no-slash, and `.html` forms of a page;
- the 404 page's status and body;
- `Cache-Control` on a page, and on a fingerprinted file whose address is read
  from a built page;
- `Content-Security-Policy` on a page, when `_headers` sends the policy;
- `noindex` in `X-Robots-Tag` for a `<version>.<subdomain>.workers.dev` host,
  and no `X-Robots-Tag` for the site's own host unless the site should stay out
  of search;
- that `/_headers` and `/_redirects` answer 404.

In a test that Bun runs, do not call Miniflare's `dispatchFetch`. It reaches the
local server through undici's `dispatcher` option, which Bun ignores, so the
request goes to the host in the URL, and a test that names the site checks
production. Call `fetch` on the address that `await miniflare.ready` returns,
with `redirect: "manual"` and a `Host` header that names the host under test. A
rule in `_headers` that names a host matches the `Host` header.

A link check fails on an internal link that would not answer 200, which includes
the slash and `.html` forms.
