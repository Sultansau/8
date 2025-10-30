Thmanyah – Evidence Index (concise)
====================================

A) Feature flags in headers (info disclosure)
   - Files: root_headers.txt, feature_flags_hits.txt

B) Open-redirect vector reflected in DOM
   - Files: open_redirect_dom.html, open_redirect_hits.txt

C) DOM event-handler injection via ?next= (client-side XSS sink)
   - Files: dom_xss_injection.html, dom_xss_hits.txt

D) Reflected XSS in /search (unencoded in <title>/<input value>)
   - Files: search_xss.html, search_xss_hits.txt

E) Paywall bypass: full article in initial HTML (client-side gating only)
   - Files: paywall_headers.txt, paywall_page.html, paywall_hits.txt

F) Public S3 asset readable cross-origin (CORS)
   - Files: cors_s3_headers.txt, cors_s3_hits.txt

G) Mixpanel client telemetry present in shipped JS
   - Files: page_post_chunk.js, mixpanel_hits.txt

Notes:
- “*_hits.txt” are greps with minimal lines to keep output short.
- Byte size of paywall_page.html demonstrates full content delivery.
