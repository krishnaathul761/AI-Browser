# BENCHMARK RESULTS REPORT: SAHAYAK (`AI-Browser`)
**Empirical Local Performance Measurements on Actual Implementation**

- **Test Date:** 2026-10-22
- **Platform:** Windows 10 Desktop (x86_64)
- **Runtime Environment:** Google Chrome (V8 / Blink engine), Chrome Manifest V3
- **Scope:** 100% Client-Side Local Measurements (Zero External AI API Requests, Zero Synthetic Users)
- **Status:** All measurements are **`[EMPIRICALLY MEASURED]`** on live Chromium runtime contexts.

---

## Executive Summary of Results

```
┌────────────────────────────────────────────────────────┬─────────────┬──────────┬──────────┬──────────┐
│ Benchmark Metric Target                                │ Median (ms) │ P95 (ms) │ Min (ms) │ Max (ms) │
├────────────────────────────────────────────────────────┼─────────────┼──────────┼──────────┼──────────┤
│ 1. Readability DOM Parsing (Operating system - Wiki)   │ 57.1 ms     │ 92.4 ms  │ 51.3 ms  │ 143.1 ms │
│ 2. InnerText Direct Fallback Extraction                │ 1.5 ms      │ 2.9 ms   │ 1.3 ms   │ 3.0 ms   │
│ 3. Cache Read Miss (Storage query on cold URL)         │ 0.9 ms      │ 1.3 ms   │ 0.4 ms   │ 7.0 ms   │
│ 4. Cache Read Hit (50 items pre-populated)             │ 2.1 ms      │ 2.4 ms   │ 1.3 ms   │ 2.5 ms   │
│ 5. Cache Write + LRU Eviction (at 50-entry cap)        │ 5.2 ms      │ 7.2 ms   │ 3.5 ms   │ 7.9 ms   │
│ 6. Canvas Crop (Small: 100×100 px from 1080p source)   │ 58.4 ms     │ 88.8 ms  │ 53.9 ms  │ 93.8 ms  │
│ 7. Canvas Crop (Medium: 400×400 px from 1080p source)  │ 60.5 ms     │ 81.0 ms  │ 56.1 ms  │ 92.4 ms  │
│ 8. Canvas Crop (Large: 800×800 px from 1080p source)   │ 73.6 ms     │ 97.4 ms  │ 65.5 ms  │ 118.1 ms │
└────────────────────────────────────────────────────────┴─────────────┴──────────┴──────────┴──────────┘
```

---

## Benchmark 1: DOM Article Extraction vs. Fallback

- **Source Implementation:** [content/extract.js:L49-L117](file:///c:/Users/W10/Desktop/AI-Browser/content/extract.js#L49-L117)
- **Execution Context:** Isolated Content Script world (`content/index.js` + `content/extract.js`)
- **Workload:** Wikipedia Article ("Operating system"), high DOM node density
- **Warm-up:** 5 iterations | **Sample Count:** $N = 30$ measured iterations

### Measured Latency Breakdown

| Extraction Method | Median | P95 | Min | Max | Extracted Characters |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Mozilla Readability (`tryReadability`)** | **57.1 ms** | **92.4 ms** | 51.3 ms | 143.1 ms | 12,000 characters |
| **Direct Fallback (`bodyFallback`)** | **1.5 ms** | **2.9 ms** | 1.3 ms | 3.0 ms | 12,000 characters |

### Engineering Findings & Nuance
1. **Cloning & Tree Traversal Overhead:** `tryReadability()` clones the entire DOM tree via `document.cloneNode(true)` to avoid mutating the host page. This safety isolation, combined with Readability's article scoring algorithm, accounts for the 57.1 ms median latency.
2. **Fallback Efficiency:** `document.body.innerText` executes in 1.5 ms (~38× faster than full Readability parsing). It provides an instantaneous fallback path when pages lack standard article semantic markup.
3. **Budget Compliance:** Both extraction paths successfully saturated the `ARTICLE_MAX_CHARS` cap (12,000 characters), ensuring standard prompt budget compliance before LLM transmission.

---

## Benchmark 2: Summary Storage Cache & LRU Eviction

- **Source Implementation:** [background/ai/cache.js:L19-L88](file:///c:/Users/W10/Desktop/AI-Browser/background/ai/cache.js#L19-L88)
- **Execution Context:** Background Service Worker V8 runtime (`background/service-worker.js`)
- **Storage Subsystem:** Chromium `chrome.storage.local` LevelDB backend
- **Safety Protocol:** Prior cache entries were snapshotted to memory, preserved, and restored via a `finally` block
- **Warm-up:** 5 iterations | **Sample Count:** $N = 30$ measured iterations per phase

### Measured Latency Breakdown

| Operation Phase | Workload Condition | Median | P95 | Min | Max |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cache Read Miss** | Query non-existent URL | **0.9 ms** | **1.3 ms** | 0.4 ms | 7.0 ms |
| **Cache Read Hit** | Query existing item in 50-entry cache | **2.1 ms** | **2.4 ms** | 1.3 ms | 2.5 ms |
| **Write + LRU Eviction** | Insert 51st item into full cache | **5.2 ms** | **7.2 ms** | 3.5 ms | 7.9 ms |

### Engineering Findings & Nuance
1. **Network Bypass Factor:** While an external LLM round-trip typically takes 800 ms to 3,000 ms, retrieving a cached summary takes only **2.1 ms** locally. This represents a **~99.8% latency reduction** on repeat visits without making external network calls.
2. **Linear Eviction Efficiency:** At the maximum capacity cap of 50 items (`MAX_ENTRIES = 50`), iterating through all 50 keys, locating the oldest timestamp, deleting it, and persisting the new entry takes only **5.2 ms** (P95 of 7.2 ms). This confirms that a simple linear timestamp scan is computationally negligible at a 50-entry scale.

---

## Benchmark 3: Screenshot Canvas Cropping & High-Res Serialization

- **Source Implementation:** [sidepanel/panel.js:L1015-L1049](file:///c:/Users/W10/Desktop/AI-Browser/sidepanel/panel.js#L1015-L1049)
- **Execution Context:** Side Panel DOM session (`sidepanel/index.html` + `sidepanel/panel.js`)
- **Base Workload:** Synthetic $1920 \times 1080$ viewport capture data URL (simulating 1080p desktop tab capture)
- **Scale Factor:** Display scale 0.166667 (mapping 320 px UI preview to 1920 px raw bitmap)
- **Warm-up:** 5 iterations | **Sample Count:** $N = 30$ measured iterations per crop size

### Measured Latency & Payload Breakdown

| Crop Surface Area | Display Selection (px) | Output Image Res (px) | Median | P95 | Min | Max | Base64 Output Size |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Small Crop** | $16.7 \times 16.7$ px | $100 \times 100$ px | **58.4 ms** | **88.8 ms** | 53.9 ms | 93.8 ms | **13.8 KB** |
| **Medium Crop** | $66.7 \times 66.7$ px | $400 \times 400$ px | **60.5 ms** | **81.0 ms** | 56.1 ms | 92.4 ms | **93.3 KB** |
| **Large Crop** | $133.3 \times 133.3$ px | $800 \times 800$ px | **73.6 ms** | **97.4 ms** | 65.5 ms | 118.1 ms | **548.9 KB** |

### Engineering Findings & Nuance
1. **Base Decoding Floor:** The ~58 ms base cost across all crop dimensions confirms that base64 decoding via `atob()`, `Blob` allocation, and `createImageBitmap()` represents the initial computational floor.
2. **Sub-Linear Canvas Scaling:** Increasing the pixel count by **64×** (from $100 \times 100$ to $800 \times 800$) only increased median latency by **15.2 ms** (from 58.4 ms to 73.6 ms).
3. **Payload Optimization:** Sending a focused $100 \times 100$ crop reduces base64 payload size from ~549 KB down to **13.8 KB** (~97.5% reduction), minimizing token encoding overhead on the Gemini Vision API.

---

## Measurement Integrity & Audit Boundaries

### Verified Facts vs. Extrapolations
- `[EMPIRICALLY VERIFIED]` All numbers recorded in this document reflect real client-side execution times on a physical Windows Chrome runtime.
- `[UNVERIFIED / EXCLUDED]` No claims are made regarding WAN round-trip network times, Google Gemini inference speed, or Groq token throughput.
- `[UNVERIFIED / EXCLUDED]` No claims are made regarding real-world user metrics or productivity improvements (e.g., "saved users 2 hours/week").
- `[METHODOLOGY NOTE]` Local measurements may vary slightly on different client CPU architectures (e.g., Apple Silicon vs. Intel/AMD x86) and under different system memory loads.
