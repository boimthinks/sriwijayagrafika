# AGENTS.md — Sriwijaya Grafika (Astro SSG)

## Aturan Komunikasi
- **Bahasa**: Selalu gunakan Bahasa Indonesia dalam semua respon, pesan, dan percakapan tanpa terkecuali.

## Akses Data
- **SUMBER-PENGETAHUAN.md** (di root project) wajib dibaca untuk data fakta brand, layanan, portofolio, liputan media, aturan menulis, dan daftar artikel terbit.
- **RENCANA-ARTIKEL-HARIAN.md** (di root project) berisi antrean topik harian pilar reklame utama (Huruf Timbul, Neon Box, Rambu K3, Billboard).
- **RENCANA-ARTIKEL-CUTTING.md** (di root project) berisi antrean topik harian pilar workshop Cutting Plat & Laser CNC (Fiber Laser Logam, CNC Router ACP/Kayu, Plat Motif Pagar, Laser CO2 Akrilik, dan Target Daerah Sumsel).
- **KEYWORD-CUTTING-PLAT.md** (di root project) berisi bank kata kunci lengkap untuk jasa cutting plat & CNC.
- **HARGA-CUTTING-PLAT.md** (di root project) berisi struktur tarif, batas ketebalan, dan parameter biaya cutting.
- **Data layanan**: `src/content/layanan/*.md`.
- **Data blog**: `src/content/blog/**/*.md`.
- **Data cutting**: `src/content/cutting/*.md`.

## Skill Riset & Penulisan
- **Alur Kolaborasi Dua Skill**:
  1. **Riset & Arsitektur Konten**: Gunakan skill **`pakar-entity-seo`** untuk mengekstrak keyword, memetakan entitas semantik (Knowledge Graph / Schema.org), dan menyusun outline E-E-A-T berbasis konteks lokal Sumsel/Palembang sebelum penulisan.
  2. **Penulisan Final**: Gunakan skill **`penulis-ahli`** yang menerima input hasil riset dari `pakar-entity-seo` untuk menghasilkan artikel akhir (humanizer, SEO/GEO 2026, konten non-komoditas, dan validasi frontmatter Zod).
- **Alur Pertanyaan "Buat artikel apa kita hari ini?"**:
  - Jika pengguna bertanya seperti "buat artikel apa kita hari ini?", "artikel apa hari ini?", atau "jadwal artikel hari ini", AI **WAJIB** membaca KEDUA file rencana artikel:
    1. `RENCANA-ARTIKEL-HARIAN.md` (Pilar Reklame: Huruf Timbul, Neon Box, Rambu K3)
    2. `RENCANA-ARTIKEL-CUTTING.md` (Pilar Fabrikasi: Fiber Laser Plat, CNC Router ACP, Pagar Motif, Akrilik)
  - Ambil antrean teratas yang statusnya masih `[ ] Belum Ditulis` dari masing-masing file tersebut, lalu sajikan **2 Pilihan Rekomendasi Seimbang** kepada pengguna:
    - **Pilihan 1 (Pilar Reklame Sriwijaya Grafika)**: Target pilar (misal `/layanan/huruf-timbul/` atau `/layanan/rambu-rambu/`), Judul Kartu, Title SEO, Target Keyword, dan Lokasi output (`src/content/blog/<topik>/<slug>.md`).
    - **Pilihan 2 (Pilar Cutting Plat & CNC Laser)**: Target pilar (`/cutting-plat/`), Kategori Mesin/Material (misal Fiber Laser, CNC Router ACP, Plat Motif), Judul Kartu, Title SEO, Target Keyword, dan Lokasi output (`src/content/cutting/<slug>.md`).
  - Berikan ringkasan singkat dan tanyakan pengguna: *"Mau memproses artikel Reklame (Pilihan 1) atau artikel Cutting Plat (Pilihan 2) hari ini?"* (Pengguna juga bebas memilih keduanya atau menentukan topik lain).
  - Setelah pengguna memilih:
    - Jalankan riset kata kunci dan pemetaan entitas dengan skill **`pakar-entity-seo`**.
    - Buat artikel final dengan skill **`penulis-ahli`**.
    - Simpan file di lokasi yang tepat:
      - Jika artikel Reklame: simpan di `src/content/blog/<topik>/<slug>.md`, lalu perbarui status di `RENCANA-ARTIKEL-HARIAN.md` menjadi `[x] Selesai`.
      - Jika artikel Cutting Plat: simpan di `src/content/cutting/<slug>.md` (dengan `tipe: "artikel"` dan gambar rasio 4:3), lalu perbarui status di `RENCANA-ARTIKEL-CUTTING.md` menjadi `[x] Selesai`.
    - Jalankan audit validasi link otomatis:
      ```bash
      node scripts/check-links.js src/content/blog/<topik>/<slug>.md   # jika blog reklame
      node scripts/check-links.js src/content/cutting/<slug>.md         # jika cutting plat
      npm run check:links
      ```
- **Aturan imgPrompt**: Setiap penulisan artikel baru wajib menyertakan key `imgPrompt` di frontmatter. Isi `imgPrompt` harus memvisualisasikan isi artikel dalam gaya foto realistis (photorealistic) dengan menyertakan karakter Srifika yang sedang melakukan aksi, di dalam latar belakang dan suasana yang sesuai. Jangan deskripsikan identitas detail Srifika (seperti baju, jersey, dsb.) karena sudah otomatis terdefinisi oleh generator gambar eksternal.
- **Placeholder wajib di imgPrompt**: Karakter Srifika dan latar workshop disebut dengan placeholder, bukan deskripsi bebas.
  - `##srifika##` untuk karakter, diganti `@srifika` di Google Flow.
  - `##workshop##` untuk latar workshop, diganti gambar referensi workshop di Google Flow.
  - Jangan menulis "Srifika" sebagai nama biasa dan jangan mendeskripsikan suasana workshop secara rinci. Cukup sebut perannya, contoh: `Photorealistic photo of ##srifika## inspecting huruf timbul in ##workshop##, Palembang`.
  - Placeholder dibiarkan apa adanya di frontmatter dan di `_workflow/inbox-gambar/ANTREAN.md`.
  - Periksa dengan `python3 _workflow/gambar.py cek --site sriwijayagrafika.com`. Perintah `gambar.py prompt` menolak prompt yang belum memuat kedua placeholder.
- **Mekanisme Wajib Validasi Link & Anchor Text (Anti-404 & Trailing Slash)**:
  - Setiap kali artikel blog selesai ditulis atau diedit, AI **WAJIB** menjalankan audit link otomatis sebelum commit:
    ```bash
    node scripts/check-links.js src/content/blog/<topik>/<slug>.md   # periksa artikel yang baru ditulis
    npm run check:links                                              # periksa seluruh artikel blog
    ```
  - **Aturan Trailing Slash**: Seluruh tautan internal (baik ke `/layanan/*`, `/cutting-plat/*`, maupun `/blog/*`) **WAJIB** memiliki *trailing slash* (`/`) di akhir URL (contoh: `/layanan/huruf-timbul/` atau `/cutting-plat/`, bukan tanpa slash), selaras dengan setting `trailingSlash: 'always'` di `astro.config.mjs`.
  - **Aturan Validitas URL (Anti-404)**: Tautan internal dilarang keras mengarah ke URL 404. Untuk link antar-artikel blog, wajib menyertakan kategori topik (`/blog/<topik>/<slug>/`), BUKAN format usang `/blog/<slug>/`. Untuk link cutting plat gunakan `/cutting-plat/<slug>/`.
  - **Kualitas Anchor Text**: Anchor text tidak boleh kosong atau menggunakan kata generik seperti "klik disini" / "link ini". Gunakan anchor text berbasis keyword alami yang kaya konteks.
- **Mekanisme Rekomendasi Judul Artikel Support**: Setiap kali diminta memberikan saran judul artikel blog, AI **WAJIB**:
    1. Membaca daftar judul yang sudah terbit di `src/content/blog/` untuk memeriksa apakah topik tersebut sudah pernah dibuat.
    2. Menyusun rekomendasi judul artikel pendukung (*supporting articles* / *topical cluster*) yang memperkuat relevansi halaman layanan utama (`/layanan/*`).
    3. Memberikan strategi internal link pendukung ke halaman layanan terkait untuk menghindari duplikasi konten dan memaksimalkan otoritas SEO.

## Stack (verified)

- **Astro 6.4** static output, React 19 islands, Tailwind v4 (CSS-first `@theme {}` in `src/styles/global.css`).
- TypeScript strict, path aliases `@/*`, `@components/*`, `@layouts/*`, `@lib/*` (see `tsconfig.json`).
- Site URL hardcoded in `astro.config.mjs` — change there for env swaps, no `.env` needed.
- The `README.md` is partially outdated (claims Astro 5, references a `layanan.astro` and `CatalogExplorer` that no longer exist). Trust `astro.config.mjs` + filesystem.

## Commands

```bash
npm run dev        # astro dev --host 0.0.0.0  → http://localhost:4321
npm run build      # static output → dist/
npm run preview    # serve dist/ for sanity check
npm run check      # astro check (typecheck + a11y hints). 142 pre-existing errors in .tsx files — see "Gotchas"
```

`lint` script is an alias for `check`. No separate ESLint/Prettier config — formatting is convention-only.

## Git & GitHub

- **KEBIJAKAN COMMIT, PUSH & DEPLOY (WAJIB)**: AI **DILARANG KERAS** melakukan `git commit`, `git push`, ataupun memicu trigger deploy (`npm run deploy` / build hook) jika **TIDAK ADA INSTRUKSI EKSPLISIT** dari pengguna. Biarkan perubahan berada di working directory / local staging sampai pengguna memberi perintah commit/deploy.
- **Active remote**: `https://github.com/boimthinks/sriwijayagrafika.git` (akun `boimthinks`, BUKAN akun default `jaguarjack7777` yang dipakai di repo lain).
- **Local commit identity** (only applies to THIS repo, stored in `.git/config`, not global):
  - `user.name = boimthinks`
  - `user.email = boimthinks@users.noreply.github.com` (privacy email default GitHub; ganti ke email biasa via `git config user.email "..."` jika perlu)
- **Auth flow**: Windows Credential Manager menyimpan token `git:https://github.com`. Push pertama trigger browser popup untuk login `boimthinks`; token di-generate & di-store otomatis. Tidak perlu PAT manual.
- **Kalau 403 / `Permission denied to jaguarjack7777`**: credential lama masih tersimpan. Hapus lalu push ulang:
  ```bash
  cmdkey /delete:git:https://github.com
  git push -u origin main
  ```
  Pop-up browser akan muncul lagi untuk akun `boimthinks`.
- **Fallback kalau browser popup tidak muncul** (embed PAT di URL — token akan tersimpan di Windows Credential Manager):
  ```bash
  git remote set-url origin https://boimthinks:ghp_xxxxxxxxxxxx@github.com/boimthinks/sriwijayagrafika.git
  git push -u origin main
  ```
  Generate PAT di https://github.com/settings/tokens (scope: `repo`).
- **Tip**: cek auth aktif sebelum push kalau ragu: `git config --get user.name && git config --get user.email && git remote -v`.

## Layout (source of truth)

```
src/
├── content.config.ts            # Zod schema untuk "layanan", "blog", dan "blogger" collections
├── content/layanan/*.md         # 9 service files, one per layanan
├── content/blogger/*.html.md    # ±80 arsip artikel dari era Blogspot (URL lama /YYYY/MM/<slug>.html)
├── components/                  # .astro = static, .tsx = client island
│   ├── ServiceCard.astro        # REUSABLE — used in /layanan listing, / (featured), and related-services on detail
│   ├── Navbar.astro, Footer.astro, Hero.astro, Credentials.astro, AboutAndMediaIsland.tsx
│   ├── CalculatorModal.tsx      # EXISTS but currently UNUSED (kalkulator UI removed from detail page per request)
│   └── OrderHistory.tsx, PortfolioGallery.tsx
├── layouts/Layout.astro         # <head> + JSON-LD LocalBusiness. Accepts `structuredData` prop.
├── lib/data.ts                  # Static business data (BUSINESS_INFO, PORTFOLIOS, MEDIA_COVERAGES, VIDEOS, COMPETITORS, FULL_ARTICLES, CORE_TAGLINES, GENERAL_DESCRIPTION). No service data — that's in markdown.
├── pages/
│   ├── index.astro              # Uses getCollection('layanan') + ServiceCard
│   ├── layanan/index.astro      # Static card grid + filter tabs (vanilla TS inline script)
│   ├── layanan/[...slug].astro  # Dynamic detail from content collection
│   ├── portofolio.astro, media.astro, sitemap.astro, 404.astro
└── styles/global.css            # Tailwind v4 + .prose-article (custom markdown styling, no @tailwindcss/typography plugin)
```

## Layanan content collection

- 31 files in `src/content/layanan/*.md`. Filename = slug = URL segment (`huruf-timbul.md` → `/layanan/huruf-timbul`).
- Frontmatter schema (see `src/content.config.ts`): `name`, `description`, `category: 'utama'|'secondary'`, `subcategory`, `basePrice`, `priceUnit`, `features[]`, `materials[]`, `hasCalculator`, `calculatorType?`, `imageUrl?` (use `/img/layanan/<id>.webp`), `order`, `published`.
- Markdown body sections: Tentang, Keunggulan, Material/Tabel (primary), Aplikasi, Proses, FAQ. Body is in **Bahasa Indonesia**.
- To add a new service: copy any existing md, change frontmatter + filename + body. List/detail/related all auto-update.

## Blogger arsip (content collection "blogger")

- 80 file di `src/content/blogger/*.html.md` — hasil export dari Blogspot lama. Filename punya awalan tanggal (`2016-01-cetak-gelas-mug-dipalembang.html.md`) tapi **URL lama aslinya** adalah `/YYYY/MM/<slug>.html` (prefix dipisah jadi folder tahun/bulan).
- Frontmatter: `title`, `date` (ISO string — di-parse YAML jadi `Date`, schema pakai `z.coerce.string()`), `labels[]`, `slug`, `metaDescription?`, `published` (default true).
- 3 file `*-blog-post.html.md` (judul kosong) TIDAK ikut di-render — filter `data.title.trim().length > 0`.
- Helper di `src/lib/blogger.ts`: `parseBloggerSlug` (regex `^(\d{4})-(\d{2})-(.+)\.html$`), `bloggerOldPath`, `bloggerDateLabel`, `bloggerIsoDate`, `isUsableBloggerPost`, `sortBloggerPosts`.
- **Detail page**: `src/pages/[year]/[month]/[slug].html.astro` — `getStaticPaths` dari collection, slug param TANPA suffix `.html` (suffix `.html` adalah literal bagian route filename, penting: kalau pakai `[slug].astro` + slug ber-.html, dev server 404 karena Astro strip `.html` di pathname). Output `dist/YYYY/MM/<slug>.html/index.html`, Netlify serve di `/YYYY/MM/<slug>.html` (200). Ada banner "Arsip Artikel Lama" + CTA WhatsApp/beranda/layanan di bawah konten. Canonical = URL lama itu sendiri (penting untuk SEO, JANGAN ubah jadi noindex).
- **Index page**: `/arsip` (`src/pages/arsip/index.astro`) — daftar semua artikel dikelompokkan per tahun. Link ada di Footer ("Arsip Artikel") dan `sitemap.astro`.
- `@astrojs/sitemap` otomatis meng-include semua URL arsip + `/arsip`.

## Gotchas

- **Pre-existing `astro check` errors** in `AboutAndMediaIsland.tsx`, `OrderHistory.tsx`, `CalculatorModal.tsx`: they use `class` instead of `className` in JSX (lucide-react and React). Build still passes; do NOT silently rewrite unless asked — it's a repo-wide TS-strict mismatch the maintainer hasn't prioritized.
- **`z` deprecation warning** in `src/content.config.ts` (`astro:content` zod import). Harmless, current API still works. Astro 7 will require migration.
- **`hasCalculator` field in schema is unused in UI** (kalkulator badge and "Hitung Estimasi Harga" button were removed). Field stays for data integrity; can be repurposed later.
- **No `CatalogExplorer.tsx`** — it was deleted when the listing became a static card grid. If you need search/filter or calculator-on-listing, recreate (don't resurrect the old file).
- **No `ai-konsultan.astro` page** despite README claim. AI consultant functionality was merged into `AboutAndMediaIsland.tsx` (or never existed in this Astro rewrite).
- **Dist + node_modules are gitignored outputs.** Never edit `dist/`. Sitemap is auto-generated by `@astrojs/sitemap` on build from the route list.
- **Brand colors** are CSS vars in `global.css` (`--color-sriwijaya-blue`, `--color-sriwijaya-orange`). Use Tailwind utilities `bg-[#224da8]`, `text-[#ff6634]`, etc. directly — both forms appear, prefer the bracket form for inline new values.
- **Icons**: import from `lucide-react` even in `.astro` files (it's a React lib, but Astro can render it). Example: `import { ArrowRight } from 'lucide-react'` then `<ArrowRight className="w-4 h-4" />`.
- **Bahasa Indonesia for all user-facing copy** (button text, headings, descriptions, md body, WhatsApp messages). Schema/JSON-LD field names stay English.
- **No emoji** in code or output (per project convention).

## Adding images to a layanan

1. Drop file at `public/img/layanan/<service-id>.<ext>` (e.g. `huruf-timbul.webp`).
2. Add `imageUrl: "/img/layanan/huruf-timbul.webp"` to the md frontmatter.
3. `ServiceCard.astro` and detail page hero auto-render `<img object-cover>` (aspect 16:10); without `imageUrl` they show the gradient+icon placeholder (per-subcategory icon map in the component). All 31 existing services already have real `.webp` images at this path.

## Deployment

Static-only. Build = `npm run build`, output dir = `dist`. Sitemap at `/sitemap-index.xml` is auto-generated. Deploy production: **Netlify** (site `sriwijayagrafika.com`, publish `dist/`).

### Tiga mekanisme deploy (penting, sering terlewat)

| Pemicu | Pemanggil | Hasil |
| --- | --- | --- |
| Push GitHub biasa | Owner via AI Agent | **Build dibatalkan** (`ignore` di `netlify.toml`) |
| Tombol "Deploy ke Live" di `/admin/` | Teman non-teknis | Build jalan (build hook) |
| `npm run deploy` | Owner via AI Agent | Build jalan (build hook, sama dengan tombol CMS) |

`netlify.toml` punya baris:

```
ignore = "[ -z \"$INCOMING_HOOK_TITLE\" ] && exit 0 || exit 1"
```

Artinya **hanya build yang dipicu build hook yang jalan**. Push GitHub biasa selalu dibatalkan dengan pesan `Deploy canceled ... Canceled build due to no content change`. Ini **bukan error** — ini perilaku yang disengaja untuk hemat kuota 300 menit build/bulan (kebijakan owner). Jangan "memperbaiki" dengan menghapus baris `ignore` tanpa diminta owner.

### Alur owner (via AI Agent, tanpa CMS)

Owner **tidak** memakai `/admin/`. Semua commit, push, dan deploy lewat AI Agent. Urutan wajib:

```bash
npm run build                                   # WAJIB, verifikasi dulu sebelum commit
git add <file> yang relevan                     # JANGAN git add -A, ada file lain milik owner
git commit -m "<pesan ringkas gaya repo>"
git push -u origin main
npm run deploy                                  # trigger build hook
```

Verifikasi setelah deploy (jangan hanya-andalkan exit code):

```bash
curl -s "https://api.netlify.com/api/v1/sites/sriwijayagrafika.com/deploys?per_page=3" | python3 -c "
import json,sys
for x in json.load(sys.stdin)[:3]: print(x['created_at'],'|',x['state'])"
```

`state: ready` = sukses. Lalu smoke test URL yang relevan, mis. `curl -sI https://sriwijayagrafika.com/blog/panduan/<slug>/` → expect `200`.

### Build hook

- URL: `https://api.netlify.com/build_hooks/6aadfa58353144d31d69e4bc`
- Dipakai oleh script `npm run deploy` (`package.json`) dan tombol di `public/admin/index.html`.
- **Token ini publik** (terbaca di `public/admin/index.html` yang di-serve ke publik). Pakai build hook untuk hemat kuota, jangan pakai Netlify Personal Access Token untuk Needs status check.
- Kalau `npm run deploy` mengembalikan `HTTP 200` tapi deploy tidak muncul, cek `INCOMING_HOOK_TITLE` masih kosong di `netlify.toml` (typo `\"` akan membuat filter tidak pernah lolos).

## Progress (recent session work)

- **Halaman Tentang Kami (`/tentang/`)**: `src/pages/tentang.astro` dibuat mengikuti 10 fungsi E-E-A-T (identitas dan legalitas CV, profil pendiri M. Edy Munandar, keahlian inti, pengalaman, rekam jejak klien, visi-misi, bukti workshop, kebijakan redaksi, transparansi operasional, CTA). JSON-LD `AboutPage` + `Organization` (legalName, founder, sameAs, knowsAbout, jam buka) terhubung ke node `#organization` dan `#website`. Navbar diubah menjadi Beranda / Layanan / Portofolio / Blog / Tentang / Kontak (`current: 'about'`), plus tautan di Footer dan sitemap HTML.

- **Decap CMS v3 Terintegrasi Penuh (Lokal & Live)**: Panel CMS terpasang di `/admin/` (`public/admin/index.html` + `config.yml`). Mendukung pengelolaan konten:
  1. `blog`: Tulis, edit, upload gambar, auto-sort descending by ISO date, auto-populate `imgalt` from `titleSeo`.
  2. `layanan`: Edit layanan dengan format string list untuk fitur, material, keywords.
  3. `portofolio`: Kelola galeri foto secara visual di `src/data/portfolio.md`.
  4. `pengaturan`: Kelola data `src/data/site.md` untuk Nama Website, Tagline, Hero (Gambar Desktop/Mobile, Teks, Tombol, Statistik), 3 Kolom Credentials, serta Banner & SEO halaman Layanan, Portofolio, Blog, dan Kontak.
  - **Otentikasi**: Terhubung ke Netlify GitHub OAuth Gateway (`site_domain: sriwijayagrafika.com`).
  - **Tombol "🚀 Deploy ke Live" + Netlify Build Hook**: Diatur dengan perintah ignore di `netlify.toml` (`[ -z "$INCOMING_HOOK_TITLE" ] && exit 0 || exit 1`) sehingga commit/save biasa tidak menghabiskan kuota 300 menit Netlify, dan build hanya berjalan saat tombol deploy ditekan.
  - **Dokumentasi Pengembang**: Panduan arsitektur lengkap tersimpan di `DOKUMENTASI-CMS-DEVELOPER.md` dan panduan editor di `INSTRUKSI-CMS-UNTUK-TEMAN.md`.
- **Blogger arsip dihidupkan kembali di URL lama**: `blogger` content collection ter-register di `content.config.ts` (80 artikel aktif, dump dari Blogspot lama). Detail di `/2016/01/...html` → `/2020/05/...html` via `src/pages/[year]/[month]/[slug].html.astro` + helper `src/lib/blogger.ts`. Halaman index di `/arsip` (grup per tahun), ter-link di Footer & sitemap. Tujuan: Google masih meng-index URL lama `/YYYY/MM/<slug>.html` sejak era Blogspot; sekarang URL itu serve 200 (bukan 404) + tagline "Arsip Artikel Lama" + CTA. File cache tidak perlu dikonfigurasi, validasi sudah lewat `astro check` dan build.
- **katalog → layanan rename**: file `katalog.astro` → `layanan.astro`; title/schema/navbar/current state updated (`current: 'services'`). URL is now `/layanan`.
- **Layanan migrated to content collection**: 31 service files in `src/content/layanan/*.md` (10 `category: utama` + 21 `secondary`); schema in `src/content.config.ts`; listing + detail pages in `src/pages/layanan/`. `PRIMARY_SERVICES` / `SECONDARY_SERVICES` / `ALL_PRODUCTS` exports removed from `src/lib/data.ts`.
- **ServiceCard.astro refactored** as reusable card, used in: `index.astro` (featured), `layanan/index.astro` (listing), `layanan/[...slug].astro` (related services).
- **Filter tabs added** on `/layanan`: Semua / Advertising & Reklame / Percetakan & Penunjang, with sticky bar, count badge, empty state. Pure vanilla TS inline script, no React island.
- **Kalkulator UI removed** from detail page hero (badge + button) and from ServiceCard. `CalculatorModal.tsx` still exists in components but is not imported anywhere.
- **Image placeholders** in ServiceCard: gradient + lucide icon per subcategory, dot pattern, "Placeholder" badge, initials corner mark. Real images via `imageUrl` frontmatter → `public/img/layanan/<id>.webp`, aspect 16:10.
- **Hero image on detail page** (`src/pages/layanan/[...slug].astro`): section between hero and content, same `data.imageUrl` + placeholder pattern, `max-w-6xl`, `aspect-[16/10]`, rounded + shadow. Image (when present) also added to JSON-LD `Service` schema as `image` field.
- **Detail page sidebar** shows price + material list + trust signals; JSON-LD `Service` schema auto-generated per page.
- **Global prose styles** added to `src/styles/global.css` (`.prose-article`) as alternative to `@tailwindcss/typography` plugin (which is not installed).

## Planning (roadmap)

All planned single-page sections will follow the **same pattern as layanan**. When implementing, replicate the structure documented above ("Layanan content collection" + "Adding images" + filter tabs).

### Portofolio → single pages
- New collection: `src/content/portofolio/*.md` (one md per project showcase).
- Schema: `title`, `client` (brand/customer name), `description`, `category` (use existing taxonomy: `huruf-timbul`, `neon-box`, `pylon-totem`, `rambu-rambu`, `plang-toko-kantor`, `booth-event-desk`, `produk-akrilik`, `gantry-huruf-led`, `neon-flex`, etc.), `location` (city), `year`, `imageUrl` (cover), `galleryImages?[]` (extra angles), `featured?`, `order`, `published`.
- Pages: `src/pages/portofolio/index.astro` (grid + filter by `category`) and `src/pages/portofolio/[...slug].astro` (detail: cover image, client/year/location, description body, gallery, link ke `/layanan/<category>` CTA, related portofolio).
- New reusable card: `src/components/PortfolioCard.astro` (aspect 4:3 cover image + title + client badge + category pill).
- Source of truth: migrate `PORTFOLIOS` from `src/lib/data.ts` into md frontmatter, then delete the array.
- `PortfolioGallery.tsx` (current React island) becomes redundant — replace with static listing + a new lightbox `.astro` or vanilla TS modal if needed. Old file can be deleted once ported.

### Liputan Media → single pages
- New collection: `src/content/media/*.md` (one md per press article / video / coverage).
- Schema: `title`, `publisher` (Sriwijaya Post, Berita Sumsel, PAL-TV, YouTube channels, etc.), `date`, `editor?`, `url` (external article link), `kind: 'article' | 'video' | 'tv-coverage'`, `imageUrl` (screenshot or thumbnail), `videoId?` (YouTube ID for embed), `excerpt` (short summary), `order`, `published`.
- Pages: `src/pages/media/index.astro` (listing grouped by `kind`, filter by publisher/year) and `src/pages/media/[...slug].astro` (detail: cover, full article body if available, embedded YouTube for videos, "Baca di sumber asli" CTA, related coverage).
- Reuse existing `MEDIA_COVERAGES`, `VIDEOS`, `FULL_ARTICLES` from `src/lib/data.ts` as seed data — migrate into md frontmatter, then delete arrays.
- `AboutAndMediaIsland.tsx` (current media page React island) can be slimmed down or replaced with static Astro markup.

### Blog — IMPLEMENTED (long-form SEO content)

- **Collection**: `src/content/blog/*.md` (filename = slug = URL segment, e.g. `5-tips-huruf-timbul.md` → `/blog/5-tips-huruf-timbul`).
- **Schema** (see `src/content.config.ts`, validated with Zod):
  - `title` (string, **max 5 kata** via `.refine()`) — short display title, dipakai di card heading
  - `titleSeo` (string, **max 12 kata**) — dipakai di `<h1>`, `<title>`, og:title, JSON-LD `headline`
  - `excerpt` (string, 20–300 char) — card excerpt + meta description
  - `date` (**string format Indonesia "DD NamaBulan YYYY"**, contoh `"12 Desember 2025"`, validated dengan regex) — di-parse oleh `parseIndonesianDate()` di `src/lib/blog.ts` untuk sort
  - `topik` (enum: `tips` | `studi-kasus` | `berita` | `panduan` | `press-release`) — label Indonesia via `TOPIK_LABELS`
  - `imgurl` (**WAJIB**) — feature image, og:image, JSON-LD Article `image`. Convention: `public/img/blog/<id>.<ext>`
  - `imgalt` (string, optional) — fallback ke `titleSeo` kalau kosong
  - `pengantar` (string, 50–500 char) — lead paragraph dirender sebelum body, plain style
  - `kesimpulan` (string, 50–500 char) — closing paragraph dirender setelah body, plain style
  - `published` (boolean, default `true`) — filter dasar: `published: false` tidak dibangun
  - `draft` (boolean, default `false`) — `draft: true` tidak dibangun. Dipakai untuk artikel yang sudah ditulis tetapi belum waktunya tayang
- **Aturan draft dan tanggal terbit (WAJIB)**: Artikel baru ditulis dengan `draft: true`. Semua halaman yang menampilkan artikel **WAJIB** memakai helper `getPublishedPosts()` dan `sortPostsDesc()` dari `src/lib/blog.ts`, bukan `getCollection('blog')` langsung, supaya draft tidak bocor ke build, sitemap, RSS, beranda, atau daftar topik. Tanggal (`date`) hanya label dan tidak dipakai menyaring. Artikel diterbitkan satu per hari lewat:
  ```bash
  python3 _workflow/terbit.py daftar --site sriwijayagrafika.com
  python3 _workflow/terbit.py terbit --site sriwijayagrafika.com
  ```
  Perintah ini menyetel `draft: false` dan `date` ke **tanggal hari ini**, bukan tanggal rencana. Jadi kalau sehari terlewat, artikel yang tertunda tetap bertanggal hari saat benar-benar diterbitkan. Jangan mengubah `draft` manual.
- **Author**: hard-coded `AUTHOR_NAME = 'Tim Sriwijaya Grafika'` di `src/lib/blog.ts` (tidak ada field `author` di frontmatter, tapi `Article` JSON-LD sertakan sebagai `author: { @type: 'Organization', name: 'Tim Sriwijaya Grafika' }`).
- **Reading time**: auto-calc via `calcReadingTime(pengantar, body, kesimpulan)` — strip markdown, count words, bagi 200 wpm. Ditampilkan di BlogCard footer + slug page meta bar.
- **Body structure**: HANYA berisi H2 sections (`## Judul Section`) + sub-content. **TIDAK boleh** ada `#` H1 (sudah di `titleSeo`), paragraph pembuka/penutup (sudah di `pengantar`/`kesimpulan`), atau tags/image di body.
- **Pages**:
  - `src/pages/blog/index.astro` — hero gradient blue + sticky filter bar (`?topik=` deep link) + 3-col grid (sort by `date` desc, newest first) + bottom CTA
  - `src/pages/blog/[...slug].astro` — hero (topik pill + h1 = titleSeo + meta bar) + hero image 16/9 + content grid 1/3 sidebar (ShareButtons + SidebarCTA variant light) + 2/3 article (pengantar → Content → kesimpulan) + related (by topik, exclude current)
- **Components**:
  - `src/components/BlogCard.astro` — aspect 16/9 cover, topik pill, title (line-clamp-2), excerpt (line-clamp-3), date + reading time footer
  - `src/components/ShareButtons.astro` — WA + FB + X + Copy Link (vanilla TS untuk clipboard, with toast feedback)
- **RSS**: `src/pages/blog/rss.xml.ts` — `@astrojs/rss` endpoint, items di-sort newest first, pubDate dari `parseIndonesianDate(date)`, language `id-ID`.
- **JSON-LD**:
  - Index: `CollectionPage` (per jawaban user) dengan `hasPart: Article[]`
  - Slug: `Article` lengkap (headline, image, datePublished ISO, wordCount, author Organization, publisher LocalBusiness mirror `#business`, articleSection, mainEntityOfPage, isPartOf) + `BreadcrumbList` terpisah
- **Helpers** (`src/lib/blog.ts`): `parseIndonesianDate`, `toIsoDate`, `stripMarkdown`, `calcReadingTime`, `TOPIK_LABELS`, `AUTHOR_NAME`.
- **Navbar**: item `{ id: 'blog', label: 'Blog & Tips', href: '/blog' }` di posisi **setelah Galeri Portofolio**. Union `Props.current` extend ke `'blog'`.
- **Sitemap**: entry `/blog` + link RSS `/blog/rss.xml` di `src/pages/sitemap.astro`.
- **Sample data**: 4 MD (3 published: tips/studi-kasus/panduan, 1 draft `published: false` untuk verify filter — TIDAK di-render ke `dist/`).

### Conventions to copy when implementing any new collection

- `src/content/<name>/` folder, one md per entry, filename = slug.
- Add schema to `src/content.config.ts` using `glob` loader + Zod (mirror `layanan` block).
- `src/pages/<name>/index.astro` — listing with `getCollection`, sort by `order` then `date`, filter UI via vanilla TS inline script (no React island unless search-as-you-type is needed).
- `src/pages/<name>/[...slug].astro` — `getStaticPaths` from collection, `render(service)`, related entries by category/tags.
- Card component in `src/components/<Name>Card.astro` accepting `CollectionEntry<'<name>'>`; include image placeholder fallback mirroring `ServiceCard.astro` pattern (gradient + lucide icon map).
- Image convention: `public/img/<name>/<id>.<ext>` referenced as `<name>Url` in frontmatter.
- Markdown body in **Bahasa Indonesia**; English for schema/JSON-LD field names.
- Add Navbar entry if user-facing (e.g. add `blog` to `current` union and `menuItems` array). Update `src/pages/sitemap.astro` HTML sitemap.
- If a section needs an island (e.g. comment widget, share buttons), create a small `.tsx` with `client:visible` — don't reach for full React unless necessary.

---

## Standar Wajib Artikel dan Draft (rujukan AGENTS.md induk)

Berlaku untuk semua artikel dan draft koleksi `blog` dan `cutting`. Rujukan
lengkap: `AGENTS.md` induk bagian `Standar Wajib Artikel dan Draft`.

- Draft baru wajib `draft: true`; jangan ubah manual, terbitkan lewat
  `python3 _workflow/terbit.py terbit --site sriwijayagrafika.com`.
- Judul SEO 50-60 karakter, description/meta (excerpt) 110-160 karakter, tanpa
  em dash, en dash, emoji, atau pola AI. Semua fakta dari
  `SUMBER-PENGETAHUAN.md`.
- Gambar lokal `.webp` dengan nama file = slug artikel; `imgPrompt` bahasa
  Inggris satu paragraf sesuai placeholder `##srifika##` dan `##workshop##`.
- Artikel pilar (>=600 kata, intent komersial) wajib punya minimal satu tabel
  komparasi markdown (3-4 kolom, baris `|---|`) dan blok FAQ minimal 3
  pertanyaan (disarankan 4-6) sejak tahap draft, bukan menunggu terbit.
- FAQ project ini: frontmatter `faq` array `{ question, answer }` minimal 3
  butir (disarankan 4-6), dirender halaman blog/cutting. `FAQPage` JSON-LD
  DILARANG ditambahkan.
- Audit wajib sebelum draft dianggap selesai (dari folder induk):
  `python3 _workflow/audit_pilar.py --draft --site sriwijayagrafika.com --rinci`,
  `python3 _workflow/audit_teknis.py --site sriwijayagrafika.com --rinci`,
  `python3 _workflow/cek_tautan.py --site sriwijayagrafika.com`,
  `python3 _workflow/status.py --stok`. Wajib 0 kurang tabel/FAQ, 0 judul
  kembar, 0 judul/description di luar rentang, 0 tautan internal rusak.
  Gambar yang belum ada dicatat menunggu Fase B.
- Wajib lolos enam butir Gerbang Kepatuhan Spam Google di `AGENTS.md` induk.

