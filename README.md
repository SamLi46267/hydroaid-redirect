# hydroaid-redirect

Redirects `hydroaid.cn` (and deep links via `404.html`) to [`https://aquasentry.cn/`](https://aquasentry.cn/).

## Setup

**Enable GitHub Pages only after merging [SamLi46267/HydroAid#1](https://github.com/SamLi46267/HydroAid/pull/1)** (which switches `HydroAid` from `hydroaid.cn` to `aquasentry.cn` and releases `hydroaid.cn`).

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch** → `main` / `/ (root)` → **Save**.
3. Confirm the custom domain `hydroaid.cn` is loaded from `CNAME` and passes the DNS check (HiChina DNS for `hydroaid.cn` already points to GitHub Pages).
4. Once the TLS certificate is issued, check **Enforce HTTPS**.
