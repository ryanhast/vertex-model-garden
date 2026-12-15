# Vertex AI Model Garden — a design study

An unsolicited redesign exploration of Google Cloud's [Vertex AI Model Garden](https://cloud.google.com/model-garden) landing page. Seven static HTML mockups, each a different answer to the same question:

> **If you had 200+ foundation models from a dozen providers to show, how would you let someone find the one they need?**

**Live:** [ryanhast.github.io/vertex-model-garden](https://ryanhast.github.io/vertex-model-garden/)

**Not affiliated with Google.** Vertex AI, Model Garden, Gemini, and the model/provider names in these mockups are trademarks of their respective owners, used here only to illustrate the problem space. The data in each card is placeholder; nothing here is official.

![Sage palette — chips + featured hero](docs/screenshots/01-model-garden.png)

## The seven variants

Each explores a different information architecture. They all share the same corpus — Gemini, Claude, Imagen, Veo, Chirp, Llama, Mistral — but surface it differently.

### 1. Chips + featured hero (sage) — [`index.html`](index.html)

Modality chips (All / Text + code / Image / Video / Audio / Multimodal / Embeddings) above a cards grid. The first card is given 2× the real-estate as "featured." Serif display face (Fraunces), Material Design 3 token system, sage-green source color. This is the one served at the root.

### 2. Chips + icon hero (blue) — [`vertex-model-garden.html`](vertex-model-garden.html)

![Blue palette with modality icon strip](docs/screenshots/02-garden-blue.png)

Same architecture as #1, but the featured card's hero shows the model's **modalities as icons** (text / image / video / code) rather than a flat colored band. Right rail adds `214 Models · 8 Providers · < 10ms p50 latency` as live metrics. Switcher for Grid / List view and a Featured / Name A–Z / Provider sort.

### 3. Use-case first — [`vertex-model-garden-google.html`](vertex-model-garden-google.html)

![Nine pastel use-case cards above the model grid](docs/screenshots/03-use-cases.png)

Leads with nine pastel cards — *Code generation*, *RAG / retrieval*, *Customer support*, *Document processing*, *AI agents*, *Content generation*, *Data analysis*, *Image & video*, *Fine-tuning* — and tucks the full model grid below. The bet: most people don't come knowing a model, they come knowing a job.

### 4. Filter-first — [`vertex-model-filterbased.html`](vertex-model-filterbased.html)

![Faceted filter rail on the left, grid on the right](docs/screenshots/04-filter-based.png)

Classic faceted search. Left rail holds every filter at once: modality chips, parameter size (segmented control), context window and input cost (dual-slider ranges), provider, and capability chips (open weights, fine-tuning). For the sub-group who knows what they want and wants to say it in filters, not words.

### 5. Recency-first — [`vertex-model-latest.html`](vertex-model-latest.html)

![Latest releases strip above the grid](docs/screenshots/05-latest-releases.png)

Leads with a *Latest releases* strip (Gemini 2.5 Pro, Claude 3.7 Sonnet, Llama 3.3 70B, Gemini 2.0 Flash, Imagen 4, Mistral Large 2) with "released N days ago" timestamps and a one-line *what's new*. Everything else lives below. The bet: for a fast-moving field, "what's new" is a better entry than "what's good."

### 6. Intent-first entry — [`vertex-ai.html`](vertex-ai.html)

![Full-bleed intent-chip hero: 'What are you trying to build?'](docs/screenshots/06-intent-entry.png)

Not a Model Garden at all — a step *above* it. The whole hero is one question: **"What are you trying to build?"** with six intent chips (*I'm building a chatbot* / *working with images or video* / *analyzing documents* / *fine-tuning a model* / *building an AI agent* / *running evals*). Click one, get the right model + the right code, no browsing required. Rejects the premise that a garden is the right metaphor.

### 7. Component options — [`usecase-mockups.html`](usecase-mockups.html)

![Side-by-side mockups: icon mosaic vs. text list with hover reveal](docs/screenshots/07-usecase-mockups.png)

A tighter side-by-side for a single sub-decision: **how should the use-case entry render?** Four options on one page (icon mosaic, image tiles, text list with hover reveal, etc.) for a design review.

## Common language

Every variant uses:
- **Material Design 3** tokens (MD color system, elevation scale, shape scale) via [`@material/web`](https://github.com/material-components/material-web).
- **Fraunces** for display type, **Google Sans Text** for body, **Google Sans Mono** for code — the actual Google Cloud marketing typography.
- One consolidated palette per variant, derived from a single "source color" using MD3's tonal palette rules.
- The same seven provider colors (Google blue, Anthropic orange, Meta blue, Mistral yellow, Cohere forest, AI21 lavender, Stability purple) across every variant for continuity.

## Run it

No build, no dependencies:

```bash
python3 -m http.server 4568
# then open http://localhost:4568/
```

Or open any of the `.html` files directly — they all pull Material Web and the Google fonts from CDNs.

The three `serve-*.mjs` files are tiny single-file Node servers that pin specific mockups to specific ports — convenient during review sessions when you want `localhost:5184` to always serve the same variant.

## License

MIT. See [LICENSE](LICENSE).
