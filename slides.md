---

marp: true
title: Product Documentation Deck
author: Technical Writer — [23f3004267@ds.study.iitm.ac.in](mailto:23f3004267@ds.study.iitm.ac.in)
theme: custom-corporate
paginate: true
--------------

<!-- _class: lead -->

<!-- _header: **ProductX Docs v1.0** -->

<!-- _footer: © 2025 ProductX • 23f3004267@ds.study.iitm.ac.in -->

# ProductX Documentation

A maintainable, version-controlled presentation built with **Marp**.

> Edit `slides.md` → build HTML/PDF/PPTX with `marp`.

---

<style>
/* @theme custom-corporate */
:root {
  --accent: #0d6efd;
  --text: #1d2433;
  --muted: #6b7280;
}
section {
  background: #ffffff;
  color: var(--text);
  font-size: calc(1.0vw + 1.0vh + 0.2vmin);
}
h1, h2, h3 { color: var(--accent); }
section.lead h1 { font-size: 2.6em; }
code, pre { border-radius: 10px; }
blockquote { color: var(--muted); font-style: italic; }
/* Header/Footer cosmetics */
section::after {
  /* page number embellishment is handled by paginate:true; this tweaks spacing */
  margin-bottom: 1.6rem;
}
</style>

## Why Docs-as-Slides?

* Single source of truth in **git**
* Convert to **HTML**, **PDF**, **PPTX**, **images**
* Review via PRs; diff-friendly Markdown

```bash
# Build commands
marp slides.md -o dist/slides.html
marp slides.md --pdf --allow-local-files
marp slides.md --pptx
```

---

<!-- _backgroundColor: #0b1220 -->

<!-- _color: #f3f6ff -->

<!-- _header: **Architecture Overview** -->

<!-- _footer: *Internal use only* -->

# System Architecture

* Modular services
* Stable APIs
* Observability first

```mermaid
flowchart LR
  A[Client] --> B(API Gateway)
  B --> C{Auth}
  B --> D[Service A]
  B --> E[Service B]
  D --> F[(DB A)]
  E --> G[(DB B)]
```

---

<!-- Background image slide -->

![bg cover](images/hero.jpg)

<!-- _header: **Release Highlights** -->

# v1.0 Launch

* Faster onboarding
* Unified SDKs
* Expanded webhooks

> Tip: Background defined via `![bg cover](images/hero.jpg)`

---

## Usage Example (JS SDK)

```javascript
import { ProductX } from "@productx/sdk";

const client = new ProductX({ apiKey: process.env.PX_KEY });
const { id } = await client.datasets.create({ name: "Quarterly KPIs" });
console.log("Created dataset:", id);
```

---

## Configuration Matrix

| Env  | Endpoint                                             | Notes          |
| ---- | ---------------------------------------------------- | -------------- |
| Prod | [https://api.productx.com](https://api.productx.com) | SLA 99.95%     |
| Stg  | [https://stg.productx.com](https://stg.productx.com) | Canary testing |
| Dev  | [http://localhost:8080](http://localhost:8080)       | Local dev      |

---

## Algorithmic Complexity (Math)

We target *near-linear* ingestion:

Inline: \$T(n)=O(n \log n)\$ when sorting per batch.

Block:

$$
T(n) = \begin{cases}
 n & \text{amortized append} \\
 n \log n & \text{batch sort + dedupe}
\end{cases}
$$

And expected latency under M/M/1 queueing:

$\mathbb{E}[W] = \frac{\rho}{\mu - \lambda}, \qquad \rho = \frac{\lambda}{\mu},\; 0<\rho<1.$

---

## Theming via Directives

* Headers/footers per-slide using `<!-- _header -->`, `<!-- _footer -->`
* Colors and backgrounds via `<!-- _color -->`, `<!-- _backgroundColor -->`
* Custom theme (this deck): **custom-corporate**

> Email: **[23f3004267@ds.study.iitm.ac.in](mailto:23f3004267@ds.study.iitm.ac.in)**

---

## Build & Publish

```json
{
  "scripts": {
    "start": "marp -s .",
    "build": "marp slides.md -o dist/slides.html",
    "pdf": "marp slides.md --pdf --allow-local-files",
    "pptx": "marp slides.md --pptx"
  }
}
```

**GitHub Pages (HTML):** Commit `dist/slides.html` to the repo root or `docs/`, then enable Pages.

---

## Changelog & Notes

* Track releases in `CHANGELOG.md`
* Use semantic commits (feat:, fix:, docs:)
* Create preview builds in PRs

*Thanks!*
