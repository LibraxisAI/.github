# `.github`

GitHub organization profile repository for [LibraxisAI](https://github.com/LibraxisAI).

GitHub renders [`profile/README.md`](profile/README.md) as the public org landing page at <https://github.com/LibraxisAI>.

## Layout

```
.github/
├── profile/
│   ├── README.md          ← rendered as the org landing page
│   └── assets/
│       ├── hero.png       ← landing hero (1600×1280)
│       ├── hero-2x.png    ← Retina landing hero (3200×2560)
│       ├── og.svg         ← 1200×630 social/Open Graph card
│       ├── monogram.svg   ← 1000×1000 square emblem
│       ├── stack-diagram.svg
│       └── timeline.svg
├── CODE_OF_CONDUCT.md     ← org-wide conduct, fallback for all repos
├── SECURITY.md            ← security reporting, fallback for all repos
└── LICENSE                ← MIT for *this* repo; per-repo licenses inside each product
```

## Editing

Files such as `CODE_OF_CONDUCT.md`, `SECURITY.md`, `ISSUE_TEMPLATE/`, and `PULL_REQUEST_TEMPLATE.md` in this repo act as **organization-wide defaults** for every repo that does not define its own. Update with care.

The `profile/` path is mandated by GitHub's org-profile convention — moving it breaks the landing.

---

© 2024–2026 LibraxisAI
