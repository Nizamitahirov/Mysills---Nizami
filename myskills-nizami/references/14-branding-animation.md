# 14 — Brend Wordmark, Açılış Splash və Keçid Animasiyaları

> Bu standart **ZeStudio-nun bütün layihələrinə** tətbiq olunur. Məqsəd: hər layihə **öz adına uyğun**, eyni formatda brendli açılış (splash), wordmark şrifti və keçid animasiyaları versin — vahid brend hissi.
>
> Ümumi animasiya/PWA/loqo qaydaları [07-ui-ux.md](07-ui-ux.md)-dədir (bu standart onu **tamamlayır**, ziddiyyət yox: `#f7b400` (ZeStudio qızılı) primary, `Plus Jakarta Sans` UI/body şrifti, loqo şirkət kimliyi kimi qalır). Burada **wordmark şrifti + açılış + ikon konsepti + konkret keçid naxışları** dəqiqləşir.

---

## Per-layihə parametrlər (hər yeni layihədə doldur)

| Parametr | Bu layihədə | Nümunə |
|---|---|---|
| `{{PROJECT_NAME}}` — wordmark mətni | _doldur_ | `ZDEV` |
| `{{ICON_CONCEPT}}` — PWA ikon konsepti (brend loqo/hərf **və ya** domen simvolu) | _doldur_ | brend baş hərfi / brend çərçivəsi; **Auth API** → çərçivə içində açar |
| Brend əsas rəng (primary) | `#f7b400` (ZeStudio qızılı) | **DİQQƏT:** manifest `theme_color` qızıl DEYİL — tünd `#0b0f14` (bax §3) |
| Splash fonu | `#0b0f14` (landing kanvası ilə eyni; dark rejimdə `#090c11`) | — |
| `{{BASE_PATH}}` — build base (Vite `base`; yoxdursa `/`) | _doldur_ | `/app/` |
| `{{LOGO_PATH}}` — loqo SVG path (brend loqo konturu — stroke ilə "cızıla" bilən qapalı path) | _doldur_ | `M30 14 L70 14 L90 50 L70 86 L30 86 L10 50 Z` (nümunə: altıbucaq kontur) |
| Wordmark şrifti | `Plus Jakarta Sans` **700–800** | xüsusi display şrifti sonradan əlavə oluna bilər |

> **Wordmark şrifti:** `Plus Jakarta Sans` 700–800 — UI şrifti ilə eynidir, wordmark yalnız çəki ilə fərqlənir (xüsusi korporativ display şrifti sonradan əlavə oluna bilər). Şrift fayllarını (`.woff2` əsas, lazımsa `.woff/.ttf`) **layihənin `public/fonts/plus-jakarta-sans/` qovluğuna qoy** — xarici serverdən/CDN-dən yüklənməsinə icazə vermə (CSP `default-src 'self'`).

---

## 1. Wordmark şrifti — Plus Jakarta Sans 700–800, yalnız brend sözlərinə

- `Plus Jakarta Sans` = UI/body şrifti (07 §7.4 saxlanır). **Wordmark = Plus Jakarta Sans 700–800** (proqram adı / wordmark, şirkət portalı və alt-brend adları) — UI mətnindən yalnız çəki və izləmə ilə fərqlənir. Xüsusi korporativ display şrifti sonradan əlavə oluna bilər; o halda `--font-brand` dəyişənini yenilə.
- Şrift fayllarını layihənin statik qovluğuna kopyala (`public/fonts/plus-jakarta-sans/` + bundler `src/assets/`), `@font-face` ilə elan et (`font-display: swap`, latin + latin-ext dilimləri).
- CSS dəyişəni:
  ```css
  :root{ --font-brand: var(--font-base, 'Plus Jakarta Sans', sans-serif); }
  .brand-word{ font-family:var(--font-brand); font-weight:700; font-synthesis:none; letter-spacing:0 }
  ```
- **Glyph qeydi:** Plus Jakarta Sans latin-ext dilimi AZ hərflərini (`ə/ğ/ş/ı/ö/ü/ç`) dəstəkləyir — wordmark və UI üçün əlavə yoxlama tələb olunmur. Yalnız **sonradan xüsusi display şrifti** əlavə olunarsa onun glyph dəstini yoxla (çox display şrifti Latın-only olur) — lokal hərf yoxdursa, uzun/lokal (AZ) mətnə tətbiq etmə, yalnız brend hissəni `<span class="brand-word">` ilə bürü.
- Şrift tək çəkilidirsə `font-weight:700` qoyma — `font-synthesis:none` ilə faux-bold söndürülür. (Plus Jakarta Sans variable 400–800 dəstəkləyir, bu problem yoxdur.)

## 2. Soyuq açılış splash — "Cızıl & Yüksəl" (standart animasiya)

Məqsəd: PWA və ilk açılışda boş ağ ekranı aradan qaldırmaq; brendli, hamar keçid.

**Qaydalar:**
- Splash **mount-dan əvvəl `index.html`-də**, **saf CSS + inline SVG** (JS-siz) → ilk kadrda dərhal görünsün.
- Wordmark şriftini `<link rel="preload" as="font">` ilə ən erkən yüklə.
- Animasiya: loqo `stroke-dashoffset` ilə **cızılır** → wordmark **hərf-hərf** `translateY+opacity` ilə qalxır (~55ms stagger, loqo bitəndən sonra başlar).
- App mount + ilk paint-dən sonra splash-ı **yumşaq söndür və DOM-dan sil**; **min görünmə ~1200ms** (sürətli yüklənmədə yanıb-sönmə olmasın).
- **Təhlükəsizlik:** JS işləməsə belə splash CSS ilə ~5s sonra avtomatik sönsün.
- Splash-ı **auth/şəbəkəyə BAĞLAMA** — yalnız mount-a bağla (yoxsa ilişib qalar).

```html
<!-- <head> -->
<script>window.__splashStart = Date.now();</script>
<link rel="preload" href="{{BASE_PATH}}fonts/plus-jakarta-sans/plus-jakarta-sans-latin.woff2" as="font" type="font/woff2" crossorigin />
<style>
  @font-face{font-family:'Plus Jakarta Sans';font-weight:400 800;font-display:swap;src:url('{{BASE_PATH}}fonts/plus-jakarta-sans/plus-jakarta-sans-latin.woff2') format('woff2')}
  /* Splash fonu #0b0f14 (landing kanvası); loqo/wordmark AĞ, aksent hərf/işarə
     QIZIL #f7b400 (məs. wordmark-dakı vurğu hərfi .bf-wm .accent ilə). */
  #brand-splash{position:fixed;inset:0;z-index:2147483000;background:#0b0f14;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:20px;opacity:1;transition:opacity .42s cubic-bezier(.3,0,0,1);animation:bfSafety .4s ease 5s forwards}
  #brand-splash.is-out{opacity:0;pointer-events:none}
  #brand-splash .bf-logo{width:46px;height:46px;color:#f7b400}
  #brand-splash .bf-logo path{fill:none;stroke:currentColor;stroke-width:14;stroke-linejoin:miter;stroke-dasharray:1;stroke-dashoffset:1;animation:bfDraw .6s cubic-bezier(.2,0,0,1) forwards}
  #brand-splash .bf-wm{font-family:'Plus Jakarta Sans',system-ui,sans-serif;font-weight:800;font-synthesis:none;font-size:clamp(30px,9vw,46px);line-height:1;color:#fff;display:inline-flex}
  #brand-splash .bf-wm span{opacity:0;animation:bfRise .5s cubic-bezier(.2,0,0,1) forwards}
  #brand-splash .bf-wm .accent{color:#f7b400}
  #brand-splash .bf-wm .sp{width:.32em;animation:none}
  @keyframes bfDraw{to{stroke-dashoffset:0}}
  @keyframes bfRise{from{opacity:0;transform:translateY(.5em)}to{opacity:1;transform:translateY(0)}}
  @keyframes bfSafety{to{opacity:0;visibility:hidden;pointer-events:none}}
  /* Theme store hələ yüklənməyib — OS sxeminə uyğunlaş: dark soyuq açılış
     brend parıltı əvəzinə tətbiqin qara kətanına qarışsın. */
  @media (prefers-color-scheme:dark){
    #brand-splash{background:#090c11}
  }
  @media (prefers-reduced-motion:reduce){
    #brand-splash{animation:bfSafety .3s ease 2.4s forwards}
    #brand-splash .bf-logo path{animation:none;stroke-dashoffset:0}
    #brand-splash .bf-wm span{animation:none;opacity:1}
  }
</style>
<!-- <body>, app root-dan SONRA. Hər hərfə artan animation-delay: .32s + i*0.055s. -->
<div id="brand-splash" aria-hidden="true">
  <svg class="bf-logo" viewBox="0 0 100 100"><path pathLength="1" d="{{LOGO_PATH}}"/></svg>
  <div class="bf-wm"><!-- {{PROJECT_NAME}} hərflərini <span>-lara böl; boşluq = <span class="sp"></span> -->
    <span style="animation-delay:.32s">A</span><!-- … --><span style="animation-delay:.87s">p</span>
  </div>
</div>
```

```js
// App mount olub ilk kadr çəkiləndən SONRA çağır (React: createRoot().render-dən sonra).
function dismissSplash(){
  const el = document.getElementById('brand-splash'); if(!el) return;
  const MIN=1200, start=window.__splashStart||Date.now();
  setTimeout(()=>{
    el.classList.add('is-out');
    let done=false; const rm=()=>{if(done)return; done=true; el.remove();};
    el.addEventListener('transitionend', rm, {once:true}); setTimeout(rm,600);
  }, Math.max(0, MIN-(Date.now()-start)));
}
requestAnimationFrame(()=>requestAnimationFrame(dismissSplash));
```

## 3. Rəng kəsilməzliyi (PWA manifest)
- `background_color` = `#0b0f14` (splash fonu), `theme_color` = `#0b0f14` → native PWA splash da eyni tünd kanvasda; **ağ→rəng sıçrayışı olmasın**.
- **QEYD:** `theme_color` qızıl `#f7b400` QOYULMUR — status bar/başlıq zolağı TÜND qalmalıdır. Parlaq qızıl status bar həm sistem ikonlarının kontrastını pozur, həm də tünd kanvaslı tətbiqin üstündə yad zolaq kimi görünür. Qızıl yalnız məzmun daxilində vurğudur.

## 4. Brend ikonu — tövsiyə: şirkət loqosu **və ya** layihə məntiqinə uyğun ikon

PWA ikonu (`icon-192.png`, `icon-512.png`, apple-touch) üçün **iki yanaşmadan biri** seçilir — hər ikisi yumru künclü kvadratdır (`rx≈120/512`), içində domen qlifi (**lucide outline**):

**A) Qızıl fon — yumru kvadrat `#f7b400` + TÜND qlif `#1a1400`.**
Tətbiq loqosu ([07-ui-ux §13](07-ui-ux.md)) birbaşa PWA ikonu olur: qızıl fon, içində **tünd** domen simvolu. (Qızıl üzərində ağ qlif QADAĞAN — kontrast keçmir.)
- Nümunələr: tapşırıq → box; ödəniş → kart/manat; anbar → qutu; bildiriş → zəng; hesabat → chart; sifariş → səbət; auth → açar.
- Şablon SVG bu paketin **`brand/logo-square.svg`** faylındadır — daxili qlifi əvəz et.

**B) Tünd fon — yumru kvadrat `#0b0f14` + QIZIL qlif `#f7b400` (TÖVSİYƏ).**
Splash/landing kanvası ilə eyni tünd fon, qızıl domen simvolu → ekranda tünd temalı məhsul ailəsi ilə bir görünür və ikon şəbəkəsində parlaq qızıl kvadrat kimi bağırmır.
- **Misal: Authentication API → tünd yumru kvadrat içində qızıl açar (key).**
- Simvol üçün inline SVG və ya lucide/Tabler **outline** ikon işlət; şirkət brend çərçivəsi varsa qlifi onun içinə yerləşdirmək olar (çərçivə qızıl, daxili simvol qızıl/açıq tint).

**Hər iki halda:**
- **Generasiya (asılılıqsız etibarlı üsul):** ikonu brauzerdə brend fonunda render et (hərf → Plus Jakarta Sans 800; simvol → inline SVG / Tabler outline, brend çərçivəsi ilə), viewport-u dəqiq **512×512** və **192×192** qoyub PNG screenshot al (playwright/headless).
- **Maskable təhlükəsiz zona:** məzmun (hərf və ya çərçivə+simvol) mərkəzi **80%** daxilində; fon (qızıl `#f7b400` və ya tünd `#0b0f14`) kənarlara qədər dolsun (full-bleed). Manifest `purpose: "any maskable"`.
- Brauzer favicon ([07-ui-ux §13](07-ui-ux.md) loqosu) saxlanır; PWA app ikonu bu §4-ə görə qurulur.

## 5. Keçid animasiyaları
- 07 §5 tokenlərini işlət (`--transition-fast:150ms`, `--transition-base:250ms`) və ya genişləndirilmiş motion dəsti:
  `--motion-fast:120ms; --motion-standard:200ms; --motion-emphasized:320ms; --ease-standard:cubic-bezier(.2,0,0,1); --ease-spring:cubic-bezier(.1,.9,.2,1)`.
- **Route keçidi:** üstdə nazik (2px) brend "shimmer" zolağı **+** yeni səhifə məzmununun `pageIn` süzülməsi (opacity 0→1, translateY 8px→0, ~320ms).
- **Sidebar/header wordmark:** ilk yüklənmədə brend yazısı cızılaraq/qalxaraq açılır (splash-dan estafet).
- Animasiyalar qısa, məqsədli — "iş baş verir" siqnalı, yormadan.

## 6. Erişilebilirlik (məcburi)
- `@media (prefers-reduced-motion: reduce)` — splash daxil bütün animasiyalar sönür, son hal dərhal görünür.
- Splash dekorativdir → `aria-hidden="true"`. Kontrast WCAG AA.

## 7. Anti-pattern-lər (ETMƏ)
- ❌ Nəhəng base64 fontu birbaşa `index.html`-ə inline etmə — kövrəkdir (bir simvol korlanması `ERR_INVALID_URL`). **Preload + fayl referansı** işlət.
- ❌ Xüsusi display şrifti (əlavə olunarsa) glyph dəstini yoxlamadan bütün UI-ya / uzun/lokal mətnə tətbiq etmə — çox display şrifti Latın-only olur. (Plus Jakarta Sans latin-ext AZ hərflərini dəstəkləyir — onun üçün bu problem yoxdur.)
- ❌ JS-siz splash-ı sonsuz qoyma — həmişə CSS təhlükəsizlik avto-söndürməsi qoy.
- ❌ Tək çəkili brend fontunda `font-weight:700` (faux-bold) — `font-synthesis:none`.
- ❌ Splash-ı auth/şəbəkəyə bağlama (ilişər) — mount-a bağla.

---

## ✅ Qəbul meyarları (checklist)
- [ ] Wordmark `{{PROJECT_NAME}}` hər yerdə Plus Jakarta Sans 700–800-də; UI/lokal mətnlər Plus Jakarta Sans-da (latin-ext yüklənib), tofu yoxdur.
- [ ] Soyuq açılışda boş ağ ekran yoxdur; splash dərhal düzgün şriftlə görünür, "cızıl + qalx" animasiyası oynayır, sonra hamar itir.
- [ ] `prefers-reduced-motion`-da animasiya yoxdur, mətn dərhal görünür.
- [ ] PWA ikonu seçilib: qızıl fon + tünd qlif **və ya** tünd fon + qızıl qlif (tövsiyə), maskable təhlükəsiz zonada; manifest `background_color`/`theme_color` = `#0b0f14` (theme_color qızıl DEYİL).
- [ ] Route keçidlərində brend shimmer + `pageIn` süzülmə var.
- [ ] Build təmiz; font/ikon/manifest düzgün MIME ilə 200; konsolda font xətası yoxdur.
