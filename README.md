# Land Entitlement Underwriting Trainer

A browser tool that teaches you to underwrite pre-development land deals — the trade where a sponsor buys raw ground, spends two or three years converting it into something legally buildable, and sells it before pouring any concrete.

You bring a real deal. It walks you through building a fourteen-row exhibit in Excel, one cell at a time, explaining both the deal logic and the Excel mechanics. You finish with a number most analysts never calculate: **the probability of approval at which the sponsor's bet broke even.**

**[→ Open the tool](https://alexramin29-art.github.io/land-underwriting-trainer/)**

No install, no account, no data leaves your browser.

---

## Why this exists

Modeling courses teach stabilized acquisitions and development pro formas. Almost nobody teaches the land entitlement play, even though it produces some of the highest returns in real estate and turns on a genuinely different kind of thinking.

The insight the tool is built around: **pre-development is an options business, not a spread business.** The sponsor isn't betting that land appreciates. They're buying a call option on a zoning vote — capped downside, uncapped upside, resolved by one binary decision on a known date. Once you frame it that way, the interesting question stops being *what return did they make* and becomes *what odds did they need*.

That question has a number attached, and the tool exists to teach you to find it.

## What it covers

| Section | Rows | What you build |
|---|---|---|
| I — Transaction basis | 8–12 | Acreage, land cost, entry $/acre, pre-development spend, total basis |
| II — Exit and returns | 15–20 | Exit price, exit $/acre, gross land multiple, equity multiple, hold, annualized return |
| III — Entitlement risk | 23–25 | Residual land value if denied, loss if denied, breakeven probability |
| IV — Sensitivity | 27–30 | Equity multiple across the pre-development cost range |

Plus a setup step for sheet structure and a finishing step for footnotes and print layout.

Each of the seventeen steps gives you three things: why the input matters to the deal, what it drives mechanically, and the Excel craft — number formats, absolute references, the traps that produce wrong answers with no error message.

## Scope

**Works for** any buy-raw → entitle → sell trade: data center land assemblies, industrial and logistics rezonings, master-planned residential entitlement, solar and battery site aggregation.

**Does not work for** stabilized acquisitions, value-add repositioning, build-to-hold development, or anything priced off NOI and a cap rate. Those returns come substantially from income during the hold, and this model has no machinery for it.

The distinction matters more than it sounds. Feed a stabilized office purchase into this framework and it returns a plausible-looking multiple that silently ignores five years of rent. **A tool that fails loudly is safe; a tool that fails plausibly is dangerous** — which is why the scope gate is the first thing on the screen.

The clean test: *did the sponsor collect meaningful income during the hold?* If yes, you need a periodic cash flow model instead.

## What you need to bring

Six required inputs — acreage, both prices, and the hold period — plus four optional ones that make the walkthrough specific to your deal.

The real constraint is that **both sides of the trade must be public.** That's rarer than it sounds and it's the actual filter on which deals you can practice with. County deed transfer reports are the best source; local business journals and planning commission minutes fill in the rest. See [EXAMPLE-DEALS.md](EXAMPLE-DEALS.md) for where to hunt and what qualifies.

## The worked example

The tool ships with the Peterson Companies → STACK Infrastructure transaction preloaded. Peterson assembled roughly 504 acres in Stafford County, Virginia for about $32.25M across 2023–24, secured a rezoning from agricultural to light industrial in September 2024, and sold the entitled site to STACK in January 2025 for about $302.3M.

Run it and you get a 9.37x gross land multiple, a 7.38x equity multiple once manufacturing cost is loaded in, and a breakeven probability near 11%. Peterson needed roughly a one-in-nine chance of the rezoning passing to justify the bet, in a county actively recruiting the use while its neighbours closed the door. That gap is the pre-development premium.

**The pre-development cost figure is a reconstruction, not Peterson's actual spend**, which is private and always will be. It's benchmarked at roughly $17,000 per acre against entitlement soft-cost ranges and shown across a sensitivity band. Everything else traces to public record.

## Method notes

Three simplifications, disclosed here and in the tool's own footnotes:

1. **Basis is treated as deployed at acquisition.** Real assemblages are staged, so this understates the return. Conservative direction, deliberately.
2. **The output is an annualized return, not an IRR.** An IRR requires dated cash flows; the timing is collapsed here on purpose. Calling it an IRR would be wrong.
3. **Full basis is assumed sunk before the approval vote.** Close to true — almost all entitlement spend happens before approval, not after.

## Running it locally

It's one self-contained HTML file with no build step and no dependencies.

```bash
git clone https://github.com/alexramin29-art/land-underwriting-trainer.git
cd land-underwriting-trainer
open index.html
```

Or drag `index.html` into any browser.

## Contributing

Useful contributions, roughly in order of value:

- **Verified deals** for `EXAMPLE-DEALS.md` — both sides public, with sources
- **Better regional benchmarks** for entitlement soft costs, cited
- **Corrections** to any figure or claim, with a source

Open an issue or a pull request.

## Credits and disclosure

Built by [Alexander Ramin](https://www.linkedin.com/in/aramin/) while researching AI data center development. The underwriting model, the teaching sequence, and the analytical framing are mine; the interface was built with AI assistance.

This is a learning tool. It is not investment advice, and the figures in the worked example are a reconstruction from public sources rather than any sponsor's actual financials.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, teach with it.
