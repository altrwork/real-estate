---
name: tampa-property-research
description: Research a Hillsborough or Pinellas County property from county appraiser records using the CRE Harness connector. Use when the user gives an address, folio, or parcel ID in the Tampa Bay area and wants ownership, assessed value, sale history, flood zone, zoning, or comps, e.g. before listing or pricing a property.
metadata:
  version: "0.1.0"
---

# Tampa property research

Uses the `cre-harness` connector (Hillsborough Property Appraiser and Pinellas County Property Appraiser rolls, plus Pasco and Polk).

1. **Resolve** the address with `lookup_property` (`address`). If it returns hits in several counties, ask which one; never pick for the user. Pass `county` when known.
2. **Facts**: the same `lookup_property` reply (owner, mailing address, land use, size, assessed/just value, homestead). Keep its `parcel_id` for every later call; if you need the record again, pass `parcel_ids` rather than re-resolving the address.
3. **History**: `sale_history` for deeds and prices. A price of $100 is a non-arm's-length transfer; do not use it as a comp. If `deal_parcels` > 1 the price covers several parcels.
4. **Site**: `site_context` with `include: ["zoning", "flood"]`; `site_imagery` (`kind: aerial`) if the user wants a visual.
5. **Value context**: `comparable_sales` for the subject.
6. Report with the `as_of` date. Anything recorded after it is missing, not zero.

If the `cre-harness` tools are unavailable, tell the user to authorize the connector (`/mcp`) and stop; don't answer parcel facts from memory.
