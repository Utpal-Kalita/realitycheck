# RealityCheck

Don't trust the claim. Follow the evidence.

Paste a claim, an article URL, or a screenshot. RealityCheck splits it into separate claims, retrieves real passages from Wikipedia, PubMed and live web search (Tavily), and judges each claim only against those passages. Every quote shown is checked to be literal text from the source, otherwise it is dropped. A second review pass demotes quotes that do not directly settle the claim.

Live demo: https://realitycheck.roadsense-demo.workers.dev

## Features
- Text, URL and screenshot input (screenshots are read with Gemini vision)
- Claim extraction into atomic claims
- Verdicts: supported, partially supported, contradicted, inconclusive (inconclusive means "not enough evidence found", not "false")
- Evidence graph: claim to sources, colored by stance, every node links to the source
- Investigation replay: real recorded processing events with timings
- Shareable report link (the report is encoded in the URL, no database)

## How the AI is used
Groq (gpt-oss-120b) extracts claims and classifies passages, Gemini reads screenshots. Models never supply sources: sources come only from the retrieval step.

## Limits
Confidence shows how much evidence was found, not the probability that a claim is true. Web results vary in quality. Negative claims ("X is in Y") can come back inconclusive. Very recent news and social-only claims may not be found.

## Run it yourself
Needs a free Cloudflare account and free API keys for Groq, Gemini and Tavily.

    npm i -D wrangler
    npx wrangler secret put GROQ_API_KEY
    npx wrangler secret put GEMINI_API_KEY
    npx wrangler secret put TAVILY_API_KEY
    npx wrangler deploy

Stack: one Cloudflare Worker (src/worker.js) serving a static page (public/index.html). Free tiers only.

Built for LaunchPad Hacks. AI assistance was used in building this project.
