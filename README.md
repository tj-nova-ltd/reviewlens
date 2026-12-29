<p align="center"><img src="./assets/banner.png" alt="ReviewLens banner" width="100%" /></p>

# ReviewLens

> **Turn hundreds of messy product or app reviews into prioritized complaint clusters, wish-list requests, and star-rating impact scores — 100% locally in your browser.**

[![Live Free App](https://img.shields.io/badge/Live_App-Use_Free_in_Browser-10b981)](https://tj-nova-ltd.github.io/reviewlens/)
[![CI](https://github.com/tj-nova-ltd/reviewlens/actions/workflows/ci.yml/badge.svg)](https://github.com/tj-nova-ltd/reviewlens/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-0f766e.svg)](./LICENSE)
[![Zero Upload](https://img.shields.io/badge/Privacy-0_Bytes_Uploaded-2563eb)](#privacy-guarantee)

---

## Use It Right Now (100% Free, Zero Sign-Up)

Open the live browser app: **[https://tj-nova-ltd.github.io/reviewlens/](https://tj-nova-ltd.github.io/reviewlens/)**

Or clone this repository and open `index.html` directly offline.

## Key Capabilities

- Auto-parses CSV exports (with or without headers) or pasted raw review text.
- Clusters recurring customer complaints, praise themes, and explicit `'I wish...'` feature requests.
- Calculates exact star-rating drag per complaint category so product teams fix what hurts ratings most.
- Backed by 88 deterministic unit assertions (`node test.mjs`).

## Privacy Guarantee

All parsing and mathematical modeling execute strictly inside your browser's local memory. **Zero CSVs, zero business numbers, and zero personal inputs ever leave your device.**

## Automated Verification

```bash
node test.mjs
```

## License

MIT License — Copyright (c) 2026 [TJ NOVA LTD](https://tjnovaltd.com). Free forever for personal and commercial use. See [`LICENSE`](./LICENSE).
