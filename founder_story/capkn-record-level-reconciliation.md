# The net count fell by 69. The record-level diff found 361 changes.

**Author:** Ulvi Çapkın, independent founder of CAPKN (Istanbul, Türkiye)

## The lesson behind the project

A reconciliation can pass a row-count check and still miss important changes. That was the design problem behind a small job-feed CSV audit tool I built: what can two comparable exports tell us, and what can't they tell us?

Using two public job-listing snapshots from CleanFeeds Tech Jobs Daily, we compared the same set of 21 technology companies. The earlier snapshot contained 6,657 records; the later one contained 6,588. The net difference was only -69, but the record-level comparison identified 361 differences. Across both snapshots there were 6,788 distinct records. The result is a benchmark on public data, not a customer case study, a savings claim, or proof that a vacancy closed.

## What the row count hides

A reasonable reconciliation starts with these prerequisites:

1. Establish permission, identical employer/board scope, and compatible capture times.
2. Use stable posting identifiers at the same granularity; reject duplicates and incompatible identifiers rather than silently choosing a match.
3. Independently verify completeness. An export's own row count cannot establish that the export contains all upstream records.
4. Compare keys with a full outer join or equivalent set difference, and compare tracked attributes (title and location in this example) for keys present in both snapshots.
5. Separate new, changed, unchanged, and missing-in-export records. If coverage or identity is uncertain, hold the affected records for review.

For a small synthetic demonstration, two 100-row exports can contain five missing IDs, five new IDs and ten changed locations, while the total stays at 100. An aggregate-only check would report no change. The key-based diff has 20 differences and 85 unchanged records.

The hardest design decision is how to handle ambiguous identity: even some shared IDs do not establish that all remaining IDs are stable across a migration. Title similarity is not a reliable replacement for stable posting identity. Distinguish a data observation from an action recommendation; absence from a CSV is not proof of closure, and no automatic deletion follows from it.

## Where we are now

CAPKN is a small, early-stage independent project; it has a publicly available job-feed comparison tool on Apify, but real customer impact and willingness to pay are not yet established. The approach above works independently of any particular vendor or product.

Benchmark methodology and sample: [public case study](https://ulvicapkin.pages.dev/en/capkin/benchmark/) · [offline synthetic demo and integration notes](https://github.com/ulvicapkin/capkn-job-verifier-demo). The underlying data source is CleanFeeds Tech Jobs Daily; underlying employer posting rights remain with the respective owners. No applicant or customer data is included here.
