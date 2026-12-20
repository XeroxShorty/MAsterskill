# Keyword research and clustering

## Goal

Not "a keyword list" - a map: cluster -> intent -> one target (short or playlist or page).

## Workflow

1. **Seeds** - 3-8 phrases from the topic, the mechanism's plain name, the pain ("why does X hurt"), and the search phrasing people actually type.
2. **Expand** - YouTube search autocomplete (type the seed + a-z), related videos' titles, and - if DataForSEO creds exist - real volume/CPC data via its API. Never buy the same data twice within 30 days.
3. **Normalize** - lowercase, dedupe, strip brand words that don't apply.
4. **Cluster by intent** - same SERP intent and similar ranking pages belong together; similar wording is NOT enough. Typical buckets: what-is / why-does / how-does / myth-checking / comparison.
5. **Validate borderline clusters** - check 2-3 SERP results per cluster: if the same kind of video ranks for both terms, merge; if the result type differs (explainer vs vlog), split.
6. **Map** - each cluster gets one target: an existing video to update (title/description), a new Short, or "later". Flag cannibalization: two of your videos chasing the same query means one must be re-targeted.
7. **Record** - cluster | primary keyword | intent | target | priority. Keep the map next to the channel notes.

## Guardrails

- Don't over-cluster tiny sets (<10 terms = a simple map).
- Don't chase volume alone; a mid-volume term with clear intent beats a huge vague one.
- For Shorts, the "search" is often autocomplete + the feed's interest graph; titles still matter most.
- Local/geo terms only when the content is actually local.
