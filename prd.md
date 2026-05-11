# Product requirements doc — Mixcast (MVP prototype)

**Source:** [Notion — Product requirements doc](https://www.notion.so/cursorai/Product-requirements-doc-35dda74ef0458002b5a8d5993b3f33e9)

---

> **Document status:** Approved for MVP prototype | **Version:** 1.0 | **Last updated:** 2026-05-11  
> **Owner:** Product | **Engineering constraint:** Client-only demo; **no external APIs** in MVP; all catalog data is **stubbed**.

## 1. Executive summary

**Mixcast** is a mobile-first experience that lets listeners assemble a **personal “daily mix” podcast** by picking labeled **segments** from a curated set of third-party shows. For the **public MVP prototype**, we ship a **static web demo** that proves labeling, browsing, and playlist composition using **local stub data** only.

## 2. Problem statement

Listeners subscribe to many podcasts but rarely finish full episodes; they want **only the parts that matter** (news roundup, guest interview, rant segment) without scrubbing or juggling multiple feeds.

## 3. Goals and success criteria

| **Goal** | **MVP signal** |
| --- | --- |
| Compose a custom episode from segments | User builds an ordered queue from labeled stubs in one session |
| Understand segment provenance | Each segment shows **show title**, **episode title**, **segment label**, duration |
| Ship without backend risk | **Zero network calls** for catalog/audio in MVP; offline-capable static hosting |

## 4. Non-goals (MVP)

- Real RSS ingestion, streaming licenses, or audio playback from external hosts
- Accounts, sync, recommendations, or payments
- Automated labeling / ML segment detection

## 5. Target users

- **Primary:** Heavy podcast listener who follows several shows and wants a single **linear “mix”** for commutes.
- **Secondary:** Internal reviewers validating UX for segment discovery and ordering.

## 6. Catalog scope (stubbed sources)

The MVP content model references these **illustrative feeds**; metadata and segments are **fabricated placeholders**:

- **The AI Breakdown**
- **The Bill Simmons Podcast**
- **Pardon My Take**

## 7. User stories

1. As a listener, I **browse segments by show** and see **human-readable labels** (e.g. “Tools recap”, “Celebrity interview”).
2. As a listener, I **add/remove segments** to my mix and **reorder** them.
3. As a listener, I **see total runtime** of my mix.
4. As a reviewer, I can open the **public static demo** without API keys or login.

## 8. Functional requirements

| **ID** | **Requirement** | **Priority** |
| --- | --- | --- |
| FR-1 | Display list of shows from **local stub JSON** | P0 |
| FR-2 | Each show exposes **≥3 labeled segments** with title, label, duration | P0 |
| FR-3 | **“Add to mix”** toggles membership; prevent duplicate adds | P0 |
| FR-4 | **Mix panel:** ordered list with drag-up/down or explicit move controls | P1 |
| FR-5 | **Playback:** optional stub — show “Play” as disabled or **simulate** progress locally (no real audio URL required) | P2 |
| FR-6 | **Export/share:** copy mix as plain-text summary (segment titles + order) | P2 |

## 9. Non-functional requirements

- **Hosting:** Static files only (e.g. GitHub Pages, Netlify, Vercel static export); repository **public**.
- **Privacy:** No analytics SDK required for MVP; no PII collected.
- **Performance:** First paint on mid-tier mobile **< 2s** on LTE (light bundle; no large assets).
- **Accessibility:** Semantic headings, focus states, sufficient contrast for text UI.

## 10. Information architecture (MVP)

```mermaid
flowchart LR
  subgraph catalog [Catalog]
    Shows[Shows]
    Segments[Segments]
  end
  subgraph mix [Mix builder]
    Queue[Ordered queue]
    Summary[Runtime + export]
  end
  Shows --> Segments
  Segments --> Queue
  Queue --> Summary
```

## 11. Data model (stub)

- **Show:** `id`, `title`, `network` (optional)
- **Episode:** `id`, `showId`, `title`, `publishedDate` (stub)
- **Segment:** `id`, `episodeId`, `label`, `title`, `durationSeconds`, `description` (stub)

## 12. Risks and mitigations

| **Risk** | **Mitigation** |
| --- | --- |
| Licensing for real clips | MVP uses **no real audio**; labels-only UX |
| Scope creep into recommendations | Keep **single-screen** or **two-pane** layout max |

## 13. Milestones

- **M0:** Stub dataset + static page live publicly — **this prototype**
- **M1:** Real audio hosting decision + compliance review
- **M2:** Feed ingestion (out of scope until approved)

## 14. Open questions

- Legal stance on **episode-derived segments** vs. full-episode redistribution
- Whether reorder should persist in **localStorage** for return visits
- Target platforms (web MVP vs. native shell)

## Appendix: Original one-liner brief

A mobile app that allows users to design their own podcast comprised of select “segments” from other podcasts. Label segments from each show and curate a custom podcast from **The AI Breakdown**, **Bill Simmons**, and **Pardon My Take**.
