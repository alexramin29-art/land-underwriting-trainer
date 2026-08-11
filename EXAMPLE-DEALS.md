# Finding deals to practice on

The hard part of this exercise isn't the math. It's finding a transaction where **both sides of the trade are public** — what the sponsor paid and what they sold for. That constraint eliminates most deals you'll read about, and learning to work around it is a real skill.

## What qualifies

A deal works for this framework if all four are true:

1. A sponsor **bought raw or underutilized land** — not an income-producing building
2. They **changed its legal status** — rezoning, entitlement, special use permit, or a secured utility position
3. They **sold without building** — no vertical construction, no horizontal site work beyond studies
4. **Both prices are findable**, even approximately

If the sponsor built anything or collected rent during the hold, use a different model.

## Where to look

**County deed transfer reports.** The single best source, and underused. Many counties publish monthly lists of recorded sales with parties and prices. This gives you both sides of the trade from a primary record rather than a journalist's paraphrase. Counties in Virginia, Texas, Georgia, Ohio, and Arizona are generally accessible.

**Planning commission and board agendas.** Where you find the binary event — the rezoning application, the hearing date, the vote. Minutes often name the applicant entity, which you can then search against deed records. Also where you'll find proffers and conditions attached to approval, which are real costs.

**Local business journals and Bisnow.** They cover land trades that the large paywalled databases bury, and they often report the sale price and the buyer. Usually give you the exit but not the acquisition — pair with deed records.

**County assessor land-use values.** Where you find the raw agricultural comp for the downside case. Many states have preferential assessment programs for farmland that publish per-acre use values by county, which gives you a defensible floor.

**Broker press releases.** Cushman & Wakefield, JLL, CBRE, and regional firms announce land sales they brokered, often with acreage and price. Treat as a secondary source and try to confirm against a deed record.

## Markets worth hunting in

Active land entitlement markets as of 2026, where the paper trail tends to be good:

- **Northern and Central Virginia** — the deepest data center land market in the country, with genuinely open county records
- **Central Ohio** — heavy data center and advanced manufacturing activity around Columbus
- **Phoenix metro** — data centers, semiconductors, and large-lot residential
- **North Texas** — industrial and data center land moving constantly
- **Atlanta exurbs** — logistics and data center assemblies
- **Rural Indiana and Illinois** — solar and battery storage aggregation, a very different cost profile worth trying

## Verified example

### Peterson Companies → STACK Infrastructure

| Field | Value |
|---|---|
| Site | Stafford County, Virginia |
| Acreage | ~504 |
| Acquisition | ~$32.25M, assembled across 2023–24 |
| Binary event | Board of Supervisors rezoning A-1 → M-1, September 2024 |
| Exit | ~$302.3M, January 2025 |
| Buyer | STACK Infrastructure (SI NVA07A LLC) |
| Hold | ~2.0 years |
| Raw land comp | Needs sourcing — placeholder $20,000/acre |
| Pre-dev estimate | ~$17,262/acre (reconstruction, not actual) |

Preloaded in the tool as the worked example. Note the rezoning application covered about 524 acres while the sale conveyed about 504 — a discrepancy worth footnoting rather than smoothing over, and a good habit to build early.

## Contributing a deal

Pull requests welcome. A deal entry needs:

- All fields in the table above, or an honest blank
- **A source for each price** — link or citation, ideally a primary record
- A note on anything ambiguous: acreage discrepancies, staged closings, proffers or conditions attached to approval, whether the buyer or seller absorbed them

Deals with a sourced raw land comp are especially valuable, since that's the input most people can't find and the one the breakeven probability depends on entirely.

## A note on the pre-development line

Sponsor entitlement spend is essentially never public. Every deal you model will need an estimate here, and the honest move is to say so, range it, and show in sensitivity that it barely moves the answer.

Rough starting benchmarks, all needing local adjustment:

| Product type | Pre-development $/acre |
|---|---|
| Large-acreage industrial / data center | $10,000 – $25,000 |
| Master-planned residential | $6,000 – $15,000 |
| Solar and battery aggregation | $3,000 – $10,000 |
| Urban infill entitlement | $75,000 – $200,000+ |

Do **not** use "land development cost per acre" figures you find online. Those typically run $50,000–$200,000/acre and include grading, roads, drainage, and utility installation — horizontal construction that a pure entitlement play never performs. Always check whether a benchmark includes scope your deal doesn't have. It's the most common way this model gets blown up.
