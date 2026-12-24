# STR Multi-Channel Occupancy Tax Split Reconciler

**Live demo: [maplineops-str-tax.pages.dev](https://maplineops-str-tax.pages.dev)**

A free, browser-only reconciler for short-term rental hosts and co-hosts who collect bookings through Airbnb, Vrbo, and direct or PMS channels. Drop in the payout and booking CSVs from each channel, set the state, county, and city lodging-tax rates for each property, and mark which tiers each channel remits for you. The reconciler splits the tax due by property, channel, and jurisdiction, shows what the platforms already remitted and what you still owe, flags missing tax, channel mismatches, and negative payout adjustments, and builds a filing-prep workpaper. No sign-up, no backend: booking files are read on your own device and never uploaded.

![STR Occupancy Tax Split Reconciler with the sample portfolio loaded](docs/desktop.png)

## Features

- **Multi-file CSV upload** with drag and drop. Mix Airbnb earnings or transaction history, Vrbo payout or booking exports, and direct or PMS exports (Stripe, Lodgify, Hospitable). Handles comma, semicolon, tab, and pipe delimiters, UTF-8 BOM, quoted fields with embedded line breaks, CRLF, and report preambles above the header row.
- **Flexible column mapper**: 14 fields (row type, reservation ID, property/listing, channel, check-in, check-out, nights, rent, cleaning fee, other guest fees, tax collected, adjustment amount, payout, transaction date) are matched automatically from common header names, and any mapping can be changed per file. The channel is detected from the file name, headers, or a channel column, and can be overridden.
- **Sample portfolio**: 3 fictional files across Airbnb, Vrbo, and Direct, 3 properties, and 2 example jurisdictions, loadable with one click or downloadable as CSV.
- **Tax base and period rules**: choose whether the rent column already includes cleaning, group stays by check-out or check-in date, limit the period, and decide whether cleaning fees and other guest fees are taxable.
- **Jurisdictions and remittance rules**: editable state, county, and city/local rates and tier labels per jurisdiction, long-stay exemptions (stays longer than N nights), and a per-jurisdiction, per-channel matrix that marks each tier Platform-remitted or Host-remitted.
- **Net tax split**: totals by jurisdiction and tier, and a property x channel x jurisdiction table with taxable gross, each tier's tax, total tax, platform-remitted, host owes, and tax collected.
- **Anomaly flags**: missing tax collected, blank tax columns, channel mismatches between tax collected and the remittance rules, no tax collected from the guest on host-remitted bookings, negative payout adjustments and refunds, unassigned properties, and rows with no revenue column. Filter by type or search.
- **Reservation audit trail** with the taxable gross, each tier, and the platform/host split for every booking.
- **Filing-prep exports**: summary CSV, audit-trail CSV, JSON, print view, and a copyable plain-text summary, unlocked after an acknowledgement that the export is for internal bookkeeping and is not tax or legal advice. Exports neutralize spreadsheet formula injection.
- **Money parsing**: `$` and thousands separators, parentheses or trailing minus for negatives, and European decimal commas.

## Screenshots

**Net tax split by property, channel, and jurisdiction**

![Net tax split table](docs/desktop-split-table.png)

**Mobile layout (390 px wide)**

<img src="docs/mobile.png" alt="STR Occupancy Tax Split Reconciler on a mobile phone" width="320">

## How the math works

- Taxable gross = rent + cleaning fee (if listed separately and taxable) + other guest fees (if taxable). When the rent basis is Auto and the rent column is a gross or total earnings column, cleaning is not added again.
- Each tier's tax = taxable gross x tier rate, rounded half-up to the cent on each booking row, then summed.
- A tier is platform-remitted when the remittance rule for that jurisdiction and channel says so; otherwise it is host-owed.
- Long-stay exemptions set all tiers to zero for stays longer than the jurisdiction's threshold.
- Refunds and negative adjustments reduce taxable gross and tax due for the period. Adjustment rows without a listing borrow the property from another row with the same reservation ID. Payout transfer rows are skipped.

## Privacy

Booking CSVs and reconciliation results stay 100% in your browser and are never uploaded. Page views use cookieless Cloudflare Web Analytics and Google Fonts.

## Run locally

```bash
git clone https://github.com/bkeiffer/str-occupancy-tax-reconciler.git
cd str-occupancy-tax-reconciler
python3 -m http.server 8000
# open http://localhost:8000 and click "Try the sample portfolio"
```

No dependencies and no build step. The whole app is one `index.html` of plain HTML, CSS, and vanilla JavaScript.

## Project structure

```
.
├── index.html      # The complete app (markup, styles, CSV parser, reconciliation engine, exports)
├── robots.txt
├── guides/         # Guides hub and 2 SEO guides
├── sitemap.xml
├── docs/           # Screenshots used in this README
├── LICENSE
└── README.md
```

## Deployment

Hosted on Cloudflare Pages as a static site. Any static host works the same way.

## More Mapline Ops tools

- [Parcel Shipping Adjustment & DIM-Weight CSV Auditor](https://github.com/bkeiffer/parcel-dim-auditor) ([live demo](https://maplineops-parcel-auditor.pages.dev))
- [Packaging EPR & PPWR SKU-Weight Calculator](https://github.com/bkeiffer/packaging-epr-rollup) ([live demo](https://maplineops-epr-rollup.pages.dev))
- [Resale & Exemption Certificate Tracker](https://github.com/bkeiffer/resale-certificate-tracker) ([live demo](https://maplineops-resale-tracker.pages.dev))
- [Gridfinity 42mm Configurator](https://github.com/bkeiffer/gridfinity-configurator) ([live demo](https://maplineops-gridfinity.pages.dev))
- [GBP Suspension Triage Tool](https://github.com/bkeiffer/gbp-suspension-triage) ([live demo](https://maplineops-gbp-triage.pages.dev))
- [Progress Billing & Retainage Calculator](https://github.com/bkeiffer/progress-billing-calculator) ([live demo](https://maplineops-progress-billing.pages.dev))
- [PDF Bank Statement to CSV & QuickBooks QBO Converter](https://github.com/bkeiffer/pdf-statement-converter) ([live demo](https://maplineops-statement-converter.pages.dev))

## Disclaimer

For internal bookkeeping and reconciliation preparation only. Not tax or legal advice. Short-term rental hosts remain solely responsible for verifying applicable state, county, and municipal lodging/occupancy tax rates, exemptions, platform collection agreements, and official tax filings. This tool does not file or pay any return.

Mapline Ops is an independent tool and is not affiliated with, endorsed by, or sponsored by Airbnb, Inc., Vrbo or Expedia Group, Booking.com, Stripe, Lodgify, Hospitable, or Avalara. All trademarks belong to their owners.

## License

[MIT](LICENSE) © 2026 Branden Keiffer / Mapline Ops
