# GEO - citability by AI search (ChatGPT, Gemini, Perplexity, Copilot)

AI answers cite sources that are easy to lift. Optimize to be the lifted one.

## What makes a source citable

1. **Direct answer first.** The first 1-2 sentences answer the query plainly, then nuance. AI extractors take the opening.
2. **Specific, attributed stats.** "Gorilla males eat up to 22.7 kg/day (AZA manual)" beats "gorillas eat a lot".
3. **Lists, tables, steps.** Structured blocks get extracted verbatim.
4. **Entity clarity.** The channel/topic name appears in plain words near the answer ("XeroxShorty explains...") so the model can attribute it.
5. **Unique data.** Numbers or examples that exist nowhere else are the strongest citation magnet.
6. **Freshness markers.** A date on the claim ("as of Dec 2026").

## For video channels

- Description: answer the video's core question in the first two sentences, then details, then hashtags.
- Titles that phrase the question the way people ask an AI ("why does pineapple burn your mouth") get matched.
- Pinned comment: add the one-line "source" version of the answer.
- Repurpose the script into a short article or community post with the same answer-first structure - text is what AI search reads.
- On your own site (if one exists): `llms.txt` at the root, schema.org `VideoObject` for videos, `FAQPage` for Q&A blocks.

## Platform notes

- ChatGPT browses when asked; favors pages with clean structure and recent dates.
- Perplexity cites inline aggressively; short factual paragraphs win.
- Gemini leans on Google-indexed structure (headings, schema).
- Copilot/Bing: same as Gemini via Bing index.

## Audit checklist

- [ ] The video's core question is answered in the first 2 description sentences
- [ ] At least one number with a source
- [ ] Entity name (channel) in the description
- [ ] No keyword stuffing (hurts extraction)
- [ ] Content is original enough to be worth citing

Never try to "prompt-inject" AI crawlers in your content - it's not citability, it's a policy violation waiting to happen.
