# Public Data Scraping Pattern for Government Property Sites

**Pattern for discovering scrapeable endpoints on government property data sites.**

## Exploration Sequence

1. **Check main site for bot protection.** Navigate to the primary `.gov` or `.com` domain. If you see Cloudflare ("Just a moment...", "Performing security verification"), the main site is blocked.

2. **Look for search subdomains.** Most Texas CADs use a separate search subdomain:
   - BIS Consultants: `esearch.{county}cad.com`
   - True Automation: `propaccess.trueautomation.com/clientdb/?cid={N}`
   - These subdomains often bypass the main site's Cloudflare.

3. **Probe for download/export endpoints.** Before writing a scraper, look for:
   - "Download Results" buttons on search results pages
   - CSV/Excel export links
   - JSON API endpoints (check browser DevTools → Network tab)
   - Many CADs expose download endpoints with NO authentication required.

4. **Test with curl before coding.** The fastest viability check:
   ```bash
   curl -s -o /tmp/test.csv -w "HTTP %{http_code}" \
     "https://esearch.{domain}/Search/SearchResultDownload?keywords=OwnerName%3A{name}%20Year%3A2026"
   ```
   If HTTP 200 without cookies, you have a clean integration point.

5. **Map the software vendor.** Different vendors use different URL patterns:
   - BIS Consultants: `/Search/SearchResultDownload`, `/Property/View/{RefID}`
   - True Automation: `/clientdb/Property.aspx?cid={N}&prop_id={ID}`
   - Knowing the vendor lets you reuse patterns across counties.

## Key Finding: Hays County CAD

- **Main site:** `hayscad.com` → Cloudflare blocked
- **Search:** `esearch.hayscad.com` → Open, no auth
- **Download:** `/Search/SearchResultDownload?keywords=OwnerName%3A{name}%20Year%3A2026` → No cookies needed
- **Detail:** `/Property/View/{QuickRefID}?year=2026` → HTML scrape with BeautifulSoup
- **Fields:** 17 in CSV (appraised value, address, owner, legal desc, geo ID). 30+ on detail page (sqft, year built, value history 6 years, building components, land details, tax jurisdictions).

## Reuse Across Counties

When adding a new Texas county, check if it's BIS Consultants software:
1. Try `esearch.{county}cad.com` — if it resolves, it's BIS.
2. Try the download endpoint without cookies.
3. If it works, the scraper only needs a new `BASE_URL`.

See `docs/cad-scraper-recon.md` in the foreclosure-listings repo for the full reconnaissance notes.
