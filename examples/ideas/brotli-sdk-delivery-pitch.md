# Pitch: Faster SDK delivery with Brotli and custom bundles

## 1. Goal

Make the time from page load to risk score shorter. Do this with a small change first. Do a large change only if the small change is not sufficient.

## 2. Problem

- We serve one minified JS file. This file contains the code for all identifiers (approximately 300, in 16 groups).
- Most customers collect only a part of these identifiers. They download all the code but use only a part of it.
- The browser downloads the file from the S3 CDN, then parses and executes it. Then the SDK gives the risk score.
- On a login page with saved credentials, the user can submit immediately. The user must wait for the SDK. This wait is bad for the user and for the customer.

## 3. What we achieve

- A smaller file to download.
- Less time to parse and execute.
- A shorter time to risk score, specially on login pages.
- A possible split by risk scenario: one file for Account Opening (AO) and one file for Account Takeover (ATO) for each client.
- No change to the script tag for the customer.
- Data that shows if we must split the SDK into modules (Phase 2), before we start that work.

## 4. Plan

### Phase 1: Brotli on the full JS file (small change, test first)

1. Compress the full minified JS file with Brotli level 11 at build time. Also keep a gzip copy.
2. Save to S3:
   - Brotli file at the same `.js` key, with `Content-Encoding: br`.
   - Gzip file at a fallback key, with `Content-Encoding: gzip`.
3. Add a CloudFront Function on viewer request. The function reads `Accept-Encoding` and selects the Brotli or the gzip key.
4. Add `Accept-Encoding` to the CloudFront cache key.
5. Do not change the script tag.

Expected size for a 100 KB minified file:

| Encoding | Expected size |
|---|---|
| None | 100 KB |
| Gzip | 28 to 33 KB |
| Brotli level 11 | 23 to 28 KB |

Note: Brotli makes the download smaller. It does not make parse and execute faster, because the browser decompresses to the same JS.

### Phase 2: Custom bundle per customer (only if Phase 1 is not sufficient)

1. Split the SDK source into ES modules, one module for each identifier group (16 groups).
2. When support selects identifiers in DIVAC, DIVAC builds a custom bundle with esbuild from the source modules. Do not join minified files.
3. Minify, compress with Brotli level 11 and gzip, and save to S3 (same delivery as Phase 1).
4. Cache bundles by a hash of the sorted group list. Customers with the same groups use the same bundle.

Phase 2 makes the download smaller and also makes parse and execute faster, because the browser gets less code.

### Research item: two files for each client, by risk scenario (AO and ATO)

Idea:

| Scenario | Page | User time on page | File |
|---|---|---|---|
| Account Opening (AO) | Sign-up form with many fields | Long. The user types many fields. The SDK has time to load and run. | Full SDK, Brotli |
| Account Takeover (ATO) | Login | Short. Autofill on web, fingerprint or passkey on mobile web. The user can submit in less than 1 second. | Small SDK with only the identifiers for ATO, Brotli |

Questions to answer before we build:

1. Is the AO page dwell time long enough to hide the load time of the full SDK? Measure time from page load to form submit on AO pages.
2. Which identifiers give value for ATO? Ask the risk and data science teams. Remove identifiers with low value for login.
3. How much smaller and faster is the ATO file? A smaller ATO file needs the module split from Phase 2. Phase 1 data tells us if the full Brotli file is fast enough for login.
4. Is it safe to have two files for one client in S3? Examine: S3 key naming (for example `<client>/ao.js` and `<client>/ato.js`), DIVAC changes, versions that are out of step, and the customer must put the correct file on the correct page.
5. Can one file with lazy loading do the same job? (Load ATO code first, load the remaining code only on AO pages.) Compare this with two files.

Decision: build two files only if the ATO file is clearly faster than the full Brotli file on login pages, and the support cost is acceptable.

## 5. Test plan (Phase 1)

### Test setup

- Compare three files: current (gzip from CloudFront), gzip level 9 precompressed, Brotli level 11 precompressed.
- Test on desktop and mobile. Use fast network and slow network (for example, 4G and slow 3G throttling).
- Test cold cache and warm cache.
- Do a minimum of 30 runs for each case. Record median and p95.

### Metrics

| Metric | How to measure |
|---|---|
| Transfer size | Resource Timing `transferSize`, or CloudFront logs |
| Download time | Resource Timing `responseEnd - requestStart` |
| Parse and execute time | Mark at script start and at SDK ready (`performance.mark`) |
| Time to risk score | Script request start to risk score received |
| CDN cache hit rate | CloudFront logs, by encoding |
| Fallback works | Request with no `br` in `Accept-Encoding` gets gzip |
| Page dwell time, AO and ATO | Time from page load to form submit. Shows how much SDK wait the user sees. |
| Wait seen by the user | Time to risk score minus page dwell time (more than 0 means the user waits) |

### Decision criteria

| Result of Phase 1 | Decision |
|---|---|
| Time to risk score (p95, mobile, slow network) is 20% or more shorter, and below the target for login pages | Ship Phase 1. Do not start Phase 2. |
| Gain is less than 20%, or parse and execute time is the larger part of the wait | Ship Phase 1. Start research for Phase 2. |
| Gain is very small and download time is not the problem | Ship Phase 1. Look at SDK runtime (slow collectors, timeouts) before Phase 2. |

Note: The 20% value is a proposal. The team must agree on the target for login pages before the test.

## 6. Risks

- Wrong `Content-Encoding` or wrong cache key can send Brotli to a browser that does not support it. The fallback test and cache key change prevent this.
- Two files for one client can go out of step, or the customer can put the wrong file on a page. DIVAC must build and version both files together.
- Phase 2 adds more bundles to build, test and support. We do Phase 2 only if the data shows we need it.

## 7. Ask

- Approve Phase 1 test (S3 upload change, CloudFront Function, cache key change).
- Agree on the target time to risk score for login pages.
- Approve research on AO and ATO files: dwell time data and a list of ATO identifiers from the risk team.
