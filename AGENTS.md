# TopTree — AGENTS.md

> [!IMPORTANT]
> This project is AUTONOMOUS. It does NOT depend on Lovable anymore
> (order of the owner, 2026-12-04): no Lovable Cloud, no Lovable AI,
> no Lovable gateway, no Lovable editor. Never edit this project via
> Lovable and never spend Lovable credit on it.
>
> Avoid rewriting published git history — force pushing, or
> rebasing/amending/squashing commits that are already pushed.

## Hosting

- Repo `bonicripto/blank-page-bloom-studio`, branch `main`.
- Served by **GitHub Pages** from `main` + `/docs` (legacy build,
  "deploy from branch"). Custom domain `toptreearvores.com`
  via `docs/CNAME`; DNS A records point to GitHub Pages
  (185.199.108–111.153) and `www` is a CNAME to
  `bonicripto.github.io`. Publishing in Lovable does NOT change
  this site. Every push to `main` rebuilds Pages automatically.

## Backend (ours, not Lovable)

- Leads (pop-up) and the admin panel talk to our own Supabase
  project (Bonibrain): `https://hnxrsalxioqxdetgmyud.supabase.co`,
  table `messages`, TopTree group. The old Lovable Cloud backend
  (`*.lovable.cloud`) died on 2026-12-03 (HTTP 530) and must
  never be pointed to again.
- No secrets in the repo. The publishable key used in the browser
  is public by design; any service key lives outside the repo.

## Rules

- Keep the site static: edit `docs/index.html` / `docs/admin.html`
  directly (plus `src/` when the Vite source is in use).
- The lead pop-up is CLOSEABLE (owner order, 2026-12-16,
  superseding the mandatory gate of 2026-12-04): an × in the
  top-right corner closes it without filling name + WhatsApp.
  Closing holds for the session; submitting holds forever.
- Never put a price on the site; the WhatsApp number is the
  conversion path.
