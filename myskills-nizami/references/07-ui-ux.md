# 07 — UI/UX və Frontend Dizayn Standartları

> **ƏSAS TƏLƏB:** İnterfeys **müasir, sadə, anlaşılan və özü özünü izah edən (self-explanatory)** olmalıdır. İstifadəçi hansı cihazdan daxil olursa olsun, istənilən əməliyyatı **həmin pəncərədən, sadə formada** icra edə bilməlidir. Aydın, asan başa düşülən iş axını hər şeydən vacibdir.
>
> **PANEL XƏTTİ (ZeStudio):** Bu sənəd ZeStudio daxili məhsullarının **ana panel/dashboard üzünün** dizayn xəttidir — fon (dekorativ kətan), sidebar, header, UI kit komponentləri, rəng/tipoqrafiya tokenləri, dark mode. Xətt **SABİTDİR** — məhsuldan-məhsula DƏYİŞMİR; bütün daxili məhsullar bir ailə kimi görünür. Məhsulların **landing (marketinq) üzü** ayrıca xətlə tənzimlənir: [18-landing-design.md](18-landing-design.md). Bu sənəddəki §7–§13 panel xəttinin **tam, öz-özlüyündə kifayət edən** standartıdır. Xəttin hazır faylları (tailwind config, index.css, UI kit komponentləri, layout/sidebar şablonları, fon SVG) **bu standart paketinin öz qovluğundadır**: `design/ui-kit/` (komponentlər + config) və `brand/` (fon və loqo SVG).
>
> **Layihə növü (PROJECT_TYPE):** `product` layihələrində (ZeStudio-nun öz SaaS məhsulları) bu xətt **MƏCBURİ və dəyişməzdir**. `client` layihələrində (sifariş işləri) bu xətt **DEFAULT başlanğıc nöqtəsidir** — vizual kimlik (rəng, şrift, loqo, layout üslubu) müştərinin brendinə görə əvəzlənə bilər; **LAKİN keyfiyyət qaydaları (§1–§6: self-explanatory axın, tam responsivlik, grid/tile card, WCAG kontrast, performans hissi, `prefers-reduced-motion`) hər halda MƏCBURİDİR.**

---

## 1. Fundamental Prinsiplər
- **Self-explanatory axın:** İstifadəçi təlimat oxumadan nə edəcəyini anlamalıdır. Hər ekran öz məqsədini izah etməlidir.
- **Tək pəncərə tamlığı:** Əməliyyat hansı cihazda başlayırsa, orada da bitməlidir — istifadəçini başqa ekrana "atmaq" minimuma endirilir.
- **Kompakt mətn:** Yazılar qısa və konkret. Lazımsız söz yığını yox.
- **Aydın oxunaqlılıq:** Hər şey rahat oxunan, təmiz, sıx olmayan interfeys.

## 2. Responsivlik (Məcburi)
- İnterfeys **tam responsiv** olmalıdır. Bütün cihazlarda (mobil, planşet, laptop, desktop) tam funksional.
- **Heç bir element kənara qaçmamalıdır** — buttonlar, inputlar, kartlar, cədvəllər heç vaxt overflow etməməli, üst-üstə düşməməlidir.
- **Breakpoints:** Mobil (320px+), Tablet (768px+), Laptop (1024px+), Desktop (1440px+).
- `min-width: 0`, `overflow` idarəsi, `flex-wrap`, `max-width: 100%` kimi texnikalarla daşmanın qarşısı alınır.

## 3. Data Göstərimi — Grid (Desktop) vs Tile Card (Mobil) — Məcburi Qayda

> **Qızıl qayda:** Eyni data **iki ayrı görünüşlə** render olunur — desktopda **cədvəl (AG Grid)**, mobildə **tile card**. **Cədvəl mobilə uyğun deyil** — mobil/planşet ekranda AG Grid cədvəli **HEÇ VAXT** göstərilmir (nə kiçildilmiş, nə horizontal scroll-lu).

### 3.1 Keçid qaydası (breakpoint)
| Ekran eni | Görünüş |
|-----------|---------|
| **≥ 1024px** (laptop, desktop) | **AG Grid cədvəl** |
| **< 1024px** (mobil, planşet) | **Tile card** siyahısı |

- Standart keçid `1024px`-də (Tailwind `lg`). Layihə fərqli istəsə → [DECISIONS.md](../project/DECISIONS.md) ADR ilə.
- **Tətbiq = şərti render** (CSS ilə cədvəli gizlətmə, **render etmə**): `useMediaQuery`/container query ilə ya `<DataGrid/>`, ya `<CardList/>`. Mobildə AG Grid DOM-u ümumiyyətlə qurulmur (perf + UX).

```jsx
const isDesktop = useMediaQuery('(min-width: 1024px)');
return isDesktop ? <DataGrid rows={data} /> : <CardList items={data} />;
// Eyni data mənbəyi + eyni filter/sort state — yalnız təqdimat dəyişir.
```

### 3.2 QADAĞAN
- ❌ Mobildə AG Grid cədvəlini **horizontal scroll** ilə göstərmək.
- ❌ Cədvəli kiçildib/zoom edib mobilə "sığışdırmaq".
- ❌ Çoxsaylı sütunu mobildə gizli horizontal overflow-a atmaq.
- ❌ Barmağa uyğun olmayan (**< 44×44px**) toxunma hədəfləri.

### 3.3 AG Grid — Desktop cədvəl qaydaları
- **Filter = floating filter** (hər sütun altında daimi sətir): `floatingFilter: true`.
- **Başlıq advanced-filter (menyu) düyməsi gizli:** AG Grid 32+ `suppressHeaderFilterButton: true` (köhnə: `suppressMenu: true` / `menuTabs: []`).
- **Virtualization məcburi** (row + column) — minlərlə sətir rahat render olunur.
- **Pagination YOX → infinite scroll** (Infinite Row Model): `pagination: false`.
- Açar sütun(lar) `pinned: 'left'`; mətn sütunları `flex`/`minWidth` ilə — horizontal overflow minimuma.

```javascript
const gridOptions = {
  pagination: false,                 // pagination yox
  rowModelType: 'infinite',          // infinite scrolling (server-side lazımda)
  defaultColDef: {
    floatingFilter: true,            // daimi filter sətri
    suppressHeaderFilterButton: true,// başlıqda advanced filter düyməsi gizli
    sortable: true,
    resizable: true,
    minWidth: 120,
  },
  // datasource: { getRows: ... }    // infinite model üçün
};
```
> Kolon/cell renderer/datasource detalları üçün **AG Grid MCP** (bax: [08-mcp-tools.md](08-mcp-tools.md)).

### 3.4 Tile Card — Mobil qaydaları
Bir qeyd = bir **tile card**. Şaquli siyahı, barmaqla rahat idarə. Hazır komponent: `TileCard` / `TileCardList` (Core UI kit — bu paketin `design/ui-kit/` qovluğunda).
- **Başlıq:** qeydin əsas identifikatoru (qalın, böyük) — cədvəlin "açar sütunu".
- **Sahələr:** yalnız **2–4 ən vacib sahə**, `etiket: dəyər` formasında. Qalan sahələr gizli (genişləndir / detal səhifəsi).
- **Status/kateqoriya:** rəngli **chip/badge** (`Badge` komponenti, semantic tonlar).
- **Əməliyyatlar:** əsas əməliyyat görünən düymə; digərləri **kebab (⋮) menyu** (click-outside + Escape ilə bağlanır) və ya **swipe**.
- **Toxunma hədəfi ≥ 44×44px**; kartlar arası **8pt** boşluq (`gap-2`); tam en (`max-width: 100%`).
- Kart stili: `rounded-2xl border bg-white shadow-soft` (dark: `dark:bg-ink-900`); klikləkənli kartda `role="button"` + `tabIndex` + Enter/Space dəstəyi.
- **Sıralama/filter:** sütun başlığı olmadığı üçün **yuxarıda filter/sort paneli** (chip və ya dropdown).
- **Infinite scroll** (desktop kimi, pagination yox); yüklənərkən **skeleton kart**.

### 3.5 Sütun → Kart sahə xəritələnməsi
Cədvəl sütunlarını **prioritetlə** kart elementlərinə çevir:
| Cədvəl elementi | Kart elementi |
|-----------------|---------------|
| Açar / identifikator sütunu | Kart **başlığı** |
| 1–2 ikincili açar sahə | Alt başlıq / `etiket: dəyər` |
| Status sütunu | Rəngli **chip** |
| Sətir əməliyyatları (row actions) | Kart **düymə(lər)i** / kebab menyu |
| Az əhəmiyyətli sütunlar | **Gizli** (detal / genişləndir) |

## 4. Performans Hissi (Donma Qadağası)
> **Donma və gecikmə hissi YOL VERİLMƏZDİR.**

- Hər keçid, yüklənmə və gözləmə yeri vizual olaraq idarə olunmalı, istifadəçini **yormamalıdır**.
- **Skeleton** ekranları: data yüklənərkən boş ekran yox, skeleton placeholder göstər (`.skeleton` shimmer utiliti — light: ink-100/200, dark: ink-800/700).
- **Optimistik UI:** mümkün olduqda əməliyyat nəticəsini dərhal göstər, arxa planda təsdiqlə.
- Uzun əməliyyatlarda progress/spinner + aydın status mətni. `Button loading` halında düymə **rəngini itirmir** — spinner + tam rəng (klikin qeydə alındığı görünsün); yalnız açıq `disabled` halda `opacity-60`.
- Ağır komponentlər lazy-load; əsas axın bloklanmamalıdır.

## 5. Animasiyalar və Keçidlər
- **Yumşaq (soft) animasiyalar** istifadə et — kəskin, qıcıqlandırıcı yox. Bounce/elastik easing QADAĞAN.
- Motion tokenləri (bax [14-branding-animation.md §5](14-branding-animation.md)): `--motion-fast:120ms`, `--motion-standard:200ms`, `--motion-emphasized:320ms`, `--ease-standard:cubic-bezier(.2,0,0,1)`, `--ease-spring:cubic-bezier(.1,.9,.2,1)`.
- Keçidlər: səhifə/komponent dəyişimləri yumşaq fade/slide — `animate-fade-in` (opacity 0→1 + 4px qalxma, 250ms) və route üçün `.page-in` (`pageIn` keyframe, 8px qalxma, 320ms).
- **Düymələrdə yalnız `transition-colors`** — `transition-all` gradient + transform-u birgə animasiya edir və sürətli kliklərdə "əriyir".
- Hover, focus, açılış-bağlanış halları üçün incə mikro-animasiyalar (150ms `transition-colors`).
- `prefers-reduced-motion` dəstəyi **məcburidir** — qlobal media query ilə bütün animasiya/transition ~0ms-ə salınır.

## 6. Şüşə Effekti (Glassmorphism)
Şüşə effekti **hədəfli** yerlərdə tətbiq olunur — desktop header (`bg-white/85 backdrop-blur-md`), modal backdrop (`bg-ink-950/40 backdrop-blur-sm`), üzən panellər:
```css
/* Tailwind utility siniflə (referans .glass-panel): */
.glass-panel {
  @apply rounded-2xl border border-ink-200/70 bg-white/80 backdrop-blur
         dark:border-ink-800/70 dark:bg-ink-900/70;
}
```
> Kontrast/oxunaqlılığı qoru — şüşə fonu üzərində mətn WCAG AA-ya uyğun olmalıdır. Mətn daşıyan əsas səthlər (kart, siyahı) **qeyri-şəffaf** qalır (bax §8 fon qaydası).

### 6.1 Glossy (parıltı) sistemi — 3 sinif

Glossy = elementin **öz səthinə** yarımşəffaf işıq qatları (glassmorphism-dən fərqi: arxa plan blur olunmur). Üç səviyyə var; hazır CSS UI kit `index.css`-dədir:

**a) `.glossy` — qızıl dolğulu elementlər** (primary düymə, aktiv sidebar pill-i, avatar, Hub düyməsi, çiplər): **daxili üst işıq xətti** + üst yarıda gloss overlay:
```css
.glossy { position: relative; box-shadow: inset 0 1px 0 rgba(255,255,255,.5); }
.glossy::before {
  content:""; position:absolute; inset:0; border-radius:inherit; pointer-events:none;
  background: linear-gradient(rgba(255,255,255,.42), transparent 55%);
}
```

**b) `.glossy-card` — kartlar** (cədvəl kartı, panel kartları): üst kənarda kənarlara doğru sönən **1px işıq xətti** + sağ-yuxarı küncdə zəif radial sheen. Sheen çox incədir — kart "cilalanmış" oxunur, mətn kontrastı dəyişmir. **Hər iki qat BİR pseudo-dadır** (`::before`, çox-qatlı `background`) — `::after` sərbəst qalır (landing-də kursor glow-u üçün, 18 §4.6):
```css
.glossy-card::before {
  content:""; position:absolute; inset:0; border-radius:inherit; z-index:1; pointer-events:none;
  background:
    linear-gradient(90deg, transparent, rgba(255,255,255,.70) 22% 78%, transparent) top/100% 1px no-repeat,
    radial-gradient(120% 80% at 100% 0, rgba(255,255,255,.16) 0%, transparent 42%);
} /* dark: alpha .14 / .05 */
```

> ⚠️ **PANEL QAYDASI — məzmun kartları SAKİTDİR.** Cədvəl, siyahı, hesabat kartlarında **3D tilt və kursor-izləyən glow YOXDUR** — yalnız `.glossy-card` sheen-i və sərhəd hover-i. Səbəb: iş kartında sətirlərə klikləyərkən əyilən səth diqqəti dağıdır və oxumağı çətinləşdirir. Hərəkət **yalnız yuxarıdakı stat/vurğu kartlarındadır** (`.tint-card`, aşağıda c bəndi).
>
> **Landing xəttində qayda TƏRSİNƏDİR:** orada tilt **bütün kartlarda** var (feature, pricing, hero mock, CTA band, footer imzası) — bax [18-landing-design.md §4.6](18-landing-design.md). Landing satış səthidir, panel iş səthi.

**c) `.tint-card` — interaktiv vurğulu kartlar** (stat kartları, modul/hub kartları): hər kart öz aksent rəngini `--c` dəyişəni ilə alır (qızıl `#f7b400`, sky `#38bdf8`, emerald `#22c55e`, rose `#f87171`...):
- Fon: yuxarı-sol küncdən aksentin **14%-lik tint-i** ilə radial qradiyent (`color-mix(in srgb, var(--c) 14%, #fff)` → ağ; dark: 16% → `#161618`).
- Daxili üst sheen (`inset 0 1px 0 rgba(255,255,255,.6)`) + diaqonal gloss overlay (150deg, `.55`→transparent 40%).
- **Hover:** `translateY(-5px)` qalxma (`--ease-spring`) + sərhəd aksentə doğru güclənir + **rəngli kölgə** (`0 24px 44px -18px color-mix(var(--c) 45%, transparent)`).
- Kart məzmunu `z-index:2`-də (overlay-lərin üstündə).
- **Kursor-izləmə + 3D tilt (STANDART davranış — interaktiv tint-kartlarda):**
  - Tonlu fonun mərkəzi `--mx/--my` ilə **kursoru izləyir**; hover-da kursorun altında **aksent glow** yanır (`::before`: `radial-gradient(200px 200px at var(--mx) var(--my), color-mix(var(--c) 30%, transparent), transparent 62%)`, `opacity 0→1`).
  - Hover transformu **3D tilt** ilə: `translateY(-5px) rotateX(var(--rx)) rotateY(var(--ry))`; kart `transform-style: preserve-3d`, valideyn grid `perspective: 900px`. Tilt amplitudası **maksimum ±3°** — daha çoxu "oyuncaq" görünür.
  - Dəyişənləri JS qoyur (CSS JS-siz də statik default-larla işləyir). Amplituda kartın `--tilt-max` dəyərindən gəlir (default **3°**; böyük səthli kartlarda **1.5°**-ə salınır):
  ```js
  if (!matchMedia('(prefers-reduced-motion: reduce)').matches) {
    document.querySelectorAll('.tint-card').forEach(card => {   // panel: YALNIZ tint-card
      const max = parseFloat(getComputedStyle(card).getPropertyValue('--tilt-max')) || 3;
      card.addEventListener('mousemove', e => {
        const r = card.getBoundingClientRect();
        const px = (e.clientX - r.left) / r.width, py = (e.clientY - r.top) / r.height;
        card.style.setProperty('--mx', (px * 100) + '%');
        card.style.setProperty('--my', (py * 100) + '%');
        card.style.setProperty('--rx', ((0.5 - py) * 2 * max) + 'deg');
        card.style.setProperty('--ry', ((px - 0.5) * 2 * max) + 'deg');
      });
      card.addEventListener('mouseleave', () =>
        ['--mx','--my','--rx','--ry'].forEach(v => card.style.removeProperty(v)));
    });
  }
  ```
  > React-də bunu `useCardTilt()` hook-una və ya `AppLayout`-un `useEffect`-inə yığ; dinamik render olunan siyahılarda kartlar dəyişəndə yenidən qoş (və ya `mousemove`-u konteynerdə delegasiya et).
  - **`prefers-reduced-motion`-da izləmə/tilt tam söndürülür** (yuxarıdakı guard); toxunma cihazlarında `mousemove` onsuz da işləmir — kart statik tint + adi hover ilə qalır.

**Opsional d) media sweep:** şəkilli kartlarda (cover/media zonası) hover-da **parıltı süpürməsi** — skew olunmuş ağ zolaq media üzərindən keçir:
```css
.card-media__sweep { position:absolute; top:0; bottom:0; left:0; width:40%; opacity:0; pointer-events:none;
  background:linear-gradient(90deg,transparent,rgba(255,255,255,.35),transparent);
  transform:translateX(-180%) skew(-16deg); }
.glossy-card:hover .card-media__sweep { opacity:1; transform:translateX(360%) skew(-16deg);
  transition: transform .8s, opacity .25s; }
```

**Allowlist / QADAĞAN:**
- `.glossy` yalnız qızıl dolğulu elementlərdə; `.glossy-card` adi kartlarda; `.tint-card` yalnız vurğulanmalı interaktiv kartlarda (hamısını tint etmə — vurğu itir).
- ❌ Mətn sahələrində (input/textarea) və cədvəl sətirlərində glossy YOX.
- ❌ Sheen mətn kontrastını pozacaq gücə qaldırılmır (gloss overlay yalnız üst zonada; mətnin düşdüyü zonada təsir minimal).
- Bütün overlay-lər `pointer-events:none` + `border-radius:inherit`.

## 7. Rəng Paleti və Design Tokenləri (Referans xətt — Məcburi)

### 7.1 Brend palitrası — ZeStudio qızılı `#f7b400` (SABİT)
**Primary = `#f7b400` (brand-500) — ZeStudio brend qızılıdır.** Bu ramp `product` layihələrində **SABİTDİR** (per-layihə seçilmir); `client` layihəsində müştəri brendi ilə **eyni prinsiplə** 50–900 ramp qurulur:

```js
// ZeStudio brend rampı (primary #f7b400).
brand: {
  50:"#fef9e8", 100:"#fdf0c2", 200:"#fae28a", 300:"#f8d14e", 400:"#f7c122",
  500:"#f7b400", 600:"#d99e00", 700:"#b58300", 800:"#8a6400", 900:"#5c4300",
}
```

- **KRİTİK kontrast qaydası — qızıl rampda mətn məntiqi TƏRSİNƏDİR:** qızıl **açıq (light) rəngdir** — ağ mətn onun üzərində kontrastı KEÇMİR. **Brand 300–600 üzərində mətn TÜND (`#1a1400` — on-primary); ağ mətn YALNIZ 800–900 üzərində.** Düymə/badge default halı: qızıl fon + tünd mətn. `client` layihəsində fərqli palitrada "hansı pillədə hansı mətn" sərhədi gözəyarı deyil, kontrast **ÖLÇÜLƏRƏK** təyin olunur (≥4.5:1).
- **Dolğular YASTI qızıldır — `#f7b400` (brand-500), hover `#ffc21f`** — landing xətti (18) ilə **eyni**. **Tünd uclu gradient dolğu (700→500) QADAĞANDIR** — tünd ucda (`#b58300`) qara mətn bulanıq/palçıqlı oxunur, panel ilə landing qızılı fərqli görünür. Gradient yalnız **nazik dekorativ elementlərdə** (progress bar) və yalnız açıq intervalda icazəlidir: `--brand-bar: linear-gradient(90deg, #f7b400, #f7c122)`.
- **On-brand mətn TEMADAN ASILI DEYİL:** qızıl fonlu elementlərdə (`primary` düymə, aktiv pill, avatar, Hub düyməsi) mətn **hər iki temada `#1a1400`-dır** — dark mode-da ağa/açığa keçirilməsi **QADAĞANDIR**. Fon (qızıl) temaya görə dəyişmədiyi üçün mətn də dəyişmir; ağ mətn qızılda hər iki temada oxunaqlığı itirir. Tokenlərdə bu, sabit `--on-brand: #1a1400` dəyəri ilə təmin olunur (`.dark` blokunda override YOXDUR).
- Hover tonu: `#ffc21f`; primary-soft: light `#fbefc9` / dark `#2a2206`; primary-border: `#f7b400` alpha ilə.
- Köhnə/legacy brend rəngləri (o cümlədən köhnə yaşıl `#12855f` nümunə rampı) **yeni layihələrdə istifadə edilmir** (yalnız legacy layihələrdə qalır).

### 7.2 Neytral (ink) palitrası — zinc, slate YOX
Neytral rənglər **zinc** əsaslıdır (`ink` tokeni) — mavi çalarlı slate dark rejimdə hər kartı "navy" göstərir:

```js
ink: {
  50:"#fafafa", 100:"#f4f4f5", 200:"#e4e4e7", 300:"#d4d4d8",
  400:"rgb(var(--ink-400) / <alpha-value>)",  // per-theme CSS dəyişəni
  500:"rgb(var(--ink-500) / <alpha-value>)",  // per-theme CSS dəyişəni
  600:"#52525b", 700:"#3f3f46", 800:"#27272a", 900:"#161618", 950:"#09090b",
}
```

- **ink-400/500 (muted text) per-theme CSS dəyişənindən gəlir** — bir boz həm ağ, həm qara fonda oxunaqlı ola bilməz:
  ```css
  :root  { --ink-400: 107 107 117; --ink-500: 95 95 104; }   /* ağ fonda 5.27:1 / 6.32:1 */
  .dark  { --ink-400: 161 161 170; --ink-500: 144 144 155; } /* #161618 fonda 7.05:1 / 5.72:1 */
  ```
- Mətn iyerarxiyası: başlıq `text-ink-900 dark:text-ink-50/100`; ikincili `text-ink-500 dark:text-ink-400`; idle nav etiketi `text-ink-700` (daha solğunu "pale" oxunur).

### 7.3 Status və semantic rənglər
Status rəngləri ad daşıyan token kimi (komponent-komponent yazılmır):
```js
status: {
  open:"#64748b",     "open-soft":"#e8edf3",     "open-ink":"#3d4a5c",      // slate — başlanmayıb
  progress:"#0284c7", "progress-soft":"#dceefb", "progress-ink":"#075985",  // sky — icrada
  done:"#12855f",     "done-soft":"#d6f0e5",     "done-ink":"#0a5540",      // yaşıl — bitib
}
```
- **Prinsip: soyuq = harada olduğu, isti = nə qədər vacib olduğu.** İsti rənglər PRİORİTETƏ saxlanır; statusa isti rəng vermə — "icrada" olan sətir "təcili" kimi oxunar.
- **Prioritet rəngləri (brend qızılı ilə toqquşma qaydası):** amber brend qızılına çox yaxındır — prioritet üçün işlətmə. **Urgent → rose** (üstünlük daşıyır); **High → orange `#fb923c`** (amber əvəzinə — brend qızılı ilə qarışmasın).
- **Qeyd:** "done" yaşılı **semantic rəngdir** — brend qızılı ilə qarışdırılmır (brend artıq yaşıl deyil, ona görə yaşıl sərbəst "bitib/uğur" mənası daşıyır).
- Ramp boz-ağ (greyscale) və qırmızı-yaşıl korluqda da ayrılır: slate→sky→green həm hue, həm lightness ilə fərqlənir.
- Semantic `Badge` tonları: `brand | neutral | info (sky) | success (emerald) | warning (orange #fb923c — amber brend qızılına yaxın olduğu üçün) | danger (rose) | violet`.
- **Kontrast:** WCAG 2.1 AA — mətn/fon nisbəti minimum **4.5:1** (dəyərlər ölçülərək seçilir, gözəyarı yox).

### 7.4 Tipoqrafiya
- **Plus Jakarta Sans — rəsmi ZeStudio şrifti, self-hosted** (`public/fonts/plus-jakarta-sans/`, `@font-face` weight 400–800 variable woff2). Prod CSP `default-src 'self'` olduğu üçün **fonts.googleapis.com QADAĞAN**. `latin-ext` slice məcburidir (ə/ğ/ş/ı/ö/ü/ç).
- **JetBrains Mono — kod və rəqəmsal kontekstlər üçün** (`--font-mono`): kod blokları, ID/hash, texniki vurğular, tabular rəqəm sütunları. O da self-hosted (eyni CSP qaydası).
- Başlıqlarda `letter-spacing: -0.015em`; antialiasing (`-webkit-font-smoothing`).
- **Adlı ölçü pillələri** (komponentlər öz ölçüsünü uydurmasın) — Tailwind `fontSize` extend:
  ```js
  fontSize: {
    micro:["11px",{lineHeight:"16px"}], meta:["12px",{lineHeight:"18px"}],
    ui:["13px",{lineHeight:"20px"}],    "ui-lg":["15px",{lineHeight:"22px"}],
    "title-sm":["17px",{lineHeight:"24px"}], title:["20px",{lineHeight:"28px"}],
  }
  ```
- Wordmark/brend sözləri: **Plus Jakarta Sans 700–800** (yalnız `.brand-word`; xüsusi display şrifti sonradan əlavə oluna bilər — bax [14-branding-animation.md](14-branding-animation.md)).

### 7.5 Kölgə, radius, seçim
```js
boxShadow: {
  soft:     "0 1px 2px 0 rgba(15,23,42,0.04), 0 1px 3px 0 rgba(15,23,42,0.06)",
  elevated: "0 4px 10px -2px rgba(15,23,42,0.06), 0 10px 30px -10px rgba(15,23,42,0.10)",
  focus:    "0 0 0 4px rgba(247,180,0,0.25)",   // brand-500 #f7b400 25%
  brand:    "0 10px 30px -10px rgba(181,131,0,0.45)", // brand-700 #b58300 45%
},
borderRadius: { xl:"0.875rem", "2xl":"1rem", "3xl":"1.25rem" },
```
- **Radius qaydası: kart/modal/panel = `rounded-2xl`, düymə/input/nav sətri = `rounded-xl`, chip/pill = `rounded-full`.**
- `::selection` brend qızıl tonunda: light `brand-200/brand-900` (açıq qızıl fon + tünd mətn), dark `brand-800/brand-50` (§7.1 qaydası — 800-də açıq mətn icazəlidir).
- Nazik scrollbar utiliti (`.scrollbar-thin`): 6px, `bg-ink-300 dark:bg-ink-700` thumb.

## 8. Fon — "Mesh + Aurora + Dot Grid" (Referans xətt — Məcburi)

Panel fonu **üç zərif qatın kombinasiyasıdır** (hazır CSS UI kit `index.css`-dədir — `.app-canvas` + `.app-blob--teal`):

1. **MESH** — bütün kətana yayılmış çoxnöqtəli yumşaq qızıl-çalarlı radiallar + bir çox zəif teal nöqtəsi (işıq künclərdə yox, səthdə "axır");
2. **AURORA** — iki böyük blur blob: qızıl üst-sağ (`blur(90px)`, light `.15` / dark `.10`), teal alt-sol (light `.09` / dark `.06`) — landing aurora fonunun çox zəif, statik əkizi (iki üz arasında vahidlik);
3. **DOT GRID** — 22px addımlı zərif nöqtə toru; radial mask ilə yuxarıda aydın, aşağıya doğru sönür (light: `rgba(90,80,40,.13)`, dark: `rgba(247,214,120,.10)`).

```css
.app-canvas {          /* 1) mesh */
  background:
    radial-gradient(40% 50% at 15% 8%,   rgba(247,193,34,.10), transparent 60%),
    radial-gradient(45% 55% at 85% 15%,  rgba(247,180,0,.10),  transparent 60%),
    radial-gradient(55% 60% at 50% 112%, rgba(217,158,0,.08),  transparent 62%),
    radial-gradient(30% 40% at 72% 78%,  rgba(45,212,191,.05), transparent 60%);
} /* dark: .07/.07/.05/.04 */
.app-canvas::before {  /* 3) dot grid — mask ilə aşağıya sönür */
  background-image: radial-gradient(rgba(90,80,40,.13) 1px, transparent 1.2px);
  background-size: 22px 22px;
  mask-image: radial-gradient(120% 100% at 50% 0%, #000 35%, rgba(0,0,0,.25) 100%);
}
.app-canvas::after { /* 2a) qızıl blob üst-sağ */ width:520px;height:520px;top:-180px;right:-120px;border-radius:50%;filter:blur(90px);background:rgba(247,180,0,.15); }
.app-blob--teal    { /* 2b) teal blob alt-sol  */ width:420px;height:420px;bottom:-160px;left:-120px;border-radius:50%;filter:blur(90px);background:rgba(45,212,191,.09); }
```

**Qaydalar (ayrılma prinsipi):**
- Bütün fon qatları **YALNIZ kətandadır** (`position:absolute`, `pointer-events-none`, `aria-hidden`), kartların **altında**; scroll ilə sürüşmür.
- Siyahı/kart səthləri **qeyri-şəffafdır** (`bg-white` / dark `bg-ink-900`) → mətnin kontrastı fondan **asılı deyil**.
- Kətan rəngi: body `bg-ink-50` (light) / `dark:bg-[#0a0a0c]` (saf qaradan bir az isti — OLED-də mətn "strobe" etməsin).
- **Alpha tavanları:** mesh ≤ `.10` (dark `.07`), bloblar ≤ `.15` (dark `.10`), dots ≤ `.13` (dark `.10`) — hər qat tək istifadədən zəifdir ki, üst-üstə düşəndə boğmasın. Qatları ayrı-ayrı gücləndirmək QADAĞAN.
- Bloblar statikdir — panel fonunda **animasiya YOXDUR** (landing-dəki float yalnız landinqdədir).
- Şəkil/foto/illüstrasiya fonu panel üçün QƏBUL EDİLMİR; kombinasiyadan fərqli fon → yalnız [DECISIONS.md](../project/DECISIONS.md) ADR ilə.

```jsx
// AppLayout skeleti
<div className="relative flex h-screen overflow-hidden bg-ink-50 dark:bg-[#0a0a0c]">
  <div className="pointer-events-none absolute inset-0 app-canvas" aria-hidden />
  <div className="app-blob--teal" aria-hidden />
  <Sidebar ... />
  <div className="relative flex h-screen min-w-0 flex-1 flex-col overflow-hidden">…</div>
</div>
```

## 9. Layout — AppLayout, Header, Sidebar (Referans xətt — Məcburi)

### 9.1 AppLayout karkası
- Xarici qutu **viewport-a kilidlənir**: `h-screen overflow-hidden` — sidebar öz scroll-unu saxlayır, əsas sütun öz `overflow-y-auto`-sunu.
- Məzmun konteyneri: `max-w-[1400px] mx-auto`, `px-4 sm:px-6 lg:px-10`, `py-6 lg:py-8`, giriş `animate-fade-in`.
- Səhifə məzmunu `ErrorBoundary` ilə bürünür (`resetKey={location.pathname}`) — bir səhifənin crash-i sidebar/naviqasiyanı yıxmır.
- Səhifələr ayrıca TopBar qurmur — `PageHeader` + məzmun render edir.

### 9.2 Header
- **Desktop (`lg:`)**: hündürlük `h-16`, `bg-white/85 backdrop-blur-md` + alt border, üç trek: `flex-1` boşluq / **mərkəzdə axtarış pill-i** / `flex-1` sağda əməliyyat klasteri.
  - **Axtarış** = `h-10 rounded-full` pill düymə (input yox), içində Search ikonu + placeholder + `Ctrl K` kbd chip-i. Hover-da `border-brand-400`. Klik → **SearchPalette** (command palette) açılır.
  - **Ctrl/Cmd+K** qlobal shortcut: `e.code === "KeyK"` ilə (fiziki düymə — `e.key` klaviatura layout-undan asılıdır); input/textarea-da yazarkən və açıq `[role="dialog"]` üstündə işə düşmür.
  - **Əməliyyat klasteri** bir bordered pill içində (`rounded-full border p-1`): LanguageMenu · ThemeMenu · ayırıcı · NotificationBell (· PinnedItems) · ayırıcı · **Hub düyməsi** — sərbəst qliflər yox, bir toolbar kimi oxunur. Klaster daxilində bütün ikon düymələr **eyni ölçüdədir** (`h-[34px] w-[34px] rounded-full`).
  - **ZeStudio Hub düyməsi klasterin SONUNDA** yerləşir (§10): `bg-brand-500` yastı qızıl pill (hover `#ffc21f`), Sparkles ikonu + "Hub" etiketi, mətn/ikon **TÜND `#1a1400`**, `.glossy` — klasterdəki yeganə vurğulu element odur.
  - **Tema idarəsi YALNIZ header-dəki ThemeMenu-dandır** (light/dark/system seçimi ilə dropdown). Ekranın küncündə **üzən (floating) tema düyməsi QADAĞANDIR** — o, heç bir naviqasiya konteksti daşımır və məzmunun üstünü örtür.
- **Mobil (`<lg`)**: `h-14`, hamburger + loqo + brend adı solda; axtarış ikon düyməyə yığılır, sağda dil/tema/bildiriş (+ Hub ikon halında).

### 9.3 Sidebar (Məcburi spesifikasiya)
- **En:** açıq `w-[260px]`, yığılmış (collapsed) `lg:w-[76px]` (ikon-rail); keçid `200ms` `--ease-standard` ilə animasiya olunur. Collapse seçimi **localStorage-də persist** olunur (`sidebar-collapsed` açarı) — reload-dan sonra bərpa edilir.
- **Collapse idarəsi:** açıq halda **PanelLeftClose** düyməsi brend sırasının sağında; yığılmış halda **PanelLeftOpen** düyməsi loqonun **altında** ayrıca sıradadır (ikon-rail-də brend sırasına sığmır). Hər ikisi `aria-label` daşıyır.
- **Collapsed davranışı:** etiketlər gizlənir (`lg:hidden`), sətirlər ikon-mərkəzli olur, hər linkin adı `title` atributu ilə tooltip-ə keçir; istifadəçi menyusu yalnız avatara yığılır.
- **Mobil:** fixed off-canvas drawer (`-translate-x-full` ↔ `translate-x-0`, 200ms), arxada `bg-ink-950/40 backdrop-blur-sm` overlay, route dəyişəndə avtomatik bağlanır. **Desktop:** flex sırasında statik.
- **Səth:** `bg-white dark:bg-[#0f0f10]` + sağ border `border-ink-200/70 dark:border-ink-800` — sidebar qeyri-şəffafdır (kətan fonu altından keçir).
- **Brend sırası:** `h-[68px]`, loqo (36px) + layihə adı (`text-[15px] font-bold`; adın ikinci sözü `text-brand-600 dark:text-brand-400`); collapse düyməsi (PanelLeftClose) brend sırasında yerləşir. Altında `h-px` ayırıcı.
- **Nav sətri:** `rounded-xl px-3 py-2.5`, `text-[13.5px] font-medium`, ikon 18px.
  - **Aktiv:** `glossy bg-brand-500 text-[#1a1400] font-semibold shadow-brand` (YASTI qızıl pill + **TÜND mətn** — qızıl üzərində ağ mətn QADAĞAN, bax §7.1; gradient dolğu yox), ikon `strokeWidth:2`.
  - **İdle:** `text-ink-700 dark:text-ink-300`, ikon `text-ink-500` `strokeWidth:1.75`; hover `bg-brand-50 text-brand-800` (dark: `brand-900/25`).
  - Collapsed-da sətir ikon-mərkəzli, etiket `title` atributuna keçir.
- **Qruplar:** əsas iş səhifələri yuxarıda scroll olunan nav-da; **bələdçi/istinad linkləri ayrıca qrupda aşağıya sancılır** (ayırıcı xətt ilə); admin-only bəndlər yalnız icazəsi olana render olunur (backend də 403 qaytarır — UI gizlətmə təhlükəsizlik deyil).
- **Hub keçidi sidebar-da DEYİL** — ZeStudio Hub düyməsi header əməliyyat klasterindədir (§9.2, §10). Sidebar-ın alt hissəsi yalnız bələdçi qrupu + istifadəçi menyusudur (sidebar promo kartı istifadə olunmur — nav sahəsini yeyir və collapsed rejimdə əziyyət verir).
- **İstifadəçi menyusu:** ən altda — `glossy bg-brand-500` dairəvi avatar (baş hərflər **TÜND `#1a1400`** — §7.1 qaydası, `.glossy` sheen) + online nöqtəsi + ad; klik → yuxarı açılan menyu (Çıxış). Click-outside bağlanır.
- **İkonlar: yalnız `lucide-react`** — hamısı eyni çəkili **outline** qlif; hər ikon açdığı səhifədəki əşyanı adlandırır. Qarışıq metafora (filled + outline qarışığı) QADAĞAN.

## 10. Naviqasiya — ZeStudio Hub Keçidi
- ZeStudio-nun mərkəzi portalı/hub-ı: 🔗 **https://zestudio.az** — `product` layihələrində naviqasiyada ona keçid **standartdır** (məhsullar `<məhsul>.zestudio.az` altında yaşayır, hub onları birləşdirir).
- **Standart forma: header əməliyyat klasterinin sonunda "Hub" düyməsi** (bax §9.2) — `bg-brand-500` yastı qızıl pill, Sparkles ikonu + "Hub" etiketi, tünd mətn, `.glossy`. Mobil header-də ikon düyməyə yığılır. Sidebar-da promo kart **istifadə olunmur**.
- Hər məhsulun footer-ində **"Built by ZeStudio"** imzası yerləşdirilir (landing üzündəki imza ilə eyni — bax [18-landing-design.md](18-landing-design.md)).
- `client` layihəsində: müştərinin öz mərkəzi portalı **VARSA** eyni naxış onun URL-i ilə tətbiq olunur; yoxdursa bu bölmə tətbiq olunmur.

## 11. Dark Mode (Məcburi)
- **Hər yeni layihə tam dark mode dəstəkləyir.** Üç rejim: `light / dark / system`.
- **Class strategiyası:** Tailwind `darkMode: "class"`; `ThemeProvider` istifadəçi seçiminə görə `<html>`-ə `.dark` qoyur (media-only yox — "OS-dan asılı olmayaraq light/dark qal" seçimi üçün).
- `.dark` **`<html>`-də olmalıdır, `<body>`-də yox** — portal ilə `document.body`-yə render olunan modal/dropdown-lar da tema alsın.
- `document.documentElement.style.colorScheme = scheme` — native form kontrolları/scrollbar da düzgün sxem alır.
- `system` rejimdə `matchMedia("(prefers-color-scheme: dark)")` listener-i ilə OS dəyişimi canlı izlənir.
- **Hər komponentdə `dark:` variantı MƏCBURİDİR.** Səth xəritəsi: kətan `#0a0a0c`, kart/panel `ink-900`, sidebar/header `#0f0f10`, border `ink-800`.
- Splash da OS sxeminə uyğunlaşır (`prefers-color-scheme` media ilə tünd variant — brend parıltı əvəzinə qara kətana qarışsın).

## 12. Komponent Kitabxanası — Tailwind + Core UI Kit (Məcburi)

> **Yeni layihələr antd İSTİFADƏ ETMİR.** Stack: **Tailwind CSS + öz UI kit** (`src/components/ui/*`) + `lucide-react` ikonları + `cn()` (`clsx` + `tailwind-merge`). Ağır data cədvəlləri üçün **AG Grid** qalır (§3). Ant Design yalnız **legacy** layihələrdə saxlanılır — orada `ConfigProvider` brend tokenlərinə uyğunlaşdırılır; yeni koda antd importu əlavə olunmur.

UI kit API — hazır komponent faylları **bu standart paketinin `design/ui-kit/` qovluğundadır**: kopyala → `src/components/ui/*`-ə qoy → import yollarını/nav bəndlərini layihəyə uyğunlaşdır:

| Komponent | API | Qeydlər |
|-----------|-----|---------|
| `Button` | `variant: primary\|secondary\|outline\|subtle\|ghost\|danger`, `size: xs\|sm\|md\|lg`, `loading` | primary = `glossy bg-brand-500` yastı qızıl (hover `#ffc21f`) + **TÜND mətn `#1a1400`** (§7.1); `rounded-xl`; yalnız `transition-colors`; loading-də rəng qalır + spinner, `aria-busy` |
| `Card, CardHeader, CardTitle, CardSubtitle, CardBody, CardFooter` | — | `rounded-2xl border bg-white dark:bg-ink-900`; header/footer `border-ink-100 dark:border-ink-800` |
| `Badge` | `tone: brand\|neutral\|info\|success\|warning\|danger\|violet`, `dot` | `rounded-full px-2.5 py-0.5 text-[11px] font-semibold`; soft fon + tünd mətn (hər tonda dark variantı) |
| `Input, Textarea, Select, Field` | `Field: label, hint, error, required` | `rounded-xl h-10`; focus `border-brand-500 shadow-focus`; error mətnı rose |
| `Modal` | `open, onClose, title, subtitle, footer, width, className` | Portal → `document.body`; glass backdrop; Escape + backdrop klik bağlanır; body scroll kilidi; `role="dialog" aria-modal` |
| `PageHeader` | `title, subtitle?, actions?` | `h1 text-xl sm:text-2xl font-bold tracking-tight`; actions sağda `flex-wrap` |
| `EmptyState` | `icon?, title, description?, action?` | mərkəzləşmiş; `rounded-2xl bg-ink-100` ikon qutusu |
| `Skeleton, SkeletonCard` | — | `.skeleton` shimmer; boş ekran QADAĞAN |
| `TileCard, TileCardList` | bax §3.4 | mobil cədvəl əvəzi |

- **Hardcode UI mətni QADAĞAN** — hamısı i18n açarı ilə (bax [12-i18n.md](12-i18n.md)).
- **İnline `style={{...}}` QADAĞAN** (yalnız həqiqətən dinamik dəyər üçün istisna).
- Dropdown/popover naxışı: click-outside (`mousedown` listener) + Escape bağlanır, `animate-fade-in`, `rounded-xl border shadow-elevated`.

## 13. Brendinq və Loqo
- **Loqo şirkət kimliyidir, tətbiqin deyil** — UI palitrası dəyişsə də loqo **rənglənmir/yenidən çəkilmir**.
- Standart tətbiq loqosu: **yumru künclü kvadrat (rx≈120/512) — ZeStudio loqo qaydası: TÜND fon `#0b0f14` + QIZIL (`#f7b400`) domen qlifi, VƏ YA qızıl `#f7b400` fon + TÜND (`#1a1400`) qlif** (lucide outline; məs. tapşırıq tətbiqi → box, anbar → qutu, hesabat → chart). Qızıl fon üzərində ağ qlif QADAĞAN (§7.1 kontrast qaydası). Şablon SVG bu paketin **`brand/logo-square.svg`** faylındadır — daxili qlifi əvəz et. Alternativ: ZeStudio brend çərçivəsi içində domen simvolu (bax [14-branding-animation.md §4](14-branding-animation.md)).
- **Həm proqram loqosu, həm də brauzer tab loqosu (favicon)** əlavə edilməlidir.
- Loqo minimum hündürlük **32px**; ətrafında **Clear Space** (təhlükəsizlik zonası) qorunur. Sidebar-da 36px.

```html
<!-- Brauzer tab loqosu (favicon) -->
<link rel="icon" type="image/svg+xml" href="/brand/logo.svg" />
<!-- PWA / Apple touch -->
<link rel="apple-touch-icon" href="/icons/icon-192.png" />
```

## 14. PWA (Məcburi)
- Tətbiq **PWA** kimi qurulmalıdır (manifest + service worker + offline shell).
- **İlk girişdə "Yüklə" (Install) düyməsi/promptu** göstərilməlidir.
- `beforeinstallprompt` hadisəsini tut, öz brendli "Tətbiqi yüklə" düyməni göstər:
```javascript
let deferredPrompt;
window.addEventListener('beforeinstallprompt', (e) => {
  e.preventDefault();
  deferredPrompt = e;
  showInstallButton(); // ilk girişdə brendli "Yüklə" düyməsini göstər
});

async function onInstallClick() {
  if (!deferredPrompt) return;
  deferredPrompt.prompt();
  await deferredPrompt.userChoice;
  deferredPrompt = null;
  hideInstallButton();
}
```
- `manifest.json`-da loqo (192px/512px + maskable), `theme_color` = `#0b0f14` (**qızıl DEYİL** — status bar tünd qalır, bax [14 §3](14-branding-animation.md)), `background_color` = `#0b0f14` (splash tonu), `display: standalone`. Detal: [14-branding-animation.md §3–4](14-branding-animation.md).

## 15. Layout və Stil Qaydaları
- **8pt Grid:** bütün boşluqlar (margin/padding) 8-in qatı (8, 16, 24, 32px) — Tailwind `p-2/4/6`, `gap-2/3/4`.
- **Border Radius:** kart/modal `2xl`, düymə/input/nav `xl`, chip/pill `full` (bax §7.5).
- Focus / Error / Active halları aydın görünür: focus = `shadow-focus` (4px brend halqası) / `focus-visible:ring`.
- İkonlar yalnız SVG (**lucide-react**), vahid **outline** stil, xətt qalınlığı mətnlə mütənasib (idle 1.75, aktiv 2).

---

## 16. Dizayn Skilləri (AI Agentləri üçün — Məcburi İstifadə)

UI işində aşağıdakı **qlobal skillər** (`~/.claude/skills/`) məsləhət mənbəyi, review aləti və **bu standartları yaxşılaşdırma mənbəyidir**. Hər UI qurma/təkmilləşdirmə işində bunlardan istifadə et. Mənbələr: [emilkowalski/skills](https://github.com/emilkowalski/skills), [impeccable.style](https://impeccable.style/), [tasteskill.dev](https://www.tasteskill.dev/).

| Skill | Çağırış | İstifadə |
|-------|---------|----------|
| **emil-design-eng** | avtomatik | UI cilalama/animasiya fəlsəfəsi, bu dizayn xəttinə adaptasiya olunur (AG Grid, UI kit, glass, token). Animasiya qərar çərçivəsi, güclü easing əyriləri, perceived-performance, perf. |
| **review-animations** | `/review-animations` | Animasiya/motion kodunun sərt review-u (Block/Approve), bu paketin token xəritəsi ilə. |
| **impeccable** | `/impeccable <command>` | 23 əmr: `audit`, `critique`, `polish`, `harden`, `animate`, `layout`, `typeset`, `colorize`, `distill`, `bolder`, `quieter` və s. + 44 deterministik anti-pattern detektoru (`npx impeccable detect <path>`). İlk dəfə layihədə: `/impeccable init`. |
| **taste-skill ailəsi (13)** | avtomatik | `design-taste-frontend` (əsas anti-slop), `minimalist-ui`, `industrial-brutalist-ui`, `high-end-visual-design`, `redesign-existing-projects`, `stitch-design-taste`, `brandkit`, `image-to-code`, `imagegen-frontend-web`/`-mobile`, `gpt-taste`, `full-output-enforcement`. |

### Qaydalar və uzlaşma
- **Bu fayl (07-ui-ux.md) qətidir.** Skill prinsipi onu **gücləndirmək** üçündür; ziddiyyət olduqda bu standartın brend qaydası qalib gəlir.
- **Şrift konflikti:** impeccable/taste-skill geniş yayılmış şriftləri "overused font" kimi pisləyə bilər. **LAKİN bu xətdə Plus Jakarta Sans rəsmi ZeStudio şriftidir** (§7.4) → layihələrdə Plus Jakarta Sans **icazəlidir və standartdır**. Bu anti-pattern-i tətbiq etmə.
- **Tətbiq edilən anti-pattern-lər** (bu xətdə də qadağan): bənövşəyi→mavi gradient klişesi, kart içində kart yuvalanması, rəngli fonda boz mətn, saf qara/boz (həmişə tint), bounce/elastik easing.
- **Standartı yaxşılaşdırma:** bu skillərdən gələn yeni dizayn qaydası layihə üçün faydalıdırsa → bu fayla əlavə et və [DECISIONS.md](../project/DECISIONS.md)-də səbəbi qeyd et.
- Quraşdırma/reyestr: [project/TOOLS.md](../project/TOOLS.md).
- **Hazır prompt:** mövcud layihələrdə dizayn audit/təkmilləşdirmə üçün → [prompts/design-audit.md](../prompts/design-audit.md) (kopyala-yapışdır).

---

## Design Tokens (Tailwind config + CSS dəyişənləri — referans)
```css
:root {
  /* Brend — ZeStudio qızılı (product xəttində SABİT) */
  --color-primary: #f7b400;          /* brand-500 — AÇIQ rəngdir: üstündə mətn TÜND */
  --color-primary-hover: #ffc21f;
  --on-primary: #1a1400;             /* qızıl 300–600 üzərində mətn rəngi; ağ mətn YALNIZ 800–900 */
  --brand-fill: #f7b400;               /* dolğu — YASTI, landing ilə eyni */
  --brand-fill-hover: #ffc21f;
  --brand-bar: linear-gradient(90deg, #f7b400, #f7c122); /* yalnız nazik dekorativ */

  /* Status (soyuq = mərhələ; isti prioritetə saxlanır; done yaşılı SEMANTIC-dir, brend deyil) */
  --status-open: #64748b;
  --status-progress: #0284c7;
  --status-done: #12855f;

  /* Muted mətn — per-theme (space-separated RGB, alpha modifikatorları işləsin) */
  --ink-400: 107 107 117;
  --ink-500: 95 95 104;

  /* Tipoqrafiya */
  --font-base: 'Plus Jakarta Sans', sans-serif;   /* self-hosted, latin + latin-ext */
  --font-mono: 'JetBrains Mono', ui-monospace, monospace; /* kod / rəqəmsal kontekstlər */
  --font-brand: 'Plus Jakarta Sans', var(--font-base); /* yalnız .brand-word (700–800) */

  /* Motion (14 §5) */
  --motion-fast: 120ms;
  --motion-standard: 200ms;
  --motion-emphasized: 320ms;
  --ease-standard: cubic-bezier(0.2, 0, 0, 1);
  --ease-spring: cubic-bezier(0.1, 0.9, 0.2, 1);
}
.dark {
  --ink-400: 161 161 170;
  --ink-500: 144 144 155;
}
```
> Tam token dəsti (brand/ink/status rampları, fontSize pillələri, shadow/radius/gradient/keyframes) hazır fayllardadır: bu paketin **`design/ui-kit/tailwind.config.ts` + `design/ui-kit/index.css`** — `product` layihəsində olduğu kimi kopyala və qoy; `client` layihəsində brend rampını müştəri brendinə uyğunlaşdır. Landing üzünün token dəsti ayrıcadır: [18-landing-design.md](18-landing-design.md).

---

## UI Yoxlama Siyahısı
- [ ] Axın self-explanatory — istifadəçi təlimatsız anlayır
- [ ] Tam responsiv; **heç bir element kənara qaçmır** (overflow yox)
- [ ] **≥1024px → AG Grid cədvəl** (floating filter, başlıq filter düyməsi gizli, virtualization, pagination yox → infinite scroll); **<1024px → tile card** (cədvəl YOX, şərti render, ≥44px toxunma) — bax §3
- [ ] Rənglər referans palitradan: brand qızıl ramp (`#f7b400` = 500), ink (zinc), status slate/sky/green; **qızıl 300–600 üzərində mətn TÜND (`#1a1400`), ağ mətn YALNIZ 800–900 üzərində**; High prioritet orange `#fb923c`, Urgent rose
- [ ] **Dark mode tam** — class strategiyası, `<html>`-də `.dark`, hər elementdə `dark:` variantı, per-theme muted-text dəyişənləri
- [ ] Fon: "mesh + aurora + dot grid" kombinasiyası (§8) — üç qat, alpha tavanları gözlənilir, bloblar statik; yalnız kətan qatında, kartlar qeyri-şəffaf
- [ ] Dolğular yastı `#f7b400` (hover `#ffc21f`) — tünd uclu gradient dolğu yoxdur; panel qızılı landing ilə eynidir
- [ ] Sidebar spesifikasiyaya uyğun: 260px/76px collapse (localStorage persist, collapsed-da expand düyməsi loqonun altında, etiketlər tooltip-ə keçir), aktiv = brend gradient pill + **tünd mətn** + `.glossy`, lucide outline ikonlar, istifadəçi menyusu (sidebar-da promo kart YOXDUR)
- [ ] Header klasterində **Hub düyməsi** (qızıl pill, tünd mətn, klasterin sonunda); tema YALNIZ ThemeMenu-dan — üzən tema düyməsi yoxdur
- [ ] Glossy sistemi §6.1 üzrə: `.glossy` (qızıl elementlər), `.glossy-card` (bütün kartlar — sheen), `.tint-card` (**yalnız** stat/vurğu kartları — kursor glow + 3D tilt ≤±3°); **məzmun kartlarında (cədvəl/siyahı/hesabat) tilt YOXDUR**; `prefers-reduced-motion`-da hərəkət sönür; mətn kontrastı pozulmur
- [ ] Header: mərkəzdə axtarış pill-i + Ctrl+K palette, əməliyyatlar bir pill klasterdə
- [ ] UI kit komponentləri (§12) istifadə olunur; antd yeni koda daxil edilmir
- [ ] Mətn kompakt və oxunaqlı; adlı fontSize pillələri (micro/meta/ui/…)
- [ ] Skeleton + yumşaq keçidlər; **donma/gecikmə hissi yoxdur**
- [ ] Animasiyalar yumşaq (120–320ms, standart easing); `prefers-reduced-motion` dəstəklənir; düymələrdə yalnız `transition-colors`
- [ ] Şüşə effekti hədəfli (header/backdrop/panel) və kontrast qorunur
- [ ] Proqram loqosu + favicon: tünd `#0b0f14` fon + qızıl qlif VƏ YA qızıl fon + tünd qlif (loqo şirkət kimliyi — UI palitrası ilə rənglənmir)
- [ ] Naviqasiyada ZeStudio hub keçidi (https://zestudio.az); footer-də "Built by ZeStudio" imzası
- [ ] Tipoqrafiya: Plus Jakarta Sans (self-hosted + latin-ext); kod/rəqəmsal kontekstlərdə JetBrains Mono
- [ ] PWA + ilk girişdə "Yüklə" düyməsi; manifest rəngləri brend tonunda
- [ ] Boşluqlar 8pt grid; radius kart 2xl / düymə-input xl; kontrast ≥ 4.5:1
