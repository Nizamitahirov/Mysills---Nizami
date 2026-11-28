---
name: myskills-nizami
description: Myskills - Nizami — ZeStudio şirkətinin mərkəzi inkişaf standartları (Azərbaycan dilində) — ekosistem və layihə növləri (client/product), təhlükəsizlik, UI/UX və panel dizayn xətti, i18n (az/en/ru, vaxt, AZN, Excel), brend wordmark/splash/animasiya, layihə sənədləşməsi, landing dizayn xətti, məhsul ekosistemi (SSO, abunəlik, domen). Use when the user asks to follow ZeStudio standards, to audit or build UI, security, i18n, branding, landing pages or documentation "ZeStudio standartına görə", or mentions zestudio.az / ZeStudio products.
---

# Myskills - Nizami

ZeStudio standartları paketi.

Bu skill ZeStudio-nun standart sənədlərini (`references/`) yükləyir. Tapşırığa aid olan faylı **oxu və ona əməl et** —
hamısını birdən yükləmə.

## Hansı fayl nə vaxt

| Fayl | Nə vaxt oxu |
|------|-------------|
| [01-ecosystem.md](references/01-ecosystem.md) | **Həmişə ilk** — layihə növü (`client` / `product`) və hansı standartın məcburi olduğu cədvəli |
| [05-security.md](references/05-security.md) | Auth, token, rate limit, şifrələmə, başlıqlar, CORS/CSRF, IDOR, fayl yükləmə, sirlər |
| [07-ui-ux.md](references/07-ui-ux.md) | İstənilən UI işi: responsivlik, grid vs tile card, animasiya, rəng/token, dark mode, PWA |
| [12-i18n.md](references/12-i18n.md) | Dillər, vaxt zonası, valyuta (AZN), rəqəm/tarix formatı, Excel export/import |
| [14-branding-animation.md](references/14-branding-animation.md) | Wordmark, açılış splash, keçid animasiyaları, brend ikonu |
| [17-documentation.md](references/17-documentation.md) | İstifadəçi / administrator / developer təlimatları (`docs/`) |
| [18-landing-design.md](references/18-landing-design.md) | Məhsulun landing (marketinq) səhifəsi |
| [19-product-ecosystem.md](references/19-product-ecosystem.md) | ZeStudio məhsulları: SSO, abunəlik, domen, ortaq UI kit |

## Qaydalar

1. Əvvəlcə layihə növünü müəyyən et ([01-ecosystem.md](references/01-ecosystem.md)); aidiyyəti cədvələ görə seç.
2. Standart sənəddə başqa fayla istinad varsa və həmin fayl `references/`-də **yoxdursa**
   (məs. `02-architecture`, `09-testing`, `10-observability`, `11-api-design`, `13-data-privacy`, `16-audit-logging`,
   `project/*`, `prompts/*`), bunu istifadəçiyə de — məzmununu təxmin etmə.
3. **Bu repoda (Jabr)**: Jabr-ın mövcud stack-i Node.js (Fastify) + React + Postgres-dir. ZeStudio-nun
   "backend C# (.NET) məcburidir" qaydasını Jabr-a **avtomatik tətbiq etmə** — stack dəyişikliyi yalnız istifadəçi
   açıq şəkildə istəsə. UI/UX, təhlükəsizlik, i18n və sənədləşmə qaydalarını isə audit/təkmilləşdirmə üçün referans kimi istifadə et.
4. Standart ilə mövcud kod ziddiyyət təşkil edəndə dəyişikliyi etməzdən əvvəl fərqi istifadəçiyə göstər.

Mənbə: istifadəçinin Google Drive qovluğu (ZeStudio standartları), 8 fayl.
