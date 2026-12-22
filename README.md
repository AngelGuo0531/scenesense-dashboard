# SceneSense — Audience Intelligence

An interactive English-language portfolio dashboard for selected film and trailer feedback.

## Open the demo

https://AngelGuo0531.github.io/scenesense-dashboard/

The page is a self-contained static HTML file hosted by GitHub Pages. It supports film selection, sentiment and topic charts, expandable insights, marketing hypotheses and links to original evidence.

## Data scope

This public demo uses the saved December 5, 2026 analysis: two film cases, 150 reviewed comments per film, 101 relevant-feedback comments per film, nine insights and six marketing hypotheses. Sentiment describes the selected sample rather than the wider audience. Topic shares use reviewed comments as their denominator and can sum above 100%. The two cases cover different release stages.

The public version contains aggregated analysis and source links. It excludes copied comment quotations, raw feedback records, Google credentials and backend code. Marketing ideas are hypotheses with no measured impact. The separate local application supports authorized private Google Sheets refresh; this public demo does not connect to that private workbook.

## Run locally

Open `index.html` in a modern browser. No build or dependencies are required.

The public page preserves the original **Data source · Google Sheets** panel and **Refresh from Google Sheets** button. Clicking the button explains that live refresh requires the authorized backend; it does not simulate a successful refresh or alter the snapshot.
