---
name: catalog_cross_checking
description: Use for differential catalog mining — candidate lists that must be cross-matched against known-object catalogs (astronomy surveys, genealogy records, anomaly lists). Subtract what's already known, keep a ledger of exactly what ruled each candidate in or out, and label survivors honestly. Survival is never stated as "uncatalogued."
---

# Catalog Cross-Checking

Differential catalog mining: subtract what's already known from a
candidate list, record exactly what ruled each candidate in or out, and
label survivors honestly.

## The subtraction ledger is the product

- For every candidate, record: which catalogs it was checked against,
  the match radius and epoch handling used, the nearest known object
  and its separation, and the verdict with the reason. "Survived"
  without the ledger is a vibe.
- A candidate that dies gets the killing catalog, the matched
  designation, and the separation named. Deaths are results, not
  failures.
- Survival is never "uncatalogued." It is "not in catalog X within
  radius R at epoch E," nothing stronger. Catalogs miss known objects —
  measure how often, with controls, and say so wherever survivors are
  reported.

## Epochs and units before matching

- Propagate positions to a common epoch with proper motions before any
  separation is computed. Verify propagation internally against the
  catalog's own later-epoch positions when available.
- Check units in the source, not from memory. One unit error (arcsec/yr
  vs. mas/yr) silently kills or invents every candidate.
- Validate cuts against known objects first. A cut that would have
  missed your known-object controls is wrong no matter how clean it
  looks. Recover knowns before trusting unknowns.
- Run controls through the full pipeline, including catalogs you trust.
  If a trusted catalog misses 2 of 5 controls, that miss rate belongs
  in every report of survivors.

## Labels, always

- Every candidate carries one label: proven / probable / candidate /
  refuted.
- Candidate language only in anything the user sees. No discovery
  claims, no external contact without explicit approval.
- State outstanding checks by name instead of implying completeness.
- Pre-register cuts and review criteria before analysis when the stakes
  warrant it; amend cuts only from control recovery, and record the
  amendment. Freeze blind-review criteria before the reviewer sees the
  rows.

## Query discipline

- Probe endpoint availability before designing around it; archives go
  down. A capabilities endpoint being up does not mean the service is
  queryable.
- Respect rate limits and row caps; use async jobs and server-side
  filtering where offered. A 429 is a hard stop, not a retry prompt.
- Provenance for every downloaded catalog: version, record/DOI, date
  fetched, row count.
- Empty is only empty if the raw response says so. A header with no
  rows is UNVERIFIED, never "no match." Save raw responses.
- Survival language names the completeness floor: control miss rates,
  census depth limits, mirror lags.

## Vetting order

Cheapest-kill first; stop at first death, ledger the killer. Order
checks by cost and kill rate for your domain — identity catalogs before
image blinks, image blinks before expensive follow-up. A typical stack
for a sky-survey candidate list, cheapest first:

1. Identity/resolver catalogs — a confident typed classification kills;
   an uncertain classification (a "?" type) only demotes. A nearby
   galaxy or quasar with a measured redshift, inside a few arcseconds,
   kills a stellar/substellar candidate.
2. Nearby-object censuses — including published candidate tables, where
   a "new" candidate may already be someone else's candidate. Check
   each census's stated completeness floor (distance, spectral type,
   magnitude) before treating absence as evidence.
3. Epoch image blinks — use per-epoch coadds only. Full-depth
   cumulative coadds smear moving objects and can hide or invent motion.
4. Colors and counterpart/host sanity — do the colors fit the claimed
   class, and is there a brighter host or companion that explains it?
5. Chance alignment last — estimate how often an unrelated object
   would land this close by accident, and ledger the number.

Subset and release traps:

- Absence from a subset table is not absence from the survey; check
  the fuller source table before claiming no counterpart.
- Identifiers often do not carry across data releases. Re-match by
  position (propagated to the new release's reference epoch), never
  by assuming an old ID persists.
- Missing values (proper motion, parallax, classification) are often
  consolidation or pipeline gaps, not evidence about the object.
- Record quality flags even when clean — signal-to-noise, motion
  significance, astrometric fit quality, error ratios — so a later
  reader can tell "checked and clean" from "never looked."

## Where it transfers

- Genealogy: same shape — subtract tree-copy noise, ledger per
  ancestor, proven/probable/candidate/refuted per link.
- Any anomaly list: classifier ranks, human blinks, expert confirms.
  Base rates keep it honest; most flagged anomalies are discarded on
  inspection, and the ledger should show that.
