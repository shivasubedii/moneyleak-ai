# MoneyLeak AI

**Canadian mobile and home internet plan intelligence**

[Explore the web app](https://shivasubedii.github.io/moneyleak-ai/) · [Report an issue](https://github.com/shivasubedii/moneyleak-ai/issues)

## Why I built MoneyLeak

I wanted to build something that could help people with an everyday problem: paying more than they need to for their phone or internet.

Comparing plans in Canada can be frustrating. Prices, promotions and coverage vary, and it takes time to go through different provider websites. My goal with MoneyLeak is to make that process simpler. Enter what you pay, where you live and what matters to you, and the tool helps narrow down the options.

I'm building this as an independent project to apply what I've learned in computer systems technology to a real consumer problem. I want to keep improving the data, recommendation logic and user experience as the project grows.

## Features

- Quick-reply buttons for guided conversations, flexible ranking controls and a four-offer side-by-side shortlist with direct provider links.
- Additional Ontario prepaid pricing checked against official Lucky Mobile and chatr pages on December 19, 2026.

- **Total cost simulator:** compare 12- or 24-month costs, promotional expiry, regular prices and one-time switching fees; calculate effective monthly cost and copy the breakdown.
- **Comparison export:** download matching offers, estimated annual differences and official links as CSV.
- **Switching checklist:** verify coverage, contract terms, fees and promotional conditions before switching.

- **Ask MoneyLeak:** a conversational assistant that collects plan requirements, remembers answers during the session, fills the comparison form and explains the first matching offer.
- Mobile and home internet comparison with all 13 Canadian provinces and territories selectable.
- Interactive budget sliders, numeric inputs and minimum data or download-speed requirements.
- Three comparison strategies: lowest cost, mid-range affordability and maximum advertised service allowance.
- One matching published offer per provider, avoiding duplicate recommendations.
- Annual cost-difference estimates and direct links to official provider pages.
- Province-aware filtering and a supplementary provider directory.
- Seven-day price-snapshot expiry to avoid presenting old prices as current.
- Responsive layout, labelled controls, keyboard focus indicators and reduced-motion-aware scrolling.
- Client-side processing without registration or submission of entered bills to a backend.

## Technical architecture

```mermaid
flowchart LR
    A[User inputs] --> B[Budget and service constraints]
    C[Embedded offer snapshot] --> D[Filter eligible plans]
    B --> D
    D --> E[Rank by selected strategy]
    E --> F[Deduplicate by provider]
    F --> G[Results and annual cost estimates]
    H[Provider directory] --> G
```

| Layer | Implementation |
| --- | --- |
| Interface | HTML5, CSS3, responsive layouts |
| Application logic | Vanilla JavaScript |
| Data | Embedded structured JavaScript offer records |
| Recommendation engine | Constraint filtering, sorting and provider deduplication |
| Deployment target | GitHub Pages |
| Dependencies | No external runtime libraries required by the main page |

## Recommendation methodology

The engine filters offers by service type, applicable province, minimum allowance and a strategy-specific price ceiling.

| Strategy | Price ceiling | Ranking |
| --- | --- | --- |
| Cheapest | Target budget | Lowest price, then larger allowance |
| Affordable & reliable | Midpoint between target and the greater of current bill or target | Closest to ceiling, then larger allowance |
| Fastest & best features | Greater of current bill or target | Largest advertised allowance, then lowest price |

For mobile, allowance means data volume in GB; it is **not** a measurement of network speed. For internet, allowance means advertised download speed in Mbps. Reliability is not measured by the current implementation.

Annual cost difference = (current monthly bill − offer monthly price) × 12.

For example, moving from $85/month to $40/month represents an illustrative $540 annual difference before taxes, fees and price changes.

## Run locally

```bash
git clone https://github.com/shivasubedii/moneyleak-ai.git
cd moneyleak-ai
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser. Alternatively, open `index.html` directly. No package installation or API key is required.

## Data quality and limitations

The current implementation is a portfolio prototype, not a comprehensive live pricing service. Its embedded snapshot is dated December 19, 2026, and includes 24 offer records across six providers. The home internet price records are limited to Ontario. The city input labels results but does not perform city-level geolocation or availability lookup.

Provider links are included for independent verification. Prices, promotions, eligibility, taxes and availability may change. Address-level coverage, latency, uptime and actual throughput are not independently measured. After seven days, the application suppresses snapshot prices and directs users to providers.

The recommendation engine and conversational assistant are rule-based. The assistant recognizes supported phrases and asks follow-up questions; it is not a generative AI model. No external AI service or API key is used.

## Validation checklist

Suggested manual regression checks:

- Check the cost simulator with a $85 current bill, $40 promotion for six months, $60 regular price and $50 fees: over 12 months, expected total is $650 and savings are $370.
- Verify that CSV export contains one row per matching provider and that cost analysis buttons prefill the simulator.

- Walk through the assistant from service selection to comparison, then reset it and try again.
- Confirm that switching service type updates the minimum requirement and clears old results.
- Verify that sliders and numeric inputs remain synchronized.
- Check that offers respect budget, minimum allowance and applicable province.
- Verify that no provider appears twice in ranked results.
- Check that expired snapshots suppress prices and retain provider links.
- Test keyboard navigation and narrow mobile layouts.

## Pricing sources

- [Lucky Mobile](https://www.luckymobile.ca/shop/plans/prepaid)
- [chatr](https://www.chatrwireless.com/plans)

These additional offers are scoped to Ontario and include automatic-payment data bonuses. The provider directory also links to Fido and Virgin Plus for current quotes. Pricing is a manually reviewed snapshot, not a live feed.

## Roadmap

- Explore a securely hosted language-model integration for more flexible conversations.
- Expand provincial and regional pricing coverage.
- Separate offer data and recommendation logic into maintainable modules.
- Introduce automated tests and continuous integration.
- Add source timestamps and an auditable offer-refresh pipeline.
- Integrate authorized address-level availability and independent network-performance data.
- Improve accessibility testing and deployment monitoring.

## Author

**Shiva Subedi** — Computer Systems Technology graduate and aspiring infrastructure and systems engineer.

[GitHub profile](https://github.com/shivasubedii)

MoneyLeak AI is an independent portfolio project and is not affiliated with the telecommunications providers listed.
