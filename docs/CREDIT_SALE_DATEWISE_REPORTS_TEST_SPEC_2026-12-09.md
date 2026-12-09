# Credit Sale Date-wise Reports — Test Specification

Status: test-only specification; UI implementation and validation are pending.

## User requirement
Provide both:
1. All-party Credit Sale report for a selected From Date and To Date.
2. Single-party Credit Sale report for a selected From Date and To Date.

Both report types must provide on-screen results, Print / Save PDF, and CSV/Excel export.

## Required report logic
- Source credit sale rows only from the existing `credits` collection.
- Reuse the existing authoritative `ledgerCreditRows` de-duplication behaviour so recovery representations and duplicate business rows are not double counted.
- Use ISO date comparisons (YYYY-MM-DD) and include both boundary dates.
- Reject or clearly flag an invalid range where From Date is later than To Date.
- Keep FY selection and report period independent only where existing module conventions require; never mix FY data.

### All parties
- Show every party with activity/opening in the selected period, not only parties with a positive closing balance.
- Show opening balance as of the day before From Date, period credit sale, period payment received, and closing outstanding.
- Show period sale rows in date order with date, parchi number, party, vehicle, fuel/product, quantity, rate, and amount.
- Totals must reconcile to the sum of included party rows.

### Single party
- Show the selected party's opening balance as of the day before From Date, individual Credit Sale rows, payment-received rows, and a running balance through To Date.
- Include date, type, parchi number, vehicle, fuel, quantity, debit, credit, and balance.
- Closing outstanding = opening + period credit sales - period receipts.

## Print / export
- All-party PDF and CSV/Excel must use exactly the visible date range and all-party filter.
- Single-party PDF and CSV/Excel must use exactly the visible date range and selected party.
- Include station title, report title, party filter (where applicable), From Date, To Date, print/export timestamp, row details, and totals.
- Escape user-supplied text in HTML output; quote/escape CSV cells.
- Exports must not silently fall back to all dates or all parties.

## Safety / non-goals
- Read-only report feature only. Do not create, edit, delete, migrate, or backfill sales, payments, openings, or party records.
- Do not modify schemas, Supabase, production environment variables, production data, or cloud state.
- Keep the work on this isolated feature branch; do not merge to `main`.
- Existing Credit Sale entry, per-sale lubricant bill, Party Ledger accounting, transaction fingerprints, integrity firewall, accounting locks, and FY rules must remain unchanged.

## Validation gates
- Build and syntax checks.
- Test inclusive start/end dates and empty-range behaviour.
- Test multiple parties and multiple fuels/products.
- Test a party with opening balance, period sale, and period receipt.
- Test duplicate/recovery credit representations are not double-counted.
- Check all-party totals against the sum of included single-party figures.
- Check PDF and CSV/Excel reflect identical date/party filters and totals.
- Confirm no cloud writes and no modifications to existing business records.
