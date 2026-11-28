# 18 — Landing/Commercial Dizayn Xətti (Product Landing Standartı)

> **ƏSAS TƏLƏB:** ZeStudio-nun **daxili məhsullarının (product)** marketinq/commercial saytları — landing üzü — bu sənəddəki **vahid Landing xəttini** izləyir. Xətt məhsuldan-məhsula **DƏYİŞMİR**: bütün məhsul landinqləri (single-page və ya multi-page) bir ailə kimi görünür. Mənbə/etalon: **dev.zestudio.az (ZDEV)** — tokenlər canlı saytdan çıxarılıb və aşağıda **birəbir** verilir.
>
> Bu sənəd **öz-özlüyündə kifayət edir** — xarici fayl və ya serverdən asılılıq yoxdur: bütün tokenlər, struktur lüğəti və qaydalar buradadır.

---

## 1. Əhatə dairəsi — bu xətt HANSILARA aiddir

| Layihə növü | Landing xətti tətbiqi |
|-------------|----------------------|
| **`product` — ZeStudio daxili məhsulları** (abunəliklə satılan SaaS: CRM, Task Management, ERP, Wiki və s.) | **MƏCBURİ.** Hər məhsulun landing/commercial üzü (marketinq saytı — single-page və ya multi-page) bu standarta 100% uyğun qurulur. |
| **`client` — sifariş layihələri** | **Yalnız DEFAULT başlanğıc nöqtəsi.** Müştərinin brend kimliyi (rəng, şrift, loqo, layout) üstündür; bu xətt ancaq müştəri kimliyi olmadıqda ilkin şablon kimi işlənə bilər. Keyfiyyət qaydaları (responsivlik, kontrast, `prefers-reduced-motion` və s.) yenə məcburidir. |

### 1.1 Panel xəttindən (07-ui-ux.md) fərq — QARIŞDIRMA

Hər `product` məhsulunun **İKİ ÜZÜ** var və hər üzün **öz ayrı standartı** var:

| | **Landing üzü (BU SƏNƏD — 18)** | **Panel üzü ([07-ui-ux.md](07-ui-ux.md))** |
|---|---|---|
| Nədir | Login-dən **əvvəlki** marketinq/commercial sayt | Login-dən **sonrakı** ana panel (dashboard) |
| Məqsəd | Satış, təqdimat, abunəlik konversiyası | Gündəlik iş, data ilə əməliyyat |
| Tema | **Dark-first** (`data-theme="dark"` default) + light toggle | Light default + tam dark mode (`.dark` class) |
| Vizual dil | Aurora fon, glass, marquee, hero mock, qradiyent vurğular | Kətan fonu, sidebar, header, AG Grid, UI kit |
| Komponentlər | Bu sənəddəki struktur lüğəti (§4) | Paketin `design/ui-kit/` komponentləri |

- ❌ **Landing-də panel komponentləri İŞLƏNMİR:** sidebar, header axtarış pill-i, AG Grid, tile card, UI kit form komponentləri landinqə daxil edilmir.
- ❌ Panel-də landing komponentləri (aurora, marquee, pricing kartları) işlənmir.
- **Kəsişən yeganə nöqtə:** brend dəyərləri (qızıl primary, aksentlər, Plus Jakarta Sans) — hər iki xətdə eynidir.
- Landing-dən panelə keçid: nav-dakı **login CTA** (`.nav__login`) → məhsulun paneli (`app.` və ya `/app` — layihəyə görə).

---

## 2. Design Tokens (Məcburi — birəbir kopyalanır)

Landing **dark-first**-dir: `<html data-theme="dark">` default, light variantı istifadəçi toggle-ı ilə (`data-theme="light"`). Tema atributu `localStorage`-də persist edilir. Aşağıdakı CSS dəyişənləri **dəyişdirilmədən** layihəyə kopyalanır:

```css
:root{--bg:#0b0f14;--bg-2:#090c11;--surface:#131a22;--surface-2:#1a222c;--surface-3:#0e141b;
--border:#ffffff14;--border-strong:#ffffff24;
--primary:#f7b400;--primary-hover:#ffc21f;--primary-soft:#2a2206;--primary-border:#f7b40061;--on-primary:#1a1400;
--accent:#2dd4bf;--teal:#2dd4bf;--violet:#c084fc;--sky:#38bdf8;
--text:#e6edf3;--text-2:#b9c2cc;--muted:#8b98a5;--faint:#5b6672;
--success:#22c55e;--warning:#fb923c;--danger:#f87171;--info:#38bdf8;
--sp-xs:4px;--sp-sm:8px;--sp-md:16px;--sp-lg:24px;--sp-xl:32px;--sp-2xl:48px;--sp-3xl:80px;
--radius-sm:8px;--radius-md:12px;--radius-lg:16px;--radius-xl:24px;--radius-pill:999px;
--font-base:"Plus Jakarta Sans",-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
--font-mono:"JetBrains Mono",ui-monospace,"SF Mono",Menlo,monospace;
--t-fast:.15s ease-out;--t-base:.25s cubic-bezier(.23,1,.32,1);--t-slow:.6s cubic-bezier(.23,1,.32,1);
--glass-bg:#131a228c;--glass-border:#ffffff1a;--max-w:1180px;
--shadow-lg:0 24px 60px -12px #0000008c;
--shadow-glow:0 0 0 1px var(--primary-border),0 20px 50px -10px #f7b4002e}
[data-theme=light]{--bg:#f4f6f9;--bg-2:#eaeef3;--surface:#fff;--surface-2:#fff;--surface-3:#eef1f5;
--border:#0f17201a;--border-strong:#0f17202e;--primary-soft:#fbefc9;--primary-border:#f7b40080;
--text:#1a2230;--text-2:#3c4757;--muted:#6b7785;--faint:#9aa6b2;
--glass-bg:#ffffffa6;--glass-border:#0f172014;--shadow-lg:0 24px 60px -16px #0f172a2e}
```

### 2.1 Token izahları

**Fon və səthlər (dark → light avtomatik keçir):**
- `--bg` / `--bg-2` — səhifə fonu (iki ton — bölmə növbələnməsi üçün, bax §4.5).
- `--surface` / `--surface-2` / `--surface-3` — kart/panel səthləri (yüksəklik iyerarxiyası: surface-2 ən qabarıq).
- `--border` / `--border-strong` — alpha əsaslı sərhədlər (dark-da ağ-alpha, light-da tünd-alpha) — hər iki temada avtomatik işləyir, ayrıca dark override lazım deyil.

**Primary — qızıl (ŞİRKƏT QAYDASI, MÜZAKİRƏSİZ):**
- `--primary: #f7b400` (qızıl), hover `--primary-hover: #ffc21f`.
- **Qızıl üzərində mətn HƏMİŞƏ TÜND:** `--on-primary: #1a1400`. **Qızıl fonda AĞ MƏTN QADAĞANDIR** — kontrast keçmir (WCAG AA uğursuz). Bu, düymə, badge, featured pricing kartı — qızıl fonun İSTƏNİLƏN istifadəsinə aiddir.
- **`--on-primary` TEMADAN ASILI DEYİL:** `[data-theme=light]` blokunda override YOXDUR — qızıl fon hər iki temada eyni qaldığı üçün üstündəki mətn də hər iki temada `#1a1400` qalır. Dark temada "mətni ağart" cəhdi QADAĞANDIR.
- `--primary-soft` — qızılın zəif fonu (badge/eyebrow fonları üçün): dark `#2a2206`, light `#fbefc9`.
- `--primary-border` — qızıl alpha sərhəd (glow, focus ring, vurğulu kart sərhədi).

**Aksentlər:** teal `#2dd4bf` (= `--accent`), violet `#c084fc`, sky `#38bdf8` — ikonlar, aurora blobları, feat-card vurğuları üçün. Semantic: success/warning/danger/info — yalnız məna daşıyanda (məs. pricing-də "✓" siyahı işarələri).

**Mətn iyerarxiyası (4 pillə):** `--text` (başlıq/əsas) → `--text-2` (ikinci dərəcəli) → `--muted` (köməkçi) → `--faint` (ən zəif — ayırıcılar, meta). Rəngli fonda boz mətn işlənmir (bax §6).

**Spacing şkalası (8pt grid uyğun):** `--sp-xs` 4 → `--sp-sm` 8 → `--sp-md` 16 → `--sp-lg` 24 → `--sp-xl` 32 → `--sp-2xl` 48 → `--sp-3xl` 80. Bölmələr arası şaquli boşluq `--sp-3xl` (mobil ~`--sp-2xl`); kart daxili `--sp-lg`/`--sp-xl`. Şkaladan kənar ixtiyari px dəyərləri işlənmir.

**Radius şkalası:** `--radius-sm` 8 (chip/kiçik) → `--radius-md` 12 (düymə/input) → `--radius-lg` 16 (kart) → `--radius-xl` 24 (böyük kart/mock/band) → `--radius-pill` 999 (pill/badge/marquee elementi).

**Motion şkalası:**
- `--t-fast` .15s ease-out — hover/rəng keçidləri.
- `--t-base` .25s `cubic-bezier(.23,1,.32,1)` — standart keçidlər (transform/opacity).
- `--t-slow` .6s eyni əyri — reveal/böyük giriş animasiyaları.
- Easing əyrisi `cubic-bezier(.23,1,.32,1)` — yumşaq yavaşlayan (ease-out-quint tipli). ❌ Bounce/elastik/overshoot easing QADAĞAN.

**Konteyner:** `--max-w: 1180px` — bütün bölmə məzmunu bu maksimum endə mərkəzlənir (`margin-inline:auto` + yan padding `--sp-lg`, mobil `--sp-md`). Tam-en (full-bleed) yalnız fon qatları, marquee və cta-band fonu üçündür — mətn məzmunu həmişə 1180 daxilində.

**Glass:** `--glass-bg` + `--glass-border` + `backdrop-filter: blur(...)` — yalnız hədəfli yerlərdə (scrolled nav, hero mock, back-top). Hər kartı şüşə etmək qadağandır.

**Kölgələr:** `--shadow-lg` — qabarıq kartlar; `--shadow-glow` — qızıl işıltı (featured pricing, hero mock, CTA vurğusu). Kölgə həmişə alpha əsaslıdır — saf qara blok kölgə yox.

---

## 3. Tipoqrafiya (Məcburi)

- **Plus Jakarta Sans** — bütün UI/başlıq/body mətn (`--font-base`). **Self-hosted** (`@font-face`, `woff2`, `font-display: swap`) — Google Fonts CDN-dən RUNTIME asılılıq yoxdur. **`latin-ext` subset MƏCBURİ** — Azərbaycan hərfləri (ə, ğ, ı, ö, ş, ü, ç) üçün; yoxdursa AZ mətn fallback şriftə düşür və brend pozulur.
- Çəkilər: body 400/500; başlıqlar 700–800; hero başlıq 800, sıx `letter-spacing` (-0.02em civarı), `line-height` 1.05–1.15.
- **JetBrains Mono** (`--font-mono`) — **YALNIZ** kod nümunələri, API endpoint-lər, terminal görüntüləri, texniki rəqəmsal vurğular (məs. hero-stats rəqəmləri texniki xarakter daşıyırsa). ❌ Body mətndə, başlıqlarda, naviqasiyada mono QADAĞAN.
- Wordmark: Plus Jakarta Sans 700–800 (xüsusi display şrifti sonradan əlavə oluna bilər — bax [14-branding-animation.md](14-branding-animation.md)).
- Ölçü iyerarxiyası (referans): hero başlıq `clamp(2.2rem, 5vw, 3.6rem)`; section-title `clamp(1.6rem, 3vw, 2.2rem)`; body 1rem; sub/meta 0.9–0.95rem `--muted`. `clamp()` ilə fluid ölçü — ayrıca mobil font override-larını minimuma endirir.

---

## 4. Səhifə anatomiyası — struktur lüğəti (bölmə-bölmə)

Aşağıdakı sinif ailələri ZDEV-dən (dev.zestudio.az) çıxarılmış **real komponent lüğətidir**. Yeni məhsul landinqi bu bölmələrdən yığılır; bölmələrin sırası tövsiyədir (hero → sosial sübut → dəyər → proses → dərinlik → qiymət → CTA → footer), amma hər bölmənin daxili qaydası **sabitdir**.

### 4.1 Fon qatı — `.aurora` + `.grid-overlay`
- `.aurora` — **3 blur blob**: qızıl (`--primary`), teal (`--teal`), violet (`--violet`); böyük `border-radius:50%`, güclü `filter: blur(...)`, aşağı opacity, **yavaş float** animasiyası (onlarla saniyəlik dövr).
- `.grid-overlay` — zəif xətli tor (border rəngində, çox aşağı opacity).
- Hər ikisi `position:fixed/absolute`, **məzmunun arxasında** (`z-index` mənfi/aşağı), **`pointer-events:none`** — kliklərə mane olmur.
- `prefers-reduced-motion`-da blob animasiyası dayandırılır (statik qalır).

### 4.2 Naviqasiya — `.nav`
- `position: sticky; top: 0` — həmişə görünür.
- **Başlanğıc halı şəffaf**; scroll aşağı gedəndə `--scrolled` modifikatoru əlavə olunur → **glass fon** (`--glass-bg` + `backdrop-filter: blur`) + alt `--border` sərhədi. Keçid `--t-base` ilə.
- Tərkib: solda **loqo + wordmark**; ortada `.nav__links` (səhifə bölmələrinə anchor və ya multi-page-də səhifə linkləri); sağda əməliyyat klasteri bu sırayla: **dil seçici `.lang`** (az/en dropdown — bax §5.5) → **tema keçidi** (`.icon-btn`, ay/günəş ikonu — dark-first saytda light varianta keçid; **üzən/floating tema düyməsi QADAĞANDIR** — tema idarəsi yalnız nav-dadır) → **"Daxil ol"** (`.btn--ghost`) → **`.nav__login`** — panelə giriş/qeydiyyat CTA-sı (`.btn--primary.glossy` — qızıl + tünd mətn). Login CTA **hər landinqdə MƏCBURİDİR** — məhsulun ana panelinə aparır.
- **Klaster ölçü qaydası (MƏCBURİ):** nav-ın sağındakı **BÜTÜN kontrollar eyni hündürlükdədir — 40px** (`.lang`, `.icon-btn`, `.btn--ghost`, `.btn--primary`). Fərqli hündürlüklü elementlər yan-yana QADAĞANDIR — klaster bir xətt kimi oxunmalıdır. İkon düymələr kvadrat (40×40), mətnli düymələr `height:40px; padding:0 20–22px`, hamısı `--radius-pill`. (`.btn--lg` yalnız hero/CTA-band-dadır — nav-da işlənmir.)
- **Mobil (<768px):** linklər gizlənir → **burger** düyməsi (`.icon-btn`) → tam-en açılan menyu (glass fon, şaquli linklər, dil seçici və login daxil). Escape + kənara klik ilə bağlanır; açıq olanda body scroll kilidlənir.

### 4.3 Hero — `.hero`
İki sütunlu grid (mobildə yığılır: copy üstdə, mock altda):
- `.hero__copy` — sol sütun:
  - Başlıq: açar söz/ifadə **`.grad-text`** ilə vurğulanır — qızıl→aksent qradiyent mətn (`background-clip:text`). Qradiyent yalnız 1–3 sözə, bütün başlığa yox.
  - Sub — `--text-2`, 1–2 cümlə, konkret dəyər təklifi.
  - **CTA cütü:** `.btn--primary.btn--lg` (əsas — "Başla/Qeydiyyat") + `.btn--ghost.btn--lg` (ikinci — "Demo/Ətraflı"). Yalnız İKİ CTA — üçüncü yox.
- `.hero__mock` — sağ sütun: **məhsulun real interfeys görüntüsü** (panel skrinşotu və ya stilizə mock kartı) `--radius-xl` kart içində, `--shadow-lg`/`--shadow-glow`, **`.float-y`** yavaş üzmə animasiyası. Mock **məhsulun özüdür** — stok illüstrasiya yox.
  - **3D tilt (§4.6 sistemi) + float birlikdə:** eyni elementdə iki `transform` toqquşur (animasiya hover transform-unu üstələyir) → **float animasiyası VALİDEYNDƏ** (`.hero__mock`, o həm də `perspective:900px` daşıyır), **tilt kartın özündə** (`.mock-card`, `transform-style:preserve-3d`). Hover-da tilt + sərhəd/kölgə qızıla keçir.
- `.hero__stats` — 2–4 rəqəm+etiket cütü (məs. "500+ istifadəçi"): rəqəm böyük/qalın (texniki xarakterlidirsə `--font-mono` icazəli), etiket `--muted`.
- `.hero__trust` — kiçik etibar sətri (müştəri loqoları / "X şirkət istifadə edir").

### 4.4 Marquee — `.marquee`
- Üzən (avto-sürüşən) tək sətir: müştəri adları / inteqrasiya alətləri / texnologiyalar, aralarında **ulduz (✦ tipli) ayırıcı**.
- Sonsuz loop: məzmun 2 dəfə təkrarlanır, `transform: translateX` keyframe ilə sürüşür; kənarlarda fade mask.
- `prefers-reduced-motion`-da animasiya dayanır (statik sətir və ya səssiz overflow).

### 4.5 Bölmə karkası — `.section` / `.section-head`
- `.section` — standart bölmə: şaquli padding `--sp-3xl`, məzmun `--max-w` konteynerdə.
- `.section--alt` — **növbəli fon** (`--bg-2` / `--surface-3` tonu) — bölmələr bir-birindən vizual ayrılır; ard-arda iki eyni fonlu bölmə gəlmir.
- `.section-head` — hər bölmənin başlıq bloku (mərkəzləşmiş və ya sola yaslanmış, bölmə boyu vahid):
  - `.eyebrow` — üst-etiket: kiçik pill (`--primary-soft` fon + `--primary` mətn və ya sərhəd), uppercase/letter-spacing, bölmənin mövzu adı.
  - `.section-title` — bölmə başlığı (700–800).
  - `.section-sub` — 1–2 cümlə izah, `--text-2`/`--muted`.

### 4.6 Feature grid — `.feat-card`
- Grid: desktop 3 sütun (4-ə qədər icazəli), tablet 2, mobil 1.
- Hər `.feat-card`: **ikon** (aksent rəngli — teal/violet/sky/qızıl növbələnə bilər, `--primary-soft` tipli yumşaq fon plaketdə) + **başlıq** + **qısa təsvir** (`--text-2`).
- Səth: `--surface` + `--border` + `--radius-lg`; **hover:** yüngül qalxma (`translateY(-2..4px)`) + `--shadow-glow`/sərhəd güclənməsi, keçid `--t-base`. Hover-də yalnız transform/kölgə/sərhəd dəyişir — layout sıçramır.
- **Kursor-izləmə + 3D tilt (standart davranış):** hər karta aksent `--c` verilir (qızıl/teal/violet növbələnir); hover-da kursorun altında `--c` tonlu **glow** yanır (`::before` radial, `--mx/--my` JS ilə) və kart **3D əyilir** (`rotateX(--rx) rotateY(--ry)`, amplituda ≤ ±3°; grid `perspective:900px`, kart `transform-style:preserve-3d`); sərhəd/kölgə `--c` tonuna keçir. JS snippet və qaydalar 07-ui-ux §6.1c ilə eynidir; `prefers-reduced-motion`-da izləmə/tilt söndürülür.
- ❌ Kart içində ikinci kart yuvalanması qadağan (bax §6).

### 4.7 Steps — `.steps`
- "Necə işləyir" bölməsi: **nömrəli addımlar** (3–4 addım) + addımları birləşdirən **xətt** (üfüqi desktop / şaquli mobil).
- Nömrə dairəsi: `--primary-soft` fon + `--primary` rəqəm (və ya qızıl fon + `--on-primary` TÜND rəqəm); başlıq + qısa izah.
- Addımlar `.reveal` ilə ardıcıl (stagger) görünür.

### 4.8 Core/dərinlik bölməsi — `.sec-layout` + `.sec-ring`
- İki sütunlu layout: bir tərəf **mətn + siyahı** (başlıq, maddələr — hər maddə ikon/işarə ilə), digər tərəf **`.sec-ring`** vizualı.
- `.sec-ring` — **konsentrik halqalı** dekorativ vizual: mərkəzdə məhsul ikonu/qlifi, ətrafında 2–3 halqa (`--border`/`--primary-border` sərhədli dairələr), halqalar üzərində kiçik aksent nöqtələr/ikonlar; yavaş fırlanma icazəli (reduced-motion-da dayanır).
- Multi-page landinqdə bu bölmə ayrıca "Product/Features" səhifəsinə genişlənə bilər — karkas eyni qalır.

### 4.9 Pricing — `.price-grid` + `.price-card` (abunəlik planları)
- Product məhsulları **abunəliklə satılır** → pricing bölməsi landinqdə olmalıdır (qiymət hələ yoxdursa "Bizimlə əlaqə" planı ilə).
- `.price-grid` — 2–4 plan kartı (desktop yanaşı, mobil şaquli).
- `.price-card` tərkibi (sabit sıra): plan adı → qiymət (böyük, 700–800; period `--muted` — "/ay") → qısa təsvir → **✓ siyahı** (`--success` və ya `--primary` işarə) → **CTA düyməsi**.
- `--featured` modifikatoru — **vurğulu plan** (tövsiyə olunan): `--primary-border` sərhəd + `--shadow-glow`, üstündə **badge** ("Populyar"), yüngül böyütmə/qaldırma. Featured kartın CTA-sı `.btn--primary` (qızıl + **tünd mətn**), digərləri `.btn--ghost`. Yalnız BİR plan featured olur.
- **Kursor-izləmə + 3D tilt** (§4.6 ilə eyni sistem): hover-da kursorun altında qızıl glow + `rotateX/rotateY` ≤±3° + qalxma və rəngli kölgə. Grid-ə `perspective:900px`, karta `transform-style:preserve-3d`.
- Qiymət dəyişənləri (aylıq/illik toggle) istəyə bağlıdır; varsa keçid `--t-base` ilə, layout sıçramadan.

### 4.10 CTA band — `.cta-band`
- Footer-dən əvvəl **son çağırış zolağı**: `--radius-xl` böyük kart və ya tam-en zolaq, arxasında **qızıl glow fon** (radial `--primary` alpha), mərkəzdə güclü başlıq + 1 cümlə + `.btn--primary.btn--lg`.
- Qızıl dolgu fon işlənirsə üstündəki bütün mətn **`--on-primary` (tünd)** olur.
- **3D tilt (§4.6 sistemi), zəif amplituda:** band böyük səthdir → `--tilt-max: 1.5` (≤±1.5°) + yüngül qalxma və qızıl kölgə; valideyn bölməyə `perspective: 1400px`.

### 4.11 Footer — `.footer`
- **Çoxsütunlu:** sol blokda loqo + qısa təsvir; sütunlarda linklər (Məhsul / Resurslar / Şirkət / Hüquqi — layihəyə görə); altda alt-sətir (© il, hüquqi linklər, sosial ikonlar).
- Loqo **dark/light variantı** ilə — tema toggle-a uyğun dəyişir.
- **`.footer__by` — "Hazırlayan · ZE Studio" imzası MƏCBURİDİR** (hər product landinqində, alt-sətrin sağında) — dizayn **birəbir sabitdir** (etalon: dev.zestudio.az):
  ```html
  <a class="footer__by" href="https://zestudio.az/" target="_blank" rel="noopener noreferrer">
    <span class="footer__by-label">Hazırlayan</span> <!-- en: "Developed by" (i18n) -->
    <img class="footer__by-logo footer__by-logo--dark"  src="/brand/zestudio-logo.webp"       alt="ZE Studio" width="104" height="28" loading="lazy">
    <img class="footer__by-logo footer__by-logo--light" src="/brand/zestudio-logo-black.webp" alt="ZE Studio" width="104" height="28" loading="lazy">
  </a>
  ```
  - **Pill:** `inline-flex; gap:10px; padding:6px 12px 6px 14px; border:1px solid transparent; border-radius:var(--radius-pill)`.
  - **Hover:** `border-color:var(--border-strong)` + `background:var(--surface)` + qalxma; üstəgəl **glossy sheen** (`::before`: `linear-gradient(rgba(255,255,255,.16), transparent 55%)`, yalnız hover-da) və **3D tilt** (`rotateX/rotateY` ≤±3°, 07 §6.1c JS mexanizmi ilə; reduced-motion-da söndürülür) + zəif qızıl kölgə.
  - **Etiket:** `--muted`, 13px, `white-space:nowrap`; az: "Hazırlayan", en: "Developed by".
  - **Loqo:** hündürlük **26px**; iki variant — ağ `zestudio-logo.webp` (dark temada) / qara `zestudio-logo-black.webp` (light temada), `display` ilə keçir. Fayllar bu paketin **`brand/`** qovluğundadır. Kanonik mənbələr (loqo yenilənərsə buradan götür): ağ — **https://zestudio.az/assets/images/zestudio-logo.webp**; qara — **https://zestudio.az/assets/images/logo/zestudio-logo-black.webp**.
  - Bu imza silinmir, gizlədilmir, opacity ilə görünməz edilmir.

### 4.12 Mikro-elementlər
| Sinif | Təyinat | Qayda |
|-------|---------|-------|
| `.reveal` | Scroll-da görünmə | `IntersectionObserver` ilə; başlanğıc `opacity:0` + kiçik `translateY`; görünəndə `--t-slow` keçid. **Yalnız transform/opacity** animasiya olunur. |
| `.float-y` | Yavaş şaquli üzmə | Hero mock və dekorativ elementlər; 4–8s dövr, kiçik amplituda (≤12px). |
| `.back-top` | Yuxarı qayıt düyməsi | Sağ-alt, scroll müəyyən dərinlikdə görünür; glass fon; smooth scroll. |
| `.badge` | Kiçik etiket | `--radius-pill`; ton fonu (`--primary-soft` / aksent alpha) + uyğun mətn rəngi. |
| `.btn--primary` | Əsas düymə | Fon `--primary`, mətn **`--on-primary` (TÜND)**, hover `--primary-hover`; keçid `--t-fast`, yalnız rəng/kölgə. |
| `.btn--ghost` | İkinci düymə | Şəffaf fon + `--border-strong` sərhəd + `--text`; hover-də sərhəd/fon güclənir. |
| `.btn--lg` | Böyük ölçü modifikatoru | Hero/CTA-band/pricing CTA-larında. |
| `.glass` | Şüşə səth | `--glass-bg` + `--glass-border` + blur; yalnız hədəfli (nav, mock, back-top). |
| `.glossy` | Qızıl elementlərdə parıltı | Daxili üst işıq (`box-shadow: inset 0 1px 0 rgba(255,255,255,.5)`) + gloss overlay (`::before`: `linear-gradient(rgba(255,255,255,.42), transparent 55%)`, radius miras, `pointer-events:none`). Qızıl CTA/badge-lərdə. Mətn kontrastını pozmur (07-ui-ux §6.1 ilə eyni sistem). |
| `.glossy-card` | Kart parıltısı | Üst kənarda 1px işıq xətti + künc radial sheen — featured pricing kartı və hero mock-da. Kütləvi tətbiq yox. |
| `.tool-chip` | Alət/inteqrasiya çipi | Chip buludu (inteqrasiyalar/texnologiyalar bölməsi): pill, `--surface` fon, ikon+ad; hover-də yüngül vurğu. |
| `.icon-btn` | İkon düyməsi | Tema toggle, burger, sosial linklər; ≥44×44px toxunma hədəfi. |

---

## 5. Davranış qaydaları (Məcburi)

### 5.1 Sticky nav scroll halı
- Nav sticky; `scrollY` müəyyən həddi (≈8–24px) keçəndə `--scrolled` sinfi əlavə/çıxarılır (scroll listener passive, və ya `IntersectionObserver` sentinel ilə).
- `--scrolled` halında: glass fon + blur + alt sərhəd; hündürlük yüngül azala bilər. Keçid `--t-base`.

### 5.2 Reveal animasiyaları
- Bütün bölmə girişləri `.reveal` ilə — `IntersectionObserver` (scroll listener-də layout ölçmə yox).
- **YALNIZ `transform` və `opacity`** animasiya olunur (kompozitor qatı — reflow yaratmır). ❌ `top/left/width/height/margin` animasiyası qadağan.
- Qonşu elementlərdə stagger (ardıcıl gecikmə) 60–120ms; bir element yalnız bir dəfə reveal olunur.
### 5.2.1 ⚠️ MƏCBURİ NAXIŞ — reveal WRAPPER-də, tilt KARTIN ÖZÜNDƏ

`.reveal` (scroll animasiyası) və 3D tilt **eyni elementdə birləşdirilmir** — hər ikisi `transform` işlədir və iki nasazlıq yaranır:

1. **Ləğvetmə:** `.reveal.is-visible{transform:none}` (0,2,0) CSS-də kart hover qaydasından sonra gəlirsə, eyni spesifiklikli `.feat-card:hover{transform:…}` ləğv olunur → tilt ümumiyyətlə işləmir.
2. **Donma:** stagger üçün verilən `transition-delay` hover transform-una da düşür; `mousemove` dəyəri fasiləsiz dəyişdiyi üçün gecikmə hər dəfə **sıfırlanır** və tilt heç vaxt başlamır. Simptom: tilt yalnız `.reveal`/`transition-delay` daşımayan kartlarda (məs. hero mock, birinci kart) işləyir — qalanları "ölü" görünür.

**Həll (qayda):** reveal-i **wrapper**-ə çıxar, tilt kartın özündə qalsın — hero mock-dakı float/tilt ayrılması ilə eyni prinsip:
```html
<div class="reveal" style="transition-delay:.08s">      <!-- reveal + stagger burada -->
  <div class="feat-card" style="--c:#2dd4bf"> … </div>  <!-- tilt + --c burada -->
</div>
```
```css
.feat-grid > .reveal, .price-grid > .reveal { display:flex; perspective:900px }
.feat-grid > .reveal > .feat-card, .price-grid > .reveal > .price-card { flex:1 }
.cta-sec .reveal { perspective:1400px }
```
- **`perspective` də wrapper-ə keçir** — kart artıq grid-in birbaşa övladı olmadığı üçün grid-dəki `perspective` ona təsir etmir (tilt yastı görünərdi).
- Wrapper grid elementi olur (`display:flex`), kart onu tam doldurur (`flex:1`) — layout dəyişmir.

### 5.3 `prefers-reduced-motion` (MƏCBURİ)
```css
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important;scroll-behavior:auto!important}
}
```
- Aurora float, marquee, float-y, sec-ring fırlanması, reveal — hamısı dayanır/ani olur; məzmun tam görünən qalır (opacity 0-da ilişib qalmır).

### 5.4 Responsivlik
- Breakpoint-lər: 320px+ (mobil), 768px+ (tablet), 1024px+ (laptop), 1440px+ (desktop). Heç bir element kənara qaçmır — horizontal scroll YOX.
- **<768px:** nav linkləri → burger menyu (§4.2); hero iki sütun → tək sütun (copy üst); feat/price grid-lər → tək sütun; steps xətti → şaquli; sec-layout → şaquli (vizual altda və ya gizli); bölmə padding `--sp-3xl` → `--sp-2xl`.
- Toxunma hədəfləri ≥ 44×44px; şəkillər `max-width:100%` + `height:auto`; hero mock mobldə kiçilir, kəsilmir.

### 5.5 Dil seçici (i18n)
- **`az` DEFAULT, `en` ikinci** — nav-da `.lang` dropdown (bayraq/kod + ad). Seçim persist (localStorage / URL prefiksi — layihəyə görə, multi-page-də URL prefiksi üstündür: `/`, `/en/`).
- `<html lang="az">` dinamik yenilənir; hər iki dilin tam tərcüməsi olmadan dil siyahıya əlavə edilmir. Ümumi i18n qaydaları: [12-i18n.md](12-i18n.md).

### 5.6 SEO / OG meta (MƏCBURİ)
- Hər səhifədə: unikal `<title>` (≤60 simvol, məhsul + dəyər), `<meta name="description">` (≤160), canonical URL, `lang`/`hreflang` (az/en).
- **Open Graph + Twitter Card:** `og:title`, `og:description`, `og:image` (1200×630, brend fonlu, məhsul wordmark-ı), `og:url`, `og:type`, `twitter:card=summary_large_image`.
- Semantik HTML: tək `<h1>` (hero başlığı), ardıcıl heading iyerarxiyası, `<nav>/<main>/<section>/<footer>` landmark-ları; şəkillərdə mənalı `alt`.
- `robots.txt` + `sitemap.xml` (multi-page-də mütləq); struktur data (`Organization`, `Product`/`SoftwareApplication` JSON-LD) tövsiyə olunur.

### 5.7 Performans — Lighthouse hədəfi
- **Lighthouse Performance ≥ 90** (mobil profil) — buraxılış şərti. Accessibility/Best Practices/SEO da ≥ 90 hədəflənir.
- Praktiki tələblər: şriftlər self-hosted `woff2` + `font-display:swap` + preload; hero mock şəkli optimallaşdırılmış (`webp/avif`, dəqiq `width/height` — CLS yox); fold-altı şəkillər `loading="lazy"`; JS minimal (landing üçün ağır framework runtime tələb olunmur — statik generasiya/SSG üstündür); üçüncü tərəf skriptləri minimum və `defer`.
- **PWA landing üçün TƏLƏB OLUNMUR** (panel xəttindən fərq) — service worker/manifest məcburi deyil.

---

## 6. QADAĞAN-lar

- ❌ **Qızıl (`--primary`) fon üzərində AĞ mətn** — kontrast keçmir; həmişə `--on-primary: #1a1400` (tünd). İstisna yoxdur (düymə, badge, band, featured kart — hamısında tünd).
- ❌ **Bounce/elastik/overshoot easing** — yalnız §2.1 motion şkalasındakı əyrilər.
- ❌ **Stok-foto yığını** — "ofisdə gülümsəyən insanlar" tipli generik stok şəkillər. Vizuallar: məhsulun real interfeysi (mock/skrinşot), sec-ring tipli dekorativ qrafika, ikonlar.
- ❌ **Kart-içində-kart yuvalanması** — feat-card/price-card daxilində ikinci sərhədli-fonlu kart qatı.
- ❌ **Landing-də panel komponentləri** — sidebar, panel header-i, AG Grid, tile card, UI kit form komponentləri (bax §1.1).
- ❌ Layout xüsusiyyətlərinin animasiyası (`width/height/top/left/margin`) — yalnız transform/opacity.
- ❌ JetBrains Mono-nun body/başlıq/naviqasiyada istifadəsi (yalnız kod/texniki — §3).
- ❌ Google Fonts CDN-dən runtime şrift yüklənməsi (self-hosted məcburi).
- ❌ Şüşə effektinin hər səthə yayılması (yalnız hədəfli — §4.12).
- ❌ Marquee/aurora-nın `prefers-reduced-motion`-u saymamağı.
- ❌ Footer-dən "Built by ZeStudio" imzasının çıxarılması/gizlədilməsi.
- ❌ Token şkalasından kənar ixtiyari rəng/boşluq/radius dəyərləri ("magic number" px-lər).
- ❌ `--max-w:1180px`-dən enli mətn məzmunu (full-bleed yalnız fon/marquee/band fonu).

---

## Landing Yoxlama Siyahısı

- [ ] `<html data-theme="dark">` default; light toggle işləyir və persist olunur (localStorage)
- [ ] §2 token bloku **birəbir** kopyalanıb; şkaladan kənar ixtiyari dəyər yoxdur
- [ ] **Qızıl fonda mətn HƏMİŞƏ tünd (`--on-primary`)** — heç yerdə qızıl üstündə ağ mətn yoxdur
- [ ] Plus Jakarta Sans self-hosted + **latin-ext** (AZ hərfləri düz görünür); JetBrains Mono yalnız kod/texniki
- [ ] Aurora (3 blob: gold/teal/violet) + grid-overlay arxa planda, `pointer-events:none`
- [ ] Nav sticky; scroll-da `--scrolled` glass halı; `.nav__login` panelə giriş CTA-sı var; mobil burger işləyir (Escape + kənara klik + scroll kilidi)
- [ ] Nav sağ klasteri: **bütün kontrollar 40px hündürlükdə** (dil + tema ikonu + ghost + primary); tema keçidi nav-dadır — üzən tema düyməsi YOXDUR
- [ ] `.glossy` yalnız qızıl CTA-larda; sheen mətn kontrastını pozmur
- [ ] Hero: `.grad-text` vurğulu başlıq + sub + **2 CTA** (primary+ghost) + məhsulun real mock-u (`.float-y`) + stats/trust
- [ ] Marquee sonsuz loop, ulduz ayırıcı, reduced-motion-da dayanır
- [ ] Bölmələr `.section`/`.section--alt` növbəli fonla; hər bölmədə `.eyebrow` + `.section-title` + `.section-sub`
- [ ] Feat-card grid (3→2→1), hover yalnız transform/kölgə; kart-içində-kart yoxdur
- [ ] Kursor-izləmə + 3D tilt **BÜTÜN kartlarda İŞLƏYİR** (brauzerdə bir-bir yoxlanılıb!): feat-card ×3, price-card ×3, hero mock, cta-band, footer `.footer__by`; amplituda `--tilt-max` (kiçik/vurğu 3°, böyük səth 1.5°); **reveal wrapper-də, tilt kartda** (§5.2.1) və `perspective` wrapper-dədir; hero-da float valideyndə; `prefers-reduced-motion`-da hamısı sönür
- [ ] Steps nömrəli + birləşdirici xətt (mobil şaquli)
- [ ] Sec-layout + sec-ring dərinlik bölməsi qurulub
- [ ] Pricing: plan kartları + **tək** `--featured` plan (glow + badge + qızıl CTA tünd mətnlə)
- [ ] CTA band glow fonlu; qızıl dolğuda bütün mətn tünd
- [ ] Footer çoxsütunlu; loqonun dark/light variantı; **`.footer__by` "Hazırlayan · ZE Studio" pill-i VAR** (birəbir §4.11: 26px loqo dark/light webp, hover pill + glossy + 3D tilt, zestudio.az linki)
- [ ] Reveal animasiyaları `IntersectionObserver` ilə, **yalnız transform/opacity**, stagger 60–120ms
- [ ] `prefers-reduced-motion` tam dəstəklənir (aurora/marquee/float/reveal dayanır, məzmun görünən qalır)
- [ ] Tam responsiv: horizontal scroll yox, grid-lər mobildə yığılır, toxunma ≥44px
- [ ] Dil seçici: **az default + en**; `<html lang>` yenilənir; seçim persist
- [ ] SEO: unikal title/description, canonical, hreflang, OG/Twitter meta (1200×630 og:image), semantik landmark-lar, tək `<h1>`
- [ ] **Lighthouse Performance ≥ 90** (mobil); şriftlər preload+swap; şəkillər webp/avif + ölçülü (CLS yox); fold-altı lazy
- [ ] Landing-də panel komponentləri (sidebar, AG Grid, UI kit) YOXDUR
- [ ] Stok-foto yığını yoxdur — vizuallar məhsulun özü + dekorativ qrafika
