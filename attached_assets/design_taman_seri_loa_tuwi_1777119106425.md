# Taman Seri Loa Tuwi — Website Design PRD

## 1. Overview

Taman Seri Loa Tuwi adalah website untuk destinasi wisata alam dan kolam renang keluarga di Tenggarong Seberang, Kutai Kartanegara, Kalimantan Timur. Design mengadopsi struktur dan komponen persis dari tamansafari.com — nature-inspired, family-friendly, dengan green-and-cream palette, rounded display typography (Mikado), dan immersive full-width visual sections. Website mengkomunikasikan kesejukan alam, keseruan berenang, dan kenyamanan fasilitas keluarga.

---

## 2. Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 14 (App Router) |
| Styling | Tailwind CSS 3.4 |
| UI Components | shadcn/ui |
| Slider | Swiper.js v11 |
| Icons | Lucide React, Font Awesome 6 |
| Map | Leaflet.js + OpenStreetMap |
| Animation | Framer Motion |

---

## 3. Research Context — Taman Seri Loa Tuwi

### 3.1 Overview

Taman Seri Loa Tuwi adalah objek wisata alam keluarga yang terletak di Desa Loa Ulung, Tenggarong Seberang, Kabupaten Kutai Kartanegara, Kalimantan Timur. Dikenal sebagai destinasi murah meriah dengan suasana alam yang asri, kolam renang, dan danau. Dinobatkan sebagai **12 Terbaik Anugerah Tempat Wisata Idaman (ATWI) Tahun 2023**.

**Status:** Proyek wisata baru, incaran wisatawan lokal Kukar dan sekitarnya. Belum memiliki website resmi.

**Social Media:**
- TikTok Official: @taman.seri (5.251 Followers · 96.8K Likes)
- YouTube: Berbagai channel (PKTV Kaltim, Erwin Sse, VPR Story, dll.)

### 3.2 Location & Contact

| Property | Detail |
|----------|--------|
| **Alamat** | Jl. Loa Tuwi, Dusun Loa Tuwi, Desa Loa Ulung, Kec. Tenggarong Seberang, Kabupaten Kutai Kartanegara, Kalimantan Timur |
| **Koordinat** | Est. -0.445, 117.005 (Tenggarong Seberang area) |
| **TikTok** | @taman.seri |
| **Tagar** | #tamanseriloatuwi #kukar #tenggarongsebrang #liburan #kolamrenang #berenang #tenggarong #healingmurah |

### 3.3 Operating Hours

| Day | Hours |
|-----|-------|
| **Senin** | Tutup |
| **Selasa–Jumat** | 14.00 – 18.00 |
| **Sabtu–Minggu** | 08.30 – 18.00 |
| **Tanggal Merah / Libur Nasional** | 08.30 – 18.00 |

**Special Season (Libur Nataru / Sekolah):**
- Buka setiap hari 08.30 – 18.00

### 3.4 Ticket Pricing

| Ticket Type | Price | Notes |
|-------------|-------|-------|
| **HTM (General Admission)** | Rp 10.000 / orang | Termasuk berenang sepuasnya |
| **Weekend & Holiday** | Rp 10.000 / orang | Same price |
| **Special Promo** | Diskon spesial | Seasonal (e.g., libur sekolah) |

### 3.5 Facilities & Activities

| Facility / Activity | Description |
|---------------------|-------------|
| **Kolam Renang** | Swimming pool, main attraction — HTM sudah termasuk berenang sepuasnya |
| **Danau / Pemandangan Air** | Natural lake view, spot nongkrong sore |
| **Camping Ground** | Area camping untuk keluarga atau rombongan |
| **RC Boat** | Perahu remote control di danau |
| **Mushola** | Prayer facility |
| **Area Santai** | Spot duduk di tepi danau dengan pemandangan pepohonan asri |
| **Jajanan / Gorengan** | Rp 5.000 dapat 3 biji — legendary gorengan |
| **Foto Spot** | Natural backdrop untuk konten sosial media |

### 3.6 Target Audience

- Keluarga dengan anak-anak (primary)
- Remaja / anak muda (nongkrong, healing)
- Rombongan / komunitas (camping, gathering)
- Wisatawan lokal Kukar & Samarinda
- Content creator / influencer micro

### 3.7 Key Selling Points (Quotes from Visitors)

| Visitor | Quote |
|---------|-------|
| TikTok Review | "Murah meriah, anak-anak senang, orang tua pun santai. HTM cuma 10K, sudah termasuk berenang sepuasnya." |
| TikTok Review | "Tempat yang menyenangkan buat dikunjungin, sambil berenang bisa menikmati asrinya pepohonan." |
| TikTok Review | "Rela jauh-jauh ke Taman Seri cuma buat gorengan? GAK SALAH SIH — gurih, renyah, dan masih hangat." |
| YouTube Visitor | "Objek wisata baru dan incaran anak2 buat berenang." |

---

## 4. Design Tokens

### 4.1 Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| **Primary** | `#2E8B57` | Sea green, brand identity, header background fallback, primary accents |
| **Primary Dark** | `#1A5F3C` | Deep forest green for headers, hover states |
| **Primary Forest** | `#0F4C3A` | Dark green accent, footer background |
| **Primary Deep** | `#0A3D2E` | Darkest green, overlays |
| **Lime** | `#A5F046` | Bright accent, highlights, badges |
| **Lime Bright** | `#B5FF46` | Neon-style CTAs, glowing elements |
| **Cream** | `#FFF8E7` | Section backgrounds, warm neutral base |
| **Cream Soft** | `#FFF1D6` | Alternate cream, card backgrounds |
| **Gold** | `#FFC20E` | Primary CTA buttons, star ratings, ATWI badge |
| **Gold Bright** | `#FACD0B` | Secondary CTA, hover states |
| **Tan** | `#D4AC69` | Warm neutral accents |
| **Tan Light** | `#DBB878` | Borders, dividers, subtle highlights |
| **Brown** | `#673918` | Earth tone for text or icons |
| **Sky** | `#27AAE1` | Info accents, links, water-themed elements |
| **Sky Light** | `#BCFEEB` | Soft blue-green highlights, pool water accent |
| **Text** | `#7A7A7A` | Body text gray |
| **Text Dark** | `#54595F` | Secondary text, labels |
| **White** | `#FFFFFF` | Card surfaces, text on dark |
| **Black** | `#000000` | Overlay backgrounds, strong contrast |

### 4.2 Typography

| Role | Font Family | Weight | Source |
|------|-------------|--------|--------|
| **Display / H1-H3** | Mikado Black | 900 (Black) | Self-hosted: `HVD-Fonts-MikadoBlack.ttf` |
| **Body / H4-H6** | Mikado Regular | 400 (Regular) | Self-hosted: `HVD-Fonts-MikadoRegular.ttf` |
| **Utility / Paragraph** | Roboto | 400 | Google Fonts (weight 400) |
| **Icons** | Lucide React, Font Awesome | — | npm packages |

**Type Scale:**

| Class / Element | Size | Usage |
|-----------------|------|-------|
| `is-xxxlarge` | 2.5em (~40px) | Hero display text |
| `is-xxlarge` | 2em (~32px) | Major section titles |
| `is-xlarge` | 1.5em (~24px) | Sub-headings |
| `is-larger` | 1.3em (~20.8px) | Card titles |
| `is-large` | 1.15em (~18.4px) | Emphasized body |
| `Base` | 16px | Standard body text |
| `is-small` | 0.8em (~12.8px) | Captions, metadata |
| `is-smaller` | 0.75em (~12px) | Fine print |
| `is-xsmall` | 0.7em (~11.2px) | Labels, tags |
| `is-xxsmall` | 0.6em (~9.6px) | Minimal labels |

**Line Height:** 1.3 for headings, 1.6 for body text.

---

## 5. Layout System

### 5.1 Grid & Container

| Property | Value |
|----------|-------|
| Max Container Width | 1170px |
| Large Row Max | 1200px |
| Collapse Row Max | 1140px |
| Small Row Max | 1162.5px |
| Gutters | 24px (Tailwind gap-6) |

### 5.2 Header

| Property | Value |
|----------|-------|
| Height | 90px |
| Logo Width | 203px |
| Logo Max Height | 90px |
| Background | Transparent (overlays hero) |
| Behavior | Fixed / sticky on scroll |
| Sticky Height | 90px (same) |

**Header Elements (Left to Right):**
1. Logo: "Taman Seri" wordmark + icon (leaf or water ripple)
2. Search icon + expandable search field
3. Language selector: English / Indonesian dropdown
4. Hamburger menu trigger (mobile)
5. **Ticket Button (floating, right side):** "Pesan Tiket" floating action button

### 5.3 Responsive Breakpoints

| Breakpoint | Max-Width | Behavior |
|------------|-----------|----------|
| Mobile | 549px | Single column, stacked sections, hamburger menu |
| Tablet | 850px | 2-column grids, reduced padding |
| Desktop | 1170px+ | Full layout, all effects active |

**Mobile Typography Override:**
- `is-xxlarge` → 2.5em
- `is-xlarge` → 1.8em
- `is-larger` → 1.2em
- `is-large` → 1em

---

## 6. Global Components

### 6.1 Buttons

**Primary CTA:**
- Background: `#FFC20E` (Gold)
- Text: `#000000` or `#1A5F3C`
- Border-radius: 50px (fully rounded pill)
- Padding: 12px 32px
- Font: Mikado Black, 16px
- Hover: Scale 1.05, background `#FACD0B`, box-shadow `0 4px 12px rgba(255, 194, 14, 0.4)`

**Secondary CTA (Arrow Link):**
- Text: `#FFFFFF`
- Font: Mikado Black, 14px, uppercase
- Suffix: `>>` or arrow icon
- Hover: Arrow shifts right 4px

**Ghost Button:**
- Border: 2px solid `#FFFFFF`
- Background: transparent
- Text: `#FFFFFF`
- Hover: Background `#FFFFFF`, text `#1A5F3C`

**Floating Ticket Button:**
- Position: Fixed, right side, vertically centered
- Size: 64px × 64px (icon) or pill shape
- Background: `#FFC20E` with subtle shadow
- Icon: Ticket icon or "Tiket" text badge
- Animation: Gentle pulse every 3 seconds
- Hover: Scale 1.1, shadow expands
- Click: Opens ticket booking modal/panel

### 6.2 Cards

**Activity Card:**
- Aspect ratio: ~3:4 (portrait)
- Border-radius: 16px
- Overflow: hidden
- Image: Cover, full card background
- Overlay: Bottom gradient `linear-gradient(transparent 40%, rgba(0,0,0,0.7) 100%)`
- Content: Bottom-left, padding 20px
- Title: Mikado Black, white, 20px
- Hover: Image scale 1.08, overlay darkens

**Facility Card:**
- Similar to Activity Card but with subtle border
- Border: 1px solid `#FEEDCA`
- Background: `#FFF8E7`

**Testimonial Card:**
- Horizontal layout: image left (40%), content right (60%)
- Border-radius: 12px
- Background: `#FFFFFF`
- Border: 1px solid `#FEEDCA`
- Shadow: `0 2px 8px rgba(0,0,0,0.06)`
- Hover: Shadow deepens, translateY(-4px)

**Pricing Card:**
- Vertical layout
- Top: Badge (e.g., "Termasuk Berenang")
- Middle: Price, features list with checkmarks
- Bottom: CTA button
- Border: 2px solid `#2E8B57`
- Featured card: Elevated with gold border and "Best Value" badge

### 6.3 Form Elements

**Search Input:**
- Background: rgba(255,255,255,0.15)
- Border: 1px solid rgba(255,255,255,0.3)
- Border-radius: 50px
- Text: `#FFFFFF`
- Placeholder: rgba(255,255,255,0.6)
- Focus: Background rgba(255,255,255,0.25), border `#FFFFFF`

**Select / Dropdown:**
- Background: `#FFFFFF`
- Border: 1px solid `#DBB878`
- Border-radius: 8px
- Height: 48px
- Font: Mikado Regular, 16px
- Focus: Border `#2E8B57`, shadow `0 0 0 3px rgba(46,139,87,0.2)`

**Date Picker:**
- Calendar popup style
- Selected date: Background `#2E8B57`, text white
- Hover date: Background `#FFF8E7`
- Disabled dates: Opacity 0.4, strikethrough
- Today indicator: Dot below date

**Quantity Stepper:**
- Layout: [-] [ 2 ] [+]
- Button size: 36px × 36px, rounded
- Background buttons: `#FFF1D6`
- Active: `#2E8B57`
- Input: Centered, 48px wide, borderless

### 6.4 Icons

- Arrow buttons: Custom SVG arrow
- Social / UI: Font Awesome 6 (brands + solid)
- Interface: Lucide React icons

---

## 7. Page Sections (Homepage)

### Section 1: Hero Slider — "Segarnya Alam, Serunya Berenang"

**Layout:**
- Full viewport width, 100vh
- Background: Dynamic image slideshow (4-5 slides)
- Slideshow transition: Slide left
- Slide duration: 5000ms
- Transition duration: 500ms
- Loop: yes

**Content Overlay (Per Slide):**
- Left-aligned content block, vertically centered
- Category label: Mikado Black, uppercase, `#FFFFFF`
- Quote: Mikado Regular, italic style, `#FFFFFF`, 1.5em
- Attribution: Mikado Regular, `#FFFFFF` 0.8 opacity
- CTA: "INFO LEBIH LANJUT >>" — Secondary CTA style

**Slides Content:**

| # | Category | Quote | Attribution |
|---|----------|-------|-------------|
| 1 | KOLAM RENANG | "Murah meriah, anak-anak senang, orang tua pun santai. HTM cuma 10K!" | Keluarga Wisatawan, Taman Seri |
| 2 | PEMANDANGAN DANAU | "Tempat yang menyenangkan buat dikunjungin, sambil berenang bisa menikmati asrinya pepohonan." | Pengunjung Taman Seri |
| 3 | KULINER | "Rela jauh-jauh ke Taman Seri cuma buat gorengan? GAK SALAH SIH — gurih, renyah, dan masih hangat!" | Foodie Lokal |
| 4 | CAMPING & RC BOAT | "Selain berenang, bisa camping juga. Liburan bareng keluarga makin seru!" | Komunitas Outdoor |
| 5 | PENGHARGAAN | "12 Terbaik Anugerah Tempat Wisata Idaman (ATWI) 2023" | Anugerah Tempat Wisata Idaman |

**Navigation:**
- Left/Right arrow buttons: Circular, 48px, white border, white icon
- Position: Vertically centered, 20px from edges

**Background Images:**
- Slide 1: Aerial view kolam renang + pengunjung
- Slide 2: Pemandangan danau dengan pepohonan
- Slide 3: Gorengan hangat / area jajanan
- Slide 4: RC Boat di danau / area camping
- Slide 5: Momen penerimaan penghargaan ATWI 2023

---

### Section 2: Our Facilities — "Fasilitas Kami"

**Layout:**
- Background: `#FFFFFF` or `#FFF8E7`
- Padding: 80px vertical
- Section title: "Fasilitas Kami" — Mikado Black, `#1A5F3C`, centered, is-xxlarge

**Content:**
- Grid: 3 columns desktop, 2 columns tablet, 1 column mobile
- Gap: 24px
- Cards: Activity Card component

**Facility Cards:**

| Card | Image | Title | Description |
|------|-------|-------|-------------|
| 1 | `fasilitas_kolam.png` | Kolam Renang | Berenang sepuasnya dengan HTM hanya Rp 10.000. Cocok untuk anak-anak dan keluarga. |
| 2 | `fasilitas_danau.png` | Danau & Pemandangan | Suasana sejuk dengan view danau alami. Spot favorit untuk nongkrong sore sambil menikmati gorengan. |
| 3 | `fasilitas_camping.png` | Camping Ground | Area camping untuk keluarga atau rombongan. Rasakan serunya bermalam di alam terbuka. |
| 4 | `fasilitas_rcboat.png` | RC Boat | Main perahu remote control di danau. Keseruan baru untuk anak-anak dan dewasa. |
| 5 | `fasilitas_mushola.png` | Mushola | Fasilitas ibadah yang nyaman untuk pengunjung Muslim. |
| 6 | `fasilitas_gorengan.png` | Jajanan & Gorengan | Legendary gorengan Rp 5.000 dapat 3. Gurih, renyah, hangat baru diangkat. |

**Card Interaction:**
- Default: Static image with title overlay
- Hover: Scale 1.05, overlay opacity increases, title shifts up 8px

---

### Section 3: Meet Our Stars — Visitor Moments

**Layout:**
- Full-width background: Nature/wildlife themed
- Title: "Momen Seru Pengunjung" — Mikado Black text
- Carousel: Horizontal image slider

**Carousel Specs:**
- Slides per view: Auto (variable width)
- Lazy load: yes
- Arrows: yes
- Speed: 500ms
- Autoplay: yes, 5000ms
- Loop: yes
- Pause on hover: yes

**Slides:**
- Visitor photos from TikTok/UGC: families swimming, kids playing, sunset at danau, camping setup, RC boat, food moments
- Images displayed with rounded corners (12px), subtle shadow

---

### Section 4: Interactive Map

**Layout:**
- Full-width, height ~500px
- Background: Leaflet map with custom styling

**Map Features:**
- Base: OpenStreetMap tiles
- Custom marker: Taman Seri location pin
- Marker color: `#2E8B57`
- Zoom controls: Custom styled, bottom-right
- Initial zoom: 14
- Popup: "Taman Seri Loa Tuwi" + address + directions link

**Directions CTA:**
- "Petunjuk Arah >>" button below map
- Links to Google Maps directions

---

### Section 5: Expand Your Journey — Nearby Attractions

**Layout:**
- Background: `#FFF8E7` (Cream)
- Padding: 80px vertical
- Section title: "Jelajahi Sekitar" — Mikado Black, `#1A5F3C`, centered

**Content:**
- Carousel: 3 slides visible
- Cards: Facility Card component

**Nearby Cards:**

| # | Image | Name | Distance | Description |
|---|-------|------|----------|-------------|
| 1 | `nearby_museum.png` | Museum Mulawarman | ~15 km | Museum kerajaan Kutai Kartanegara |
| 2 | `nearby_kutailama.png` | Kota Raja Kutai Lama | ~20 km | Situs sejarah & budaya |
| 3 | `nearby_tenggarong.png` | Tenggarong Kota | ~10 km | Ibu kota Kabupaten Kukar |

**Carousel Specs:**
- Slides per view: 3 (desktop), 1 (mobile)
- Navigation arrows: Custom styled
- Autoplay: yes
- Loop: yes

---

### Section 6: Ticket Booking CTA Banner

**Layout:**
- Full-width banner
- Background: Gradient or image (`letsgosafari` style adapted)
- Height: ~300px

**Content:**
- Title: "Yuk ke Taman Seri!" — Mikado Black, white or dark green
- Subtitle: "Pesan Tiket Online" — Mikado Regular
- Info bar:
  - 📍 Alamat: Jl. Loa Tuwi, Loa Ulung, Tenggarong Seberang
  - 🕒 Buka: Sabtu–Minggu 08.30–18.00 | Selasa–Jumat 14.00–18.00 | Senin Tutup
  - 🎟 HTM: Rp 10.000 (termasuk berenang)
- CTA Button: "PESAN TIKET SEKARANG >>" — Primary CTA style

**Floating Ticket Button (Global):**
- Always visible on all pages
- Position: Fixed right side
- Style: Pill or circular with ticket icon
- Click: Opens booking modal

---

### Section 7: Membership Program — "Seri Circle"

**Layout:**
- Background: `#1A5F3C` (Primary Dark)
- Padding: 100px vertical
- Section title: "Gabung Seri Circle" — Mikado Black, `#FFFFFF`, centered
- Subtitle: "Membership eksklusif untuk penggemar Taman Seri" — Mikado Regular, `#FFF8E7`

**Membership Concept:**
Annual membership untuk pengunjung setia Taman Seri Loa Tuwi. Member mendapatkan akses prioritas, diskon, dan undangan event khusus.

**Tier Structure:**

| Tier | Annual Price | Color | Key Benefits |
|------|-------------|-------|--------------|
| **Explorer** (Bronze) | Rp 100.000 | `#D4AC69` | 5 free visits/year, 10% discount on tickets & food, newsletter |
| **Adventurer** (Silver) | Rp 250.000 | `#C0C0C0` | 12 free visits/year, 20% discount, priority booking, member events |
| **Family** (Gold) | Rp 500.000 | `#FFC20E` | Unlimited visits, 30% discount, free camping 2x/year, birthday free entry |

**Membership Card Component:**
- Vertical card layout
- Top: Tier name + badge color
- Price: Large Mikado Black text
- Middle: Scrollable benefits list with check icons
- Bottom: "Gabung Sekarang" button
- Gold tier: Featured with "Best Value" ribbon

**Additional Features:**
- Digital membership card (QR code)
- Member portal login
- Points per visit (redeemable for merchandise / food)
- Birthday month: Free entry + free gorengan set
- Member-only events: Malam camping eksklusif, RC Boat race

---

### Section 8: News & Updates

**Layout:**
- Background: `#FFFFFF`
- Padding: 80px vertical
- Section title: "Berita & Update" — Mikado Black, `#1A5F3C`, centered

**Content Tabs:**
- Berita
- Event
- Promo
- Pengumuman

**News Card:**
- Image thumbnail (16:9)
- Category badge
- Title: Mikado Black, 18px
- Excerpt: Mikado Regular, 14px, 2 lines max
- Date + Read more link
- Grid: 3 columns desktop, 1 mobile

**Recent News Content:**

| Title | Category | Date |
|-------|----------|------|
| Taman Seri Loa Tuwi Masuk 12 Terbaik ATWI 2023 | Berita | 2023 |
| Libur Nataru: Buka Setiap Hari 08.30–18.00 | Pengumuman | Des 2025 |
| Wahana RC Boat Resmi Dibuka untuk Umum | Event | 2025 |
| Diskon Spesial Libur Sekolah — HTM Tetap 10K | Promo | 2025 |

---

### Section 9: Footer

**Layout:**
- Background: `#0F4C3A` (Primary Forest)
- Padding: 60px top, 40px bottom
- Text: `#FFFFFF`

**Content Columns:**

| Column | Content |
|--------|---------|
| Brand | Logo (white version), tagline "Segarnya Alam, Serunya Berenang", social media icons |
| Explore | Kolam Renang, Danau & View, Camping, RC Boat, Mushola, Jajanan |
| Info | Tentang Kami, Fasilitas, Harga Tiket, Jam Operasional, FAQ, Kontak |
| Connect | TikTok @taman.seri, Instagram, Facebook, YouTube |
| Awards | ATWI 2023 — 12 Terbaik Badge |

**Contact Block:**
- "Hubungi Kami"
- Alamat: Jl. Loa Tuwi, Dusun Loa Tuwi, Desa Loa Ulung, Kec. Tenggarong Seberang, Kabupaten Kutai Kartanegara, Kalimantan Timur
- Jam: Selasa–Jumat 14.00–18.00 | Sabtu–Minggu 08.30–18.00 | Senin Tutup

**Bottom Bar:**
- Copyright: "© 2026 Taman Seri Loa Tuwi. All Rights Reserved."
- Links: Kebijakan Privasi, Syarat & Ketentuan
- Background: Slightly darker (`#0A3D2E`)

---

## 8. Ticket Booking System — Detailed Flow

### 8.1 Entry Points

1. **Floating Ticket Button** — All pages, fixed right
2. **Hero CTA Banner** — Homepage
3. **Pricing Page** — "Book Tickets" button

### 8.2 Booking Flow — Step by Step

**Step 1: Pilih Tanggal Kunjungan**
- Modal opens with fullscreen overlay
- Title: "Pesan Tiket Taman Seri"
- Calendar picker (custom datepicker)
- Available dates highlighted in green
- Senin: gray, disabled (tutup)
- Special event dates: gold dot indicator
- Shows day schedule:
  - Selasa–Jumat: 14.00–18.00
  - Sabtu–Minggu: 08.30–18.00
- Next button: Primary CTA, disabled until date selected

**Step 2: Pilih Tiket**
- Ticket categories with quantity stepper:

| Category | Price | Description |
|----------|-------|-------------|
| Dewasa | Rp 10.000 | Umur 13+ |
| Anak-anak | Rp 10.000 | Umur 3–12 |
| Balita | Free | Di bawah 3 tahun |

- Add-ons (checkboxes):
  - Paket Gorengan: +Rp 5.000 (3 pcs)
  - Sewa Tenda Camping: +Rp 50.000
  - RC Boat: +Rp 25.000
- Running total updates dynamically
- Member login option (auto-fill + diskon)

**Step 3: Data Pengunjung**
- Form fields:
  - Nama Lengkap
  - Email
  - No. WhatsApp
- Member login option
- Kode promo field dengan tombol "Apply"

**Step 4: Pembayaran**
- Payment methods (logos):
  - Virtual Account (BCA, Mandiri, BRI, BNI)
  - E-Wallet (GoPay, OVO, DANA, LinkAja, ShopeePay)
  - QRIS
- Order summary sidebar:
  - Tanggal kunjungan
  - Ticket breakdown
  - Diskon (member/promo)
  - Total
- Checkbox syarat & ketentuan
- Tombol "Bayar Sekarang"

**Step 5: Konfirmasi**
- Success animation (confetti + checkmark)
- E-ticket display dengan QR code
- Tombol download PDF
- Tombol tambah ke kalender
- Tombol bagikan WhatsApp
- CTA "Pesan Lagi" atau "Lihat Tiket Saya"

### 8.3 My Tickets / Booking History

**Layout:** Member-only page atau guest lookup (email + kode booking)

**Ticket Card:**
- QR code (besar, scannable)
- Nama destinasi + tanggal + sesi
- Nama pengunjung + tipe tiket
- Status badge: Valid / Used / Expired / Cancelled
- Actions: Download PDF, Reschedule, Cancel

---

## 9. Animations & Interactions

### 9.1 Entrance Animations (Stagger System)

```css
:root {
  --stagger-init-delay: 0s;
  --stagger-delay: 0.05s;
  --stagger-duration: 0.5s;
  --stagger-easing: cubic-bezier(0.4, 0, 0.2, 1);
  --stagger-from-translate-y: 15px;
  --stagger-from-opacity: 0;
  --stagger-to-translate-y: 0;
  --stagger-to-opacity: 1;
}
```

- Elements fade in + translate Y (15px → 0)
- Each child element delays by 0.05s

### 9.2 Hover Effects

| Element | Effect |
|---------|--------|
| Facility Card | Scale 1.05, overlay darken, title shift up |
| Button | Scale 1.05, shadow glow |
| Arrow Link | Arrow translates right 4px |
| Nav Link | Underline slide-in from left |
| Image | Scale 1.08 within overflow:hidden container |
| Membership Card | Border glow, slight lift |

### 9.3 Scroll Effects

- Header: Becomes solid background (`#2E8B57`) after scrolling past hero
- Sections: Fade-in-up on scroll into viewport
- Parallax: Subtle on hero background images
- Floating ticket button: Appears after scrolling past hero

### 9.4 Loading States

- Images: Fade from opacity 0 → 1 over 1s
- Sliders: Swiper lazy loading with blur-up placeholder
- Booking: Skeleton loader for ticket options
- Payment: Spinner + "Memproses..." text

---

## 10. Assets Requirements

### 10.1 Fonts

| Asset | Format | License |
|-------|--------|---------|
| Mikado Black | TTF / WOFF2 | HVD Fonts (commercial) |
| Mikado Regular | TTF / WOFF2 | HVD Fonts (commercial) |
| Roboto | WOFF2 | Google Fonts (OFL) |

### 10.2 Images

**Hero Backgrounds:**
- `slide_kolam@3x.png` — Aerial kolam renang
- `slide_danau@3x.png` — Pemandangan danau sore
- `slide_gorengan@3x.png` — Gorengan hangat / area jajanan
- `slide_camping@3x.png` — Camping & RC Boat
- `slide_award@3x.png` — Momen ATWI 2023

**Facility Cards:**
- `fasilitas_kolam.png` — Kolam renang
- `fasilitas_danau.png` — Danau & view
- `fasilitas_camping.png` — Camping ground
- `fasilitas_rcboat.png` — RC Boat
- `fasilitas_mushola.png` — Mushola
- `fasilitas_gorengan.png` — Jajanan / gorengan

**Visitor Moments:**
- `visitor_1.png` through `visitor_5.png` — UGC photos

**Nearby:**
- `nearby_museum.png` — Museum Mulawarman
- `nearby_kutailama.png` — Kutai Lama
- `nearby_tenggarong.png` — Tenggarong

**UI Graphics:**
- `text_meetourstars.png` — Section title graphic
- `letsgotamanseri` — Banner graphic
- `btn_icon_arrow.svg` — Arrow icon
- `ticket_btn.svg` — Floating ticket icon

### 10.3 Logo

- Primary: "Taman Seri" wordmark + leaf/water ripple icon
- White version: For footer and dark backgrounds
- Dimensions: 203px width, max 90px height
- Format: SVG preferred, PNG fallback

---

## 11. Responsive Behavior

### Desktop (1170px+)
- Full 3-column facility grid
- 3-column nearby carousel
- Side-by-side footer columns (4-5 columns)
- Header: All items visible
- Ticket modal: Centered, 600px wide

### Tablet (850px)
- 2-column facility grid
- 2-column nearby carousel
- Footer: 2×2 grid
- Header: Search + language visible, menu collapsed
- Ticket modal: Centered, 80% width

### Mobile (549px)
- Single column everything
- 1-column carousel
- Hamburger menu
- Footer: Stacked single column
- Map: Full width, 400px height
- Ticket modal: Full-screen bottom sheet
- Floating ticket button: 56px circular, bottom-right

---

## 12. Accessibility

- Color contrast: WCAG AA compliant
- Focus states: `2px solid #FFC20E` on all interactive elements
- Skip to content link
- Alt text on all images
- Language: `lang="id"` default, `lang="en"` toggle
- ARIA labels on sliders, buttons, forms
- Keyboard navigation full support

---

## 13. SEO & Meta

- Title: "Taman Seri Loa Tuwi — Wisata Alam & Kolam Renang Keluarga di Kukar"
- Description: Destinasi wisata keluarga di Tenggarong Seberang, Kutai Kartanegara. Kolam renang, danau, camping, RC boat. HTM hanya Rp 10.000.
- Schema.org: Organization, TouristAttraction, LocalBusiness, Offer
- Open Graph: Custom images per page
- Canonical: Set per language
- Sitemap: Auto-generated

---

## 14. Additional Pages

### 14.1 Facility Detail Page Template

**Hero:**
- Full-width image with title overlay
- "Pesan Tiket" primary CTA

**Content Sections:**
1. Tentang — Deskripsi fasilitas
2. Galeri Foto — Carousel
3. Harga & Tiket — Pricing table
4. Jam Operasional — Schedule
5. FAQ — Accordion
6. Testimoni — Visitor reviews

### 14.2 Membership Page

**Hero:**
- "Gabung Seri Circle" title
- Stats: total member, event held

**Tier Comparison:**
- Side-by-side comparison table
- Sticky CTA column

**Sign-up Form:**
- Tier selection
- Personal details
- Payment
- Digital card generation

### 14.3 About / Contact Page

**Layout:**
- Contact form
- HQ info card (address, hours)
- Embedded map
- Social media links

---

## 15. Notes for Developers

1. **Hero Slider**: Swiper instance, `effect: 'slide'`, `speed: 500`, `autoplay: {delay: 5000}`
2. **Font Loading**: `@font-face` dengan `font-display: swap`. Preload Mikado Black.
3. **Map**: Leaflet dengan OpenStreetMap tiles. Custom marker HTML div.
4. **Stagger Animation**: `.ux-stagger` class pada parent container.
5. **Transparent Header**: `.has-transparent` class, jadi solid via scroll listener.
6. **Ticket Booking**: React/Vue component atau vanilla JS state machine. Persist di sessionStorage.
7. **Membership**: Integrasi payment gateway (Midtrans / Xendit). QR code dengan `qrcode.js`.
8. **Image Optimization**: WebP dengan PNG fallback. Lazy load below-fold.
9. **i18n**: Semua text user-facing pakai translation keys (ID / EN).
