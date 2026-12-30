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

Set `workersDev` and `previewUrls` explicitly. With no route or domain in the
file, `workersDev` defaults to `true`, which publishes a second, indexable copy
of the site on `workers.dev`, and `previewUrls` defaults to the value of
`workersDev`.

Cloudflare sends `X-Robots-Tag: noindex` with Preview URLs on `workers.dev`; a
custom preview domain would need Cloudflare Access to stay out of search.
`previewUrls` also gives every uploaded version a public `workers.dev` address
for which Cloudflare documents no such header, so add it in
[`_headers`](#headers):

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
not a rebuild: `cf deploy dist --dry-run` writes them to `.cloudflare/output`,
and `cf deploy --prebuilt` deploys that directory.

Provide these Make targets. `cloudflare.config.ts` has no setting for the assets
directory, so `cf` takes it as an argument.

```make
CF = ./node_modules/.bin/cf

deploy-dry-run: build
	$(CF) deploy dist --dry-run
	diff -r -x .DS_Store dist .cloudflare/output/v1/workers/default/assets

deploy-prebuilt:
	$(CF) deploy --prebuilt

deploy-preview: build
	$(CF) previews deploy dist
```

`deploy-prebuilt` has no prerequisite: a `build` would replace the tested files,
and an install would run in the step that holds the deploy token. The deploy job
installs in an earlier step.

`cf` leaves a built file out of `.cloudflare/output` when its path matches one
of its default ignore rules, such as `/functions`, `/package.json`, or
`node_modules`, and only reports it, so a check that reads `dist` would pass a
file that is never deployed. The `diff` catches this; it excludes the
`.DS_Store` files that macOS writes and `cf` also leaves out.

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

Ship a `404.html`; without one, a missing path gets an empty 404.

A site that should stay out of search sends `X-Robots-Tag: noindex, nofollow` on
`/*` and still allows crawling in `robots.txt`. A crawler that `Disallow` keeps
out never reads the `noindex`, and a search engine can still list the bare
address.

## Headers

The zone, not the site, sends `Strict-Transport-Security`,
`X-Content-Type-Options`, `X-Frame-Options`, and `Referrer-Policy` on every
response, so leave them out of `_headers`: a different value there never reaches
a visitor. `zones-settings.tf` in `cloudflare-config` holds the values; to
change one, change it there for every zone. The same file sends every 404 with
`Cache-Control: no-store`, whatever `_headers` set.

The site's `_headers` sets `Cache-Control`, `Content-Security-Policy`,
`X-Robots-Tag`, and any `Content-Type` correction.

### How `_headers` rules apply

- A rule applies by request path to every response the asset handler produces,
  including a 404 and a redirect.
- Every matching rule applies, and a header that two of them set is sent with
  both values joined by a comma. To replace a value, detach it first with
  `! Cache-Control`.
- Rules run in byte order of their patterns, not file order, and a detach
  removes only what a pattern that sorts earlier set; `/*` runs first, and a
  directory's wildcard before the files in it.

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

That rule also marks a missing path there immutable, such as an earlier
version's file that a cached page still asks for. The zone's `no-store` on every
404 keeps a browser from holding that answer for a year, but `workers.dev`
previews and the local runtime lack it.

Do not send `no-transform`, which makes Cloudflare serve the response
uncompressed. To stop a zone feature such as email obfuscation from rewriting
pages, turn it off in `cloudflare-config`.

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
  static instances with TrueType (`glyf`) outlines (see
  [Lockdown Mode](README.md#lockdown-mode)). Subset the files, and fail the
  build on a character the subset lacks, so that new text cannot fall back to
  another font unnoticed.

  Subset, instance, or convert a font's outlines yourself only if its license
  reserves no font name: under the SIL Open Font License each makes a modified
  version, which may not use a Reserved Font Name without written permission.
  Check the copyright statements at the top of the license in the author's own
  release (IBM Plex reserves "Plex", Inter none), because a repackager's copy
  can lack the name. For a reserved name, serve the author's own subset files,
  unmodified and with their `unicode-range` values, not those of Fontsource or
  Google Fonts. If the author publishes no subsets, serve the author's complete
  files, compressed to WOFF2 with no other change to the font data. If the
  author has no static TrueType files, choose another font.

- **Raster images in pages are WebP** ([Lockdown Mode](README.md#lockdown-mode)
  rules out AVIF and JPEG XL). Icons and social cards may be PNG.
- **Derived assets are committed**: font subsets, diagrams, social cards, icons,
  and screenshot crops. A make target regenerates each from its committed
  source, and CI regenerates and compares those that pinned tools build
  reproducibly. The site build and the deploy then need none of the tools that
  make them.

## Checks

A site with more than one page tests routing and headers by serving the build
with [Miniflare](https://developers.cloudflare.com/workers/testing/miniflare/),
the local Workers runtime, because a file server and the generator's dev server
apply none of `_headers`, `_redirects`, or HTML handling, and `cf dev` cannot
serve an assets-only directory. Take Miniflare's `htmlHandling` and
`notFoundHandling` from `cloudflare.config.ts`, so that the tests check what is
deployed. Assert at least:

- the status and `Location` of the slash, no-slash, and `.html` forms of a page;
- the 404 page's status and body;
- `Cache-Control` on a page, and on a fingerprinted file whose address is read
  from a built page;
- `Content-Security-Policy` on a page, when `_headers` sends the policy;
- `noindex` in `X-Robots-Tag` for a `<version>.<subdomain>.workers.dev` host,
  and no `X-Robots-Tag` for the site's own host unless the site should stay out
  of search;
- that `/_headers` and `/_redirects` answer 404.

In a Bun test, do not call Miniflare's `dispatchFetch`: Bun ignores the undici
`dispatcher` option that it relies on, so the request goes to the URL's host,
which may be production. Call `fetch` on the address that
`await miniflare.ready` returns, with `redirect: "manual"` and a `Host` header
naming the host under test; a `_headers` rule that names a host matches that
header.

A link check fails on an internal link that would not answer 200, which includes
the slash and `.html` forms.
