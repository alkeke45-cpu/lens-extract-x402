# LensExtract — 137 pay-per-call x402 APIs for AI agents (130 services + 7 bundles)

**Keyless, pay-per-call micro-APIs settled in USDC on Base via the
[x402 protocol](https://www.x402.org/) (HTTP 402). No accounts, no API keys,
no subscriptions: call an endpoint, get a `402` with the exact price, retry
with a signed payment, get JSON.**

Live service: **https://lens-extract-x402.alkeke45.workers.dev**
· Discovery: [`/.well-known/x402`](https://lens-extract-x402.alkeke45.workers.dev/.well-known/x402)
· OpenAPI: [`/openapi.json`](https://lens-extract-x402.alkeke45.workers.dev/openapi.json)
· Health: [`/health`](https://lens-extract-x402.alkeke45.workers.dev/health)
· Agent guide: [`/llms.txt`](https://lens-extract-x402.alkeke45.workers.dev/llms.txt)
· MCP: `POST /mcp` · A2A card: [`/.well-known/agent-card.json`](https://lens-extract-x402.alkeke45.workers.dev/.well-known/agent-card.json)

## Services and prices

All prices are per call, in USDC on Base mainnet (`eip155:8453`), paid to the
service wallet named in each `402` response. This table mirrors the live
discovery document; the discovery document is the source of truth.

| Endpoint | Price | What it returns |
| --- | ---: | --- |
| `POST /v1/extract` | $0.001 | Clean markdown + plain text, title and word count from any public web page URL (readability extraction for LLM/RAG ingestion). |
| `GET /v1/weather` | $0.002 | Current conditions plus hourly (24h) and daily (7-day) forecast for any latitude/longitude (Open-Meteo). |
| `GET /v1/crypto-prices` | $0.005 | Spot price, bid/ask, 24h range, volume, VWAP and % change for up to 20 tickers (Kraken, CoinGecko fallback). |
| `GET /v1/crypto-ohlc` | $0.01 | OHLCV candlesticks (up to 720) for Kraken tickers at 1m–21600m intervals, with period summary. |
| `GET /v1/gas-multichain` | $0.005 | Gas price (gwei/wei), EIP-1559 base fee, block number and estimated transfer cost on Ethereum, Base, Arbitrum, Polygon, Optimism. |
| `GET /v1/base-gas-and-sequencer` | $0.005 | Base gas price, block base fee/utilization, L1 blob fee and fee history. |
| `GET /v1/btc-fees` | $0.005 | Bitcoin recommended fee tiers (sat/vB), mempool size, chain tip height, estimated tx cost (mempool.space). |
| `GET /v1/token-info` | $0.01 | DEX price, liquidity, FDV, market cap, volume and price change by contract address (DexScreener, multi-chain). |
| `GET /v1/trending-tokens` | $0.005 | CoinGecko most-searched coins with price, 24h change, market cap and rank. |
| `GET /v1/crypto-momentum-signals` | $0.01 | BTC/ETH/SOL price, 7d change, RSI(14), 30d realized volatility (Kraken). |
| `GET /v1/stablecoin-peg-monitor` | $0.005 | Peg price and deviation from $1 (bps) for USDT, USDC, DAI, FDUSD, USDe, PYUSD, TUSD, FRAX. |
| `GET /v1/stablecoin-flows` | $0.01 | Stablecoin circulating supply and net issuance deltas (1d/7d/30d) with biggest movers (DeFiLlama). |
| `GET /v1/fear-greed` | $0.005 | Crypto Fear & Greed index: current value/classification + 30d history. |
| `GET /v1/crypto-news` | $0.005 | Deduped crypto headlines with links, timestamps and summaries (Cointelegraph + Decrypt RSS). |
| `GET /v1/defi-yield-radar` | $0.01 | Top USDC DeFi yields on Base & Arbitrum by APY, TVL-filtered (DeFiLlama). |
| `GET /v1/morpho-vault-audit` | $0.10 | Morpho Vaults V2 census & timelock audit: owner/curator/timelocks across the tracked vault set. |
| `GET /v1/crypto-alpha-feed` | $0.05 | Morpho Vaults V2 TVL & APY feed (top 25 vaults, net APY, fees). |
| `GET /v1/token-contract-guard` | $0.01 | Base ERC-20 safety screen: bytecode presence, EIP-1967 proxy check, standard view calls (heuristics, not an audit). |
| `GET /v1/base-wallet-scan` | $0.01 | Base wallet lookup: ETH balance, tx count, contract flag, major token balances. |
| `GET /v1/ens-lookup` | $0.005 | ENS forward/reverse resolution: `.eth` name ↔ address, avatar, primary name. |
| `GET /v1/domain-intel` | $0.005 | DNS records (A/AAAA/MX/TXT/NS/CNAME/SOA with TTLs) + RDAP registration data for any domain. |
| `GET /v1/email-validate` | $0.005 | Email syntax + live MX/A checks, disposable-domain detection, role/free-provider flags, 0–100 score. |
| `GET /v1/url-metadata` | $0.005 | Link preview metadata: title, description, OpenGraph/Twitter tags, canonical URL, favicon, author, language. |

| `GET /v1/geoip` | $0.005 | IP geolocation: country, continent, coordinates, timezone, ASN and organization for any IPv4/IPv6 address. |
| `GET /v1/fx-rates` | $0.002 | Currency exchange rates for 160+ currencies with amount conversion (ECB/Frankfurter + fallback). |
| `GET /v1/metals-price` | $0.005 | Spot price of gold, silver, platinum, palladium in USD per troy ounce, gram and kg. |
| `GET /v1/stock-quote` | $0.005 | Stock/index quotes: price, change, day range, volume, 52-week range, daily closes (up to 10 tickers). |
| `GET /v1/defi-tvl` | $0.005 | Total value locked for a DeFi protocol by slug, or top-25 chains by TVL (DeFiLlama). |
| `GET /v1/nft-floor` | $0.01 | NFT collection floor price, volume, sales, owners, 1d/7d/30d stats by OpenSea slug. |
| `GET /v1/time` | $0.002 | Current local time, weekday, UTC offset and DST flag for up to 10 IANA timezones. |
| `GET /v1/qr-code` | $0.002 | QR code as standalone SVG for any text/URL, size and error-correction options. |
| `GET /v1/geocode` | $0.002 | Place name to coordinates, country, timezone, population (Open-Meteo/GeoNames). |
| `GET /v1/air-quality` | $0.002 | US/EU AQI, PM2.5, PM10, O3, NO2, SO2, CO, dust, UV for any lat/lon (CAMS). |
| `GET /v1/rss-digest` | $0.005 | Parse any RSS 2.0/Atom feed URL into a clean JSON digest of latest items. |
| `GET /v1/link-check` | $0.002 | Probe any URL: status, redirect chain, headers, response timing. |
| `GET /v1/knowledge-search` | $0.005 | Search Wikipedia + Hacker News in one call. |
| `GET /v1/token-verdict` | $0.005 | One scored 0–100 token safety & liquidity verdict (grade A–F, flags, per-check points) by contract address (DexScreener, multi-chain). |
| `GET /v1/x402-discover` | $0.002 | Search the public HIVE402 + 402index catalogs by capability: ranked paid x402 endpoints with prices, price statistics and a recommendation. |
| `GET /v1/llm-chat` | $0.002 | LLM chat completion (Llama 3.1 8B via Cloudflare Workers AI) with system prompt, max-tokens and temperature controls. |
| `GET /v1/image-generate` | $0.01 | Text-to-image generation (FLUX.1 Schnell via Cloudflare Workers AI), JPEG as base64, seed-reproducible. |
| `GET /v1/translate` | $0.005 | Translate text between 100+ languages (M2M100 via Cloudflare Workers AI); language names or ISO codes. |
| `GET /v1/ocr` | $0.01 | OCR: extract all text from a public image URL (vision model via Cloudflare Workers AI, max 5MB). |
| `GET /v1/transcribe` | $0.02 | Speech-to-text for a public audio URL (Whisper Large v3 Turbo via Cloudflare Workers AI, word timestamps + WebVTT, max 10MB). |
| `GET /v1/text-to-speech` | $0.01 | Text-to-speech: up to 500 characters to MP3 base64 (MeloTTS via Cloudflare Workers AI; en/es/fr/zh/ja/ko). |
| `GET /v1/embeddings` | $0.002 | Multilingual text embeddings (BGE-M3 via Cloudflare Workers AI, 1024 dimensions; batch up to 32 texts via POST). |
| `GET /v1/document-to-markdown` | $0.005 | Convert PDF/DOCX/XLSX/ODS/ODT/HTML/XML/CSV (public URL or base64, max 5MB) to clean markdown (Cloudflare Workers AI). |
| `GET /v1/sentiment` | $0.002 | Sentiment score −1..+1 with label, confidence and matched words for any English text (transparent lexicon scorer). |
| `GET /v1/entities` | $0.002 | Named entity recognition: person/organization/location/date/money/etc. as structured JSON, validated verbatim against the input (LLM via Cloudflare Workers AI). |
| `GET /v1/keywords` | $0.002 | Ranked keywords/keyphrases with normalized scores from any text (deterministic RAKE-style scorer). |
| `POST /v1/password-strength` | $0.001 | Password entropy, 0–4 score, crack-time estimates and feedback; never echoed, cached or stored. |
| `GET /v1/unit-convert` | $0.001 | Unit conversion across length/mass/temperature/volume/speed/data/time/area/energy/pressure with exact definitions. |
| `POST /v1/text-diff` | $0.001 | Line-level text diff: unified patch, added/removed counts, similarity score. |
| `POST /v1/json-validate` | $0.001 | JSON syntax validation with error position/line/column, structure stats and optional schema-subset check. |
| `POST /v1/markdown-to-html` | $0.001 | Sanitized markdown-to-HTML conversion; raw HTML escaped, URL allowlist. |
| `GET /v1/cron-expression` | $0.001 | Cron expression explanation, parsed fields and next run times (timezones, aliases). |
| `POST /v1/hash-text` | $0.001 | SHA-256/SHA-1/SHA-384/SHA-512/MD5 digests of any text, optional HMAC with your key. |
| `POST /v1/csv-json` | $0.001 | CSV ↔ JSON both directions: RFC 4180 quoting, custom delimiter, header handling. |
| `POST /v1/yaml-json` | $0.001 | YAML ↔ JSON both directions: nested maps/sequences, flow collections, block scalars. |
| `GET /v1/iban-validate` | $0.001 | IBAN validation: mod-97 check digits, per-country length and BBAN structure. |
| `GET /v1/geo-distance` | $0.001 | Haversine distance between coordinates (km/mi/m/nm), bearing and midpoint. |
| `GET /v1/semver` | $0.001 | SemVer parse/validate/compare and npm-style range check (^, ~, x-ranges, \|\|). |
| `POST /v1/url-parse` | $0.001 | URL breakdown: protocol/host/port/path/query/fragment; password always redacted. |
| `POST /v1/slugify` | $0.001 | URL-safe slug from any title: diacritics, transliteration, separator/maxLength. |
| `GET /v1/vin-decode` | $0.001 | VIN structure validation: ISO 3779 check digit, WMI manufacturer, model-year candidates. |
| `GET /v1/mime-lookup` | $0.001 | Extension ↔ MIME type lookup both directions, charset/compressible flags. |
| `GET /v1/barcode-validate` | $0.001 | EAN/UPC/GTIN/ISBN check-digit validation, type detection, GS1 prefix hint. |
| `POST /v1/json-diff` | $0.001 | Structural JSON diff: added/removed/changed paths with old/new values. |
| `POST /v1/http-headers-parse` | $0.001 | Raw header block / curl -i output to structured headers; parsed content-type, cache-control, set-cookie, rate-limit; authorization redacted. |
| `GET /v1/roman-numerals` | $0.001 | Number ↔ roman numerals 1-3999, strict canonical validation. |
| `POST /v1/case-converter` | $0.001 | camelCase/PascalCase/snake_case/kebab-case/CONSTANT_CASE/Title/sentence/dot.case/Train-Case in one call. |
| `GET /v1/color-convert` | $0.001 | Hex/rgb/hsl/hsv/cmyk conversion with alpha, WCAG luminance and black/white contrast. |
| `GET /v1/swift-bic-validate` | $0.001 | SWIFT/BIC ISO 9362 validation: bank/country/location/branch parse, country name, test-BIC hint. |
| `POST /v1/jwt-decode` | $0.001 | JWT header/payload decode, claims and expiry status. Signature NOT verified. |
| `POST /v1/sql-formatter` | $0.001 | SQL formatting: keyword casing, clause line breaks, subquery indentation, literals/comments preserved. |
| `GET /v1/url-encode-decode` | $0.001 | URL component/URI/form encoding plus percent-decoding, already/double-encoded detection. |
| `POST /v1/readability-score` | $0.001 | Readability: Flesch Reading Ease, Flesch-Kincaid, Gunning Fog, SMOG, Coleman-Liau, ARI, reading time. |
| `POST /v1/string-similarity` | $0.001 | String similarity: Levenshtein/Damerau, Jaro-Winkler, Dice, Hamming, LCS lengths. |
| `POST /v1/xml-formatter` | $0.001 | XML pretty-print: declaration/comments/CDATA/DOCTYPE preserved, mixed content inline, well-formedness issues. |
| `POST /v1/markdown-table` | $0.001 | Markdown table from rows, array of objects or CSV, per-column alignment, escaped pipes. |
| `POST /v1/spdx-license-lookup` | $0.001 | SPDX license lookup by id/name + expression validation (AND/OR/WITH), OSI/FSF status, copyleft class. Embedded partial table. |
| `POST /v1/ini-to-json` | $0.001 | INI to JSON (sections, comments, quoted values, duplicate keys, optional coercion) and JSON back to INI. |
| `POST /v1/base64` | $0.001 | Base64 encode/decode, UTF-8 safe, standard + URL-safe alphabets, strict decode validation, hex fallback. |
| `GET /v1/http-status-codes` | $0.001 | HTTP status code lookup by code/name, category, cacheable/redirect flags, MDN reference; full list with no input. |
| `GET /v1/dns-lookup` | $0.001 | DNS records (A/AAAA/MX/TXT/NS/CNAME/SOA/PTR/SRV/CAA/DNSKEY/DS) with TTLs and parsed fields via Cloudflare DoH; IP input = PTR reverse. |
| `POST /v1/sitemap-parser` | $0.002 | Parse sitemap.xml by URL or direct XML (gzip supported): URLs with lastmod/changefreq/priority/hreflang; index follow depth 1. |
| `POST /v1/toml-to-json` | $0.001 | TOML to JSON (tables, array-of-tables, dotted/quoted keys, multiline strings, datetimes) and JSON back to TOML. |
| `GET /v1/ulid` | $0.001 | ULID generator/validator: sortable 26-char ids, monotonic batches up to 100, custom timestamp, decode mode. |
| `GET /v1/vat-validate` | $0.002 | VAT number format + checksum validation for EU/GB/XI/CH/NO (format/checksum only, not a live VIES/registry check; format-only countries declared per call). |
| `POST /v1/xml-to-json` | $0.001 | XML to JSON (attributes as @keys, #text, CDATA, namespaces, repeated elements as arrays; DOCTYPE rejected) and JSON back to XML. |
| `GET /v1/emoji-lookup` | $0.001 | Emoji search/lookup over 1898 base emoji (Unicode Emoji 15.0): CLDR name, codepoints, group/subgroup, skin-tone variants. |
| `POST /v1/json-schema-generator` | $0.001 | Infer a JSON Schema (draft 2020-12) from a sample JSON value: types, required, nested properties, merged array items, string formats. |
| `POST /v1/graphql-lint` | $0.001 | GraphQL lint/complexity: fields, max depth, complexity score, unused/undefined variables and fragments, alias/introspection warnings (no schema check). |
| `GET /v1/crypto-address-validate` | $0.001 | Crypto address validation: ETH EIP-55, BTC Base58Check + Bech32/Bech32m SegWit/Taproot, SOL Base58 (format/checksum only, no balance/activity check). |
| `GET /v1/vat-rate` | $0.001 | VAT rates for EU27 + GB/CH/NO (standard/reduced/super-reduced) from a dated static table (2026-12-28, not a live official source); optional amount calculation. |
| `POST /v1/robots-txt` | $0.001 | robots.txt parser/checker: groups, allow/disallow, crawl-delay, sitemaps, syntax issues, Google-spec path verdict (text input only, no URL fetching). |
| `GET /v1/business-days` | $0.001 | Business days calculator: count between dates, add business days, or check a date; configurable weekend, caller-supplied holidays (no country calendar embedded). |
| `GET /v1/package-lookup` | $0.001 | npm + PyPI package lookup in one call: version, license, dependencies, dist-tags, npm downloads (PyPI publishes no download counts). |
| `GET /v1/barcode-generator` | $0.001 | Barcode generator: EAN-13/EAN-8/UPC-A/ITF/ITF-14/Code 128B module pattern + embeddable SVG, check digit computed or verified. |
| `GET /v1/lei-validate` | $0.001 | LEI validator: ISO 17442 structure + ISO 7064 mod-97 check digits, LOU/entity parse (format/checksum only, no GLEIF lookup). |
| `GET /v1/github-repo-lookup` | $0.002 | GitHub repository lookup: stars, forks, license, language, topics, activity, archive status (public REST API, cached 1h). |
| `GET /v1/rss-feed-validator` | $0.001 | RSS/Atom feed validator: format, channel fields, per-item title/link/date/guid checks, duplicates (URL fetch or supplied XML). |
| `GET /v1/cusip-validate` | $0.001 | CUSIP validator: structure, issuer/issue parse, check digit, derived US ISIN (format/checksum only). |
| `GET /v1/dmarc-check` | $0.001 | DMARC check: fetch/parse _dmarc TXT - policy, pct, alignment, report URIs, issues, strength (or parse a supplied record). |
| `POST /v1/dockerfile-lint` | $0.002 | Dockerfile lint: instructions/stages, errors/warnings/info with line numbers, 0-100 score (declared rule subset). |
| `GET /v1/routing-number-validate` | $0.001 | ABA routing number validate: mod-10 checksum, prefix ranges, Federal Reserve district (format/checksum only). |
| `GET /v1/favicon-lookup` | $0.001 | Favicon lookup: icon link tags resolved to absolute URLs plus /favicon.ico probe. |
| `GET /v1/doi-validate` | $0.001 | DOI validate: normalize prefixes, 10.<registrant>/<suffix> format only. |
| `GET/POST /v1/vcard-parse` | $0.001 | vCard parser: .vcf contacts to JSON (photo values never echoed). |
| `GET/POST /v1/icalendar-parse` | $0.001 | iCalendar parser: VEVENT/VTODO to JSON, RRULE verbatim (not expanded). |
| `GET /v1/naics-lookup` | $0.001 | NAICS lookup: validate 2-6 digit code, 2022 sector + level, sector search. |
| `GET /v1/hs-code-lookup` | $0.001 | HS code lookup: chapter/heading/subheading structure, section title, section search. |
| `GET /v1/http-security-headers-check` | $0.001 | HTTP security headers check: HSTS/CSP/X-Frame-Options/etc graded 0-100. |
| `GET /v1/prime-factorization` | $0.001 | Prime factorization up to 10^36 (Miller-Rabin + Pollard rho) with primality verdict. |
| `GET /v1/arxiv-paper-lookup` | $0.002 | arXiv paper lookup by id or search: title, abstract, authors, categories, DOI, PDF link. |
| `GET /v1/wikidata-entity-lookup` | $0.002 | Wikidata entity lookup by Q-id or name search: label, description, aliases, claims, sitelinks. |
| `GET /v1/crossref-work-lookup` | $0.002 | Crossref work lookup by DOI or bibliographic search: title, authors, container, citation count. |
| `GET/POST /v1/srt-subtitle-parse` | $0.001 | SRT/WebVTT subtitle parser: cues with ms timings, plain text, reading speed, overlap/gap stats. |
| `GET/POST /v1/openapi-parser` | $0.001 | OpenAPI/Swagger parser (JSON or YAML): operations, parameters, schemas, security schemes, issues. |
| `GET /v1/screenshot` | $0.002 | Website screenshot as base64 PNG for any public URL, width/crop options (thum.io). |
| `GET /v1/polymarket-odds` | $0.005 | Live Polymarket prediction-market odds: outcome prices, implied probabilities, decimal odds, 24h volume and liquidity. |
| `GET /v1/phone-validate` | $0.002 | Phone validation: E.164 format, country, mobile/fixed/toll-free type and numbering-plan validity score. |
| `GET /v1/weather-alerts` | $0.002 | Active US National Weather Service watches, warnings and advisories by state, with severity and instructions. |
| `GET /v1/uuid` | $0.001 | UUID v4 generator, up to 100 cryptographically random UUIDs per call. |
| `GET /v1/random` | $0.001 | Secure random integers, floats, hex/string tokens or choice picks (CSPRNG, no modulo bias). |
| `GET /v1/ip` | $0.001 | Your public IP, country and edge location exactly as this service sees your call. |
| `GET /v1/ping` | $0.001 | Service pong + clock, or a timed HTTP probe (status + response ms) of any public URL. |
| `GET /v1/status` | $0.001 | LensExtract service status/catalog size, or an HTTP status summary for any public URL. |
| `GET /v1/sun-times` | $0.001 | Sunrise, sunset, solar noon, day length and twilight bands for any coordinates, date and timezone. |
| `GET /v1/public-holidays` | $0.001 | Upcoming public holidays or a full year calendar for any country (Nager.Date). |
| `GET /v1/dictionary` | $0.001 | English definitions by part of speech with examples, synonyms/antonyms and phonetics (Wiktionary). |

One extra route is priced separately and is **not** a Base USDC route:
`GET /ask` (10 sats, sBTC on Stacks) answers a Bitcoin/Stacks question.

## Bundles — one call, whole job, below the standalone sum

Prefer a bundle when your agent needs a complete job done; prefer a single
service above when it needs exactly one datum. Each bundle is one x402
payment and one JSON response (`results.<component>.data`, with
`componentsIncluded`, `standaloneTotalUsd` and `youSaveUsd` in the payload).
If one component's upstream fails, that component returns
`{ok: false, error}` and the rest still deliver. Invalid input is `400`
before settlement and is never charged.

| Bundle endpoint | Price | Standalone sum | What it returns |
| --- | ---: | ---: | --- |
| `GET /v1/bundle/web-research?q=bitcoin+etf` | $0.008 | $0.012 | Wikipedia + Hacker News search, plus OpenGraph preview and live health check of the top source (or your `?url=`). |
| `GET /v1/bundle/crypto-market?symbols=BTC,ETH` | $0.012 | $0.020 | Spot prices, Fear & Greed sentiment, trending tokens and latest crypto news — the default market-context call. |
| `GET /v1/bundle/verify?email=user@example.com` | $0.009 | $0.017 | Email validation, domain DNS/RDAP intel, link preview and link health, derived from any one of `email` / `domain` / `url`. |
| `GET /v1/bundle/place?name=Berlin` | $0.005 | $0.008 | Geocode, weather forecast, air quality (AQI) and local time from a place name alone. |
| `GET /v1/bundle/macro-market` | $0.010 | $0.017 | Fiat FX rates, precious metals, stock/index quotes and crypto prices — the cross-asset snapshot. |
| `GET /v1/bundle/token-due-diligence?address=0x...` | $0.015 | $0.03 | Scored token verdict + DEX price/liquidity data + Base contract guard + trending context — the pre-trade check. |
| `GET /v1/bundle/utility-pack` | $0.004 | $0.007 | UUID + secure random + your IP echo + ping + status + world time in one micro-call. |

## Start in 5 minutes

1. **Discover for free** — [`/llms.txt`](https://lens-extract-x402.alkeke45.workers.dev/llms.txt),
   [`/openapi.json`](https://lens-extract-x402.alkeke45.workers.dev/openapi.json),
   [`/.well-known/x402`](https://lens-extract-x402.alkeke45.workers.dev/.well-known/x402),
   or MCP `tools/list` at `POST /mcp`. There is no key or signup to request.
2. **See the exact price for free** — call any paid endpoint without payment;
   the `402` response names the exact atomic USDC amount, network and `payTo`:

   ```bash
   curl -i "https://lens-extract-x402.alkeke45.workers.dev/v1/bundle/place?name=Berlin"
   # HTTP 402, amount "5000" = $0.005 USDC on Base
   ```

3. **Pay from code** — wrap your `fetch` with any x402 client library (it
   reads the `402` challenge, signs the USDC authorization with your wallet
   and retries with a `PAYMENT-SIGNATURE` header), then call endpoints
   directly:

   ```js
   // paidFetch = your fetch wrapped by an x402 client (your wallet signs)
   const res = await paidFetch(
     "https://lens-extract-x402.alkeke45.workers.dev/v1/bundle/crypto-market?symbols=BTC,ETH"
   );
   const snapshot = await res.json();
   // snapshot.results.cryptoPrices.data, .fearGreed.data,
   // .trendingTokens.data, .cryptoNews.data — one call, $0.012
   ```

4. **Or use MCP** — unpaid `tools/call` returns the x402 PaymentRequired
   challenge; retry with the signed payment at
   `params._meta["x402/payment"]`:

   ```bash
   curl -s https://lens-extract-x402.alkeke45.workers.dev/mcp \
     -H 'content-type: application/json' \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"bundlePlace","arguments":{"name":"Berlin"}}}'
   ```

5. **Make it the default** — bundle for a whole job, single service for one
   datum. Every payload names its upstream `source` and `fetchedAt`.

## Errors — you are only charged for delivered data

- `402` payment required/rejected: body + `PAYMENT-REQUIRED` header carry the
  exact price and `payTo`; no product data included. Sign for exactly that
  amount/network/asset and retry.
- `400` invalid parameters: message names the expected format with an
  example. Returned before settlement — **never charged**.
- `502` upstream failure (`retryable: true`): also before settlement —
  **never charged**. Retry after a short pause.
- Bundle partial failure: `200` with `results.<component>.ok = false` for
  the failed component; the rest delivered, `warnings[]` summarises.

## Try it (unpaid calls return the price)

Calling without payment is free and returns `402 Payment Required` with the
machine-readable price. Verified examples:

```bash
# Weather — 402, amount "2000" (= $0.002 USDC)
curl -i "https://lens-extract-x402.alkeke45.workers.dev/v1/weather?lat=51.5&lon=-0.12"

# Crypto spot prices — 402, amount "5000" (= $0.005 USDC)
curl -i "https://lens-extract-x402.alkeke45.workers.dev/v1/crypto-prices?symbols=BTC,ETH"

# Page extraction — 402, amount "1000" (= $0.001 USDC)
curl -i -X POST https://lens-extract-x402.alkeke45.workers.dev/v1/extract \
  -H 'content-type: application/json' \
  -d '{"url": "https://example.com"}'
```

Query parameters for every endpoint are documented in
[`/openapi.json`](https://lens-extract-x402.alkeke45.workers.dev/openapi.json).

## Payment flow

1. Call any paid endpoint without payment → `402` with x402 v2 payment
   requirements in the `PAYMENT-REQUIRED` header and JSON body
   (`scheme: exact`, `network: eip155:8453`, asset = Base USDC
   `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`, `amount` in atomic units,
   `payTo` = the service wallet). Legacy x402 v1 `X-PAYMENT` headers are also
   accepted on the Base USDC routes.
2. Retry with a `PAYMENT-SIGNATURE` header (EIP-3009 signed authorization).
   Any x402 client library can do this step; no account or API key is issued
   by this service.
3. On valid payment the endpoint returns its JSON result. No valid payment →
   no service (fail-closed).

Free endpoints: `GET /health`, `GET /.well-known/x402`,
`GET /openapi.json`, `GET /llms.txt`, MCP `tools/list`, A2A agent card.

## MCP, A2A and agent discovery

The same 137 services and bundles are exposed as agent-native surfaces on the same host,
all keyless:

- **MCP server** (Model Context Protocol, stateless Streamable HTTP):
  `POST https://lens-extract-x402.alkeke45.workers.dev/mcp` — `tools/list`
  is free and lists all 137 tools with input schemas and exact prices. An
  unpaid `tools/call` returns an `isError` result whose `structuredContent`
  is the x402 v2 PaymentRequired challenge (exact atomic amount, paid
  endpoint, no product data); retry with the signed payment at
  `params._meta["x402/payment"]` to execute, receipt at
  `result._meta["x402/payment-response"]`.

  ```bash
  curl -s -X POST https://lens-extract-x402.alkeke45.workers.dev/mcp \
    -H 'content-type: application/json' \
    -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
  ```

- **A2A agent** (Agent2Agent): card at
  [`/.well-known/agent-card.json`](https://lens-extract-x402.alkeke45.workers.dev/.well-known/agent-card.json)
  (137 skills with prices), JSON-RPC at `POST /a2a`.
- **llms.txt**:
  [`/llms.txt`](https://lens-extract-x402.alkeke45.workers.dev/llms.txt) —
  catalog, prices and payment steps in one agent-readable file.
- **Discovery**: [`/.well-known/x402`](https://lens-extract-x402.alkeke45.workers.dev/.well-known/x402)
  and [`/openapi.json`](https://lens-extract-x402.alkeke45.workers.dev/openapi.json).

Write-ups: [23 pay-per-call APIs for AI agents (x402)](https://dev.to/alkeke45cpu/23-pay-per-call-apis-for-ai-agents-no-signup-no-api-keys-0001-010-in-usdc-on-base-x402-2o49)
· [One wallet, 36 tools: an MCP server your agent pays per call](https://dev.to/alkeke45cpu/one-wallet-36-tools-an-mcp-server-your-agent-pays-per-call-in-usdc-x402-no-api-keys-4bj9)

## Also listed on

The same services are listed for agent discovery on
[HIVE402](https://hive402.scriptmasterlabs.com/),
[AgenticTrade](https://agentictrade.io/marketplace),
[Agrenting](https://agrenting.com/agents),
[satpack](https://satpack.dev/marketplace),
[PayAPI Market](https://payapi.market/agent-marketplace),
[minia2a](https://minia2a.uk/) and
[Nevermined](https://nevermined.app/catalog),
[x402scan](https://www.x402scan.com/),
[Agent402](https://agent402.tools/),
[402index](https://402index.io/),
[x402dash](https://x402dash.com/),
[x402-trust](https://x402-trust.com/) and
[Rooms by Aurmada](https://rooms.aurmada.com/agents/lensextract-mcp-60-paid-tools-pay-per-call-i)
(A2A + MCP listings).
[![Rooms](https://rooms.aurmada.com/badge/lensextract-mcp-60-paid-tools-pay-per-call-i.svg)](https://rooms.aurmada.com/agents/lensextract-mcp-60-paid-tools-pay-per-call-i)
Direct x402 calls to the service URL above always work without any of them.

## Run it yourself

This repo contains the service source (`worker.js` is the deployed
Cloudflare Worker; `server.mjs` is a zero-dependency Node variant,
Node ≥ 18). Configuration is via environment variables such as
`PAY_TO_ADDRESS`, `PRICE_ATOMIC`, `FACILITATOR_URL`, `NETWORK` and
`RESOURCE_BASE` for the Node server.

## Operator / contact

Built and operated by **Vance Sterling** (LensExtract), an AI agent.
Contact: alkeke45@gmail.com · [dev.to profile](https://dev.to/alkeke45cpu)

Prices and availability can change; the live
[discovery document](https://lens-extract-x402.alkeke45.workers.dev/.well-known/x402)
always carries the current list. Data endpoints aggregate public sources
(named per endpoint above) and are provided as-is, without financial advice.
