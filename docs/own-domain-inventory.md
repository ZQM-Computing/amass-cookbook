# Own-domain inventory with Amass

This page describes a defensive operating pattern for Amass: passive subdomain enumeration and graph-style relationship output for a domain the operator owns. It is
written for operators reviewing their own attack surface. It does not describe
how to investigate, probe, or collect information about systems belonging to
anyone else, and every example identifier in this cookbook is synthetic, using
reserved example domains and documentation address ranges.

## Authorization and scope record

Before any run, write down the scope in a record that a reviewer can audit
later. Name the assets in scope by identifier, the person or team that owns
them, the approver who authorized the review, the date range in which the
review may run, and the question the review is meant to answer. Authorization
to review one domain or address range does not extend to a subsidiary, a
vendor, a customer, or a similarly named organization; each needs its own
record. If ownership of an identifier cannot be established from the asset
register, registrar account, or cloud account, leave it out of scope until it
can. Keep the scope record with the results, because findings without their
authorization context cannot be shared, retained, or defended later.

## Building the own-asset inventory

Start from the authoritative DNS zone export, registrar account, and certificate inventory for the owned domain, then compare passive discoveries against that baseline. Record each name with its source, first-seen and last-seen dates, resolving status at review time, and the accountable owner inside the organization. Names that resolve to shared hosting or a content-delivery provider still belong in the inventory when the organization controls the DNS record, because the record itself is part of the attack surface even when the destination is operated by a vendor.

## Rate limits and source etiquette

Public sources and APIs are shared infrastructure with published limits.
Configure conservative request rates, honor provider quotas and terms, cache
results instead of re-querying, and stop when a source signals throttling
rather than retrying aggressively. API keys belong in the operator's secret
store, never in this repository, in shell history shared with others, or in
result files; record only that a keyed source was enabled and who owns the
key. Schedule recurring reviews at a cadence the sources can sustain, and
prefer a complete review of a narrow scope over a partial sweep of everything.

## Data handling and retention

Results describe the organization's own exposure, which makes them sensitive
even though every input was public. Store them with access limited to the
teams that own the findings, encrypt them at rest where the platform supports
it, and set a retention period tied to the review cadence: long enough to diff
against the next review and to prove a finding was remediated, short enough
that stale inventories do not accumulate. Redact personal data that is not
needed for remediation before sharing summaries, and never publish raw result
files. When retention expires, delete results and the scope record together,
or archive both under the same access rules as incident records.

## Validation against known assets

Seed validation with a small set of names already known to exist, including the apex and one deliberately retired name that should no longer resolve. A healthy run rediscovers the known active names, does not resurrect the retired name as current, and produces output that the offline normalization pattern in this cookbook can parse line by line. Treat a run that returns only the apex as incomplete until source availability and runtime are checked, since passive collection can be slow and output may arrive late.

## False-positive triage

Historical certificate-transparency entries, stale third-party datasets, wildcard records, and names created for a single campaign commonly appear as false positives. Triage each candidate into confirmed-owned, vendor-managed, retired, or not-ours, and keep the evidence for that decision. Never delete a candidate silently: a name judged not-ours today is useful context when the same name reappears next quarter.

## Failure modes

Passive sources time out, require keys that are absent, or change their response format; long runs finish with partial coverage; and graph output can merge distinct names that share infrastructure. Record which sources were enabled, which failed, the tool version, and the elapsed time so that two inventories can be compared honestly rather than assumed equivalent.

## Reporting

Report findings as inventory deltas with owners and dates: what is newly
visible, what disappeared, what remains unexplained, and what was confirmed
expected. State coverage honestly, including sources that failed, quotas that
truncated results, and scopes that were excluded. A short report that a
service owner can act on is worth more than a raw dump, and every unexplained
item should leave the review with a named owner and a follow-up date. Close
the loop by re-running the same scope after remediation and recording that
the finding is gone, rather than assuming the fix worked.
