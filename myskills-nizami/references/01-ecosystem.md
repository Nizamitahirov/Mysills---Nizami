# 01 — Ekosistem Konteksti (ZeStudio)

> **Şirkət: ZeStudio** (software development studiyası) — domen **zestudio.az**, portal/hub **https://zestudio.az**. Bu paket ZeStudio-nun bütün layihələri üçün mərkəzi standartlar toplusudur — layihə fərqi standartdan güzəşt vermir.

## İki Layihə Növü (PROJECT_TYPE)

Hər layihə işə başlamazdan əvvəl növünü müəyyən et (STATE.md-də qeyd olunur):

### A) `client` — sifariş layihələri
Müştərilər üçün vebsayt/platforma/app (müxtəlif sahələr).
- **Frontend ÇEVİK:** vizual kimlik (rəng, şrift, loqo, layout üslubu) müştərinin brendinə görə sərbəst. Panel/landing xətləri yalnız **default başlanğıc nöqtəsidir**.
- **Keyfiyyət qaydaları yenə MƏCBURİ:** tam responsivlik, WCAG AA kontrast, ≥1024 AG Grid / <1024 tile card, skeleton/donma qadağası, `prefers-reduced-motion`, 8pt grid, dark mode texnikası (tətbiq olunursa).
- **Backend SABİT və MÜZAKİRƏSİZ:** C# (.NET) + Clean Architecture + CQRS + Native AOT. Java YOXDUR.

### B) `product` — ZeStudio-nun daxili məhsulları
Abunəliklə satılan SaaS (CRM, Task Management, ERP, Wiki və s.). Mövcud nümunə: **ZDEV → `dev.zestudio.az`**.
- Hər məhsulun **iki üzü** var: landing (marketinq saytı) + ana panel (dashboard) — hər ikisi **SABİT dizayn xətti**, məhsuldan-məhsula dəyişmir.
- Domen sxemi: `<məhsul>.zestudio.az`; bir ZeStudio hesabı → bütün məhsullar (mərkəzi SSO); footer-də "Built by ZeStudio".
- Tam qayda: [19-product-ecosystem.md](19-product-ecosystem.md).

## Standartların Tətbiqi Cədvəli

| Standart | `client` | `product` |
|----------|----------|-----------|
| [02-architecture](02-architecture.md), [05-security](05-security.md), [09-testing](09-testing.md), [10-observability](10-observability.md), [11-api-design](11-api-design.md), [12-i18n](12-i18n.md), [13-data-privacy](13-data-privacy.md), [16-audit](16-audit-logging.md), [17-docs](17-documentation.md) | ✅ Məcburi | ✅ Məcburi |
| [07-ui-ux](07-ui-ux.md) Core panel xətti (§7–§13) | Default (müştəri brendi ilə əvəzlənə bilər) | ✅ SABİT — dəyişmir |
| [07-ui-ux](07-ui-ux.md) keyfiyyət qaydaları (§1–§6) | ✅ Məcburi | ✅ Məcburi |
| [14-branding-animation](14-branding-animation.md) | Müştəri brendinə uyğun | ZeStudio brendi (qızılı `#f7b400`, Plus Jakarta Sans) |
| [18-landing-design](18-landing-design.md) Landing xətti | Referans/default | ✅ SABİT — dəyişmir |
| [19-product-ecosystem](19-product-ecosystem.md) | — | ✅ Məcburi (SSO, abunəlik, UI kit versiyası, domen) |

## Ortaq Servislər
- Mərkəzi servislər (ZeStudio auth/SSO, mərkəzi audit servisi, portal/hub) **product** layihələrində standart hissədir; **client** layihələrində yalnız müqavilə tələb edirsə — yoxdursa hər standartın "lokal alternativ" qaydası tətbiq olunur (məs. lokal append-only audit, [16](16-audit-logging.md)).
- Frontend hər iki növdə **React + Vite** (Blazor istifadə edilmir).

## İstifadə Prinsipi
1. Əvvəlcə PROJECT_TYPE-ı müəyyən et, sonra yuxarıdakı cədvələ görə aidiyyəti standartları oxu.
2. Layihənin **faktiki tələbini** oxu; lazım olmayan domen biliklərini kodda fərz etmə.
3. Domenə xas detalları yalnız həmin layihədə təsdiqlənəndə əlavə et — "Claude Code" fəlsəfəsi (lazımsız mürəkkəblikdən qaç).
