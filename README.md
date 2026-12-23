# vmessvercel fix2 — v2026.12.23-vmessvercel-fix2

## Wajib set dalam Environment Variables Vercel (jangan hantar nilai dalam chat)
- `UUID` — UUID baharu anda sendiri (format UUID penuh). Tiada default lagi; server enggan start tanpanya.
- `SUB_PATH` — min 16 aksara rawak, contoh format `sub-xxxxxxxxxxxxxxxx` (bukan `vercel`/`sub`).
- Pilihan: `NAME`, `SHOW_LOG=1`.

## Semak selepas deploy
- Buka `/__version` — mesti papar `v2026.12.23-vmessvercel-fix2`.
- Subscription hanya di `/<SUB_PATH>`; `/vercel` dan `/sub` kini 404.
- Dashboard `/` masih terbuka, tetapi ia tidak lagi auto-load config tanpa anda taip SUB_PATH sendiri. QR pihak ketiga dimatikan.

## Had platform Vercel
WebSocket di Vercel Functions terikat `maxDuration` (300s dalam vercel.json; Hobby maks 300s) — sambungan akan putus bila had itu sampai dan client perlu reconnect. Ini bukan VPS 24 jam. Semak juga peraturan penggunaan Vercel untuk proxy sebelum deploy.

## fix2
- Tambah VLESS HTTPUpgrade di `/hvless` (link `type=httpupgrade`, early data `ed=2560` disokong). XHTTP tidak ditambah.
