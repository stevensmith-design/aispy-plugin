# AIspy (plugin edition)

**A full UX, UI and IA review from your AI crew.**

AIspy runs a professional UX/UI/IA review of a live website or app, with an optional
market-localisation layer. Give it a product; it captures the pages, extracts the design system,
researches the market and benchmarks, runs three independent review lenses, and delivers a review
report, an IA analysis, a current-vs-proposed mock of the key screen and an index page, all styled
in the reviewed product's own design system.

This is the plugin-directory edition. It holds the same skills, templates and reference examples as
the full kit, in Markdown only. It needs a browser tool that can set the viewport, run
JavaScript in the page and take screenshots.

The full kit, with its capture and checking scripts, is on GitHub:
https://github.com/stevensmith-design/aispy. If a checkout of it is in your workspace, this edition
uses its scripts.

## Use

Ask Claude for a review: "Run a UX review of https://example.com". It asks for what it needs in one
batch, with defaults, and stops for your review three times: after the report and IA analysis,
after the mock spec, and after the mock. When the review is going out to others, it then builds the
index page and the final package.

## Example prompts

- "Run a UX review of https://example.com." A full review: report, IA analysis, a
  current-vs-proposed mock of the key screen and an index page (`product-review`).
- "Review https://example.com for shoppers in Japan." The same review with the
  market-localisation layer: local research, benchmarks and conventions (`product-review`).
- "We have brand guidelines (attached). Review https://example.com against them." Uses your
  guidelines and checks the live site for drift from them (`product-review`).
- "How many pages would a UX review of https://example.com be? What should we review first?"
  Scopes the site by page type, with a table to estimate from (`review-scoping`).
- "Audit the navigation and labels of https://example.com. Where do people get lost?" An
  information-architecture review on its own (`ia-review`).

## Troubleshooting

- **It stops at the setup check.** A review needs a browser tool that can set the viewport, run
  JavaScript in the page and save screenshots (for example Claude in Chrome or a Playwright MCP
  server), and your OK to start separate agents for its independent review lenses. Connect the
  browser tool or say yes to the agents, then ask it to continue.
- **Pages behind a login.** Sign in yourself in the browser tool, then tell Claude. It never signs
  in for you, adds to a cart or enters personal or payment details.
- **It stopped and is waiting.** The three stops above are where you review the work. Reply with
  your changes, or say it's fine to go on.
- **It can't open the published examples.** It says so at the stop and judges its documents
  against the example markup and templates included in this plugin.
- **Full mode or plugin mode.** The run log says which. Full mode uses the scripts of a full kit
  checkout in your workspace; plugin mode does the same steps with your browser tool.
- **Something else:** https://github.com/stevensmith-design/aispy/issues

## Examples

`examples/mareo/` is the reference review recreated on a fictional store: the standard every run is
held to. `examples/brolga/` is a full run's output on a fictional running-shoe brand. Each document
is included as its markup (`.html.md`). To see them rendered: Mareo at
https://stevensmith.dev/aispy/example, and both packages' source at
https://github.com/stevensmith-design/aispy/tree/main/examples.

Made by Steven Smith. More at https://stevensmith.dev/aispy. MIT licence; the examples are CC BY 4.0
(see each example's `LICENSE.md`).
