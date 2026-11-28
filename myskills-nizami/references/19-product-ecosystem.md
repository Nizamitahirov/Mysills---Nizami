# 19 — ZeStudio Məhsul Ekosistemi (PROJECT_TYPE: `product`)

> **ƏSAS TƏLƏB:** ZeStudio-nun daxili məhsulları (abunəliklə satılan SaaS: CRM, Task Management, ERP, Wiki və s.) **bir ailə kimi** görünür və davranır. İstifadəçi bir məhsuldan digərinə keçəndə yeni sistemə düşdüyünü hiss etməməlidir: eyni dizayn xətti, eyni hesab, eyni davranış konvensiyaları. Bu sənəd yalnız `PROJECT_TYPE: product` layihələrinə aiddir — sifariş (`client`) layihələri üçün bax: [01-ecosystem.md](01-ecosystem.md).

---

## 1. Məhsul Anatomiyası — İki Üz

Hər ZeStudio məhsulunun **iki üzü** var və hər ikisi **SABİT dizayn xəttinə** tabedir:

| Üz | Nə üçün | Standart | Status |
|----|---------|----------|--------|
| **Landing üzü** | Marketinq / commercial sayt (single və ya multi-page): hero, feature-lər, pricing, CTA | [18-landing-design.md](18-landing-design.md) | **SABİT xətt** |
| **Ana panel** | Login-dən sonrakı dashboard — məhsulun əsl iş mühiti | [07-ui-ux.md](07-ui-ux.md) (§7–§13 Core xətti) | **SABİT xətt** |

- **Dizayn xətləri məhsuldan-məhsula DƏYİŞMİR.** Nə landing, nə panel xəttində məhsul öz "fərdi üslubunu" icad etmir — rəng, şrift, layout, komponent davranışı bütün məhsullarda eynidir. Fərqlənən yalnız məhsulun **adı, loqo qlifi, məzmunu və domen** olur.
- Brend dəyərləri (qızılı `#f7b400`, Plus Jakarta Sans, JetBrains Mono və s.) — mənbə: [14-branding-animation.md](14-branding-animation.md) və [07-ui-ux.md §7](07-ui-ux.md).
- ❌ **QADAĞAN:** məhsul üçün ayrıca rəng palitrası, ayrıca şrift, "bu məhsul fərqli olsun" istisnası. Belə istək yalnız [DECISIONS.md](../project/DECISIONS.md)-də ADR + rəhbər təsdiqi ilə mümkündür.

## 2. Domen Sxemi

- Şirkət portalı / hub: **https://zestudio.az** — bütün məhsulların girişi, hesab idarəsi, abunəlik səhifəsi.
- Hər məhsul: **`<məhsul>.zestudio.az`** subdomen sxemi. Nümunə: **ZDEV → `dev.zestudio.az`**.
- Hər məhsulun (həm landing, həm panel) footer-ində **"Built by ZeStudio"** imzası + loqo (dark/light variantı) — bax [18-landing-design.md](18-landing-design.md) footer bölməsi.
- Landing və panel **eyni domendə** yaşayır: root (`/`) = landing, login-dən sonra panel (məs. `/app`). Ayrı `app.<məhsul>.zestudio.az` bölünməsi yalnız texniki zərurətdə (ADR ilə).
- TLS bütün subdomenlərdə məcburidir ([05-security.md §3, §15](05-security.md)); daxili sertifikat istisnaları yalnız `*.zestudio.az` suffiksinə scoped ola bilər ([05-security.md §15.1](05-security.md)).

## 3. Ortaq Hesab — Bir ZeStudio Hesabı, Bütün Məhsullar (SSO)

- **Bir ZeStudio hesabı = bütün məhsullara giriş.** Heç bir məhsul öz ayrıca istifadəçi/parol bazasını qurmur — autentifikasiya **mərkəzi ZeStudio auth servisinə** verilir (portal domenində).
- Token axını [05-security.md](05-security.md) ilə eynidir:
  1. İlk giriş → mərkəzi auth servisi (SSO) → məhsul backend-i SSO tokenini yoxlayır;
  2. Backend **daxili JWT** buraxır; sonrakı sorğular daxili JWT ilə gedir;
  3. Daxili JWT **self-renewal** edir — hər sorğuda SSO-ya qayıtma YOXDUR.
- **Token yalnız backend-də deşifrə olunur** — brauzerdə heç vaxt ([05-security.md §5, §12](05-security.md)). API açarları yalnız server env / secret store-da ([05-security.md §1, §18](05-security.md)).
- **Dev mühiti:** sadə "developer user" bypass ([CLAUDE.md](../CLAUDE.md) Qızıl Qayda 5); **Prod:** yalnız mərkəzi auth.
- Auth hadisələrini mərkəzi auth servisi özü loglayır — məhsullar onları audit-də təkrarlamır ([16-audit-logging.md](16-audit-logging.md)).

## 4. Abunəlik və Entitlement

- **Girişdə abunəlik yoxlanışı məcburidir:** login uğurlu olsa belə, məhsul istifadəçinin (və ya təşkilatının) **aktiv planını** mərkəzi entitlement mənbəyindən oxuyur və daxili JWT-yə/permission set-inə çevirir.
- **Plan → permission boolean-ları.** İcazələr plan adına görə deyil, boolean permission dəyərinə görə yoxlanır ([05-security.md §4](05-security.md)): plan sadəcə permission dəstini **doldurur** (`Permissions.Reports.Export == true`). Kodda `if (plan == "Pro")` QADAĞANDIR.
- **Plan dəyişimi:** upgrade dərhal qüvvəyə minir (permission set yenilənir — ən geci daxili JWT renewal dövründə); downgrade-də artıq mövcud data silinmir, yalnız limiti aşan funksiyalar bağlanır.
- **Abunəlik bitəndə:**
  1. **Grace period** (default 7 gün, məhsul ADR ilə dəyişə bilər) — tam funksionallıq + interfeysdə aydın xəbərdarlıq banneri;
  2. Grace bitdikdən sonra → **read-only rejim**: istifadəçi datasına baxa və export edə bilir, yaza/dəyişə bilmir; hər yazma cəhdi ödəniş səhifəsinə yönləndirən aydın mesajla qarşılanır;
  3. Data silinməsi yalnız [13-data-privacy.md](13-data-privacy.md) retention qaydaları üzrə.
- **Landing pricing ↔ real planlar uzlaşmalıdır:** landing-dəki `.price-card`-larda göstərilən plan adları, limitlər və funksiyalar backend-dəki real entitlement konfiqurasiyası ilə **eyni mənbədən** gəlir və ya release yoxlanışında tutuşdurulur. Landing-də "var" deyilən funksiya panel-də olmaya bilməz.

## 5. Versiyalanan Ortaq UI Kit

- **`design/ui-kit/` TƏK MƏNBƏDİR.** Bütün məhsullar paneli bu kit üzərində qurur ([07-ui-ux.md](07-ui-ux.md)).
- **Fork QADAĞANDIR.** Məhsul kit-in kodunu öz repo-suna köçürüb dəyişmir — kit-i **versiyalanmış asılılıq** kimi götürür (paket/registry və ya pinned git tag). `package.json`-da konkret versiya: `"@zestudio/ui-kit": "1.4.x"`.
- **Dəyişiklik axını:** məhsula lazım olan komponent düzəlişi → kit repo-suna PR → yeni kit versiyası → bütün məhsullar növbəti upgrade-də alır. Lokal "müvəqqəti" override yalnız kit-ə PR açılıbsa və ADR-də qeyd olunubsa.
- Məqsəd: **ailə görünüşü dağılmasın** — bir məhsulda düzələn düymə/kart/token bütün məhsullara yayılsın, heç bir məhsul köhnəlmiş və ya "öz variantı" olan kit-lə qalmasın.
- Kit breaking-change buraxanda semver major + miqrasiya qeydi; məhsullar minor/patch-i sərbəst, major-u planlı götürür.

## 6. Məhsullar Arası Keçid və Vahid Konvensiyalar

- **Məhsul-switcher:** hər panelin header-ində ZeStudio məhsul menyusu (grid-ikon) — istifadəçinin abunə olduğu digər məhsullara və **hub-a (https://zestudio.az)** keçid. Sidebar-dakı portal promo-kartı ([CLAUDE.md](../CLAUDE.md) Qızıl Qayda 11) hub-a yönəlir.
- **Vahid profil konvensiyası:** ad/avatar/dil/tema kimi profil parametrləri hesab səviyyəsindədir (mərkəzi hesab), məhsul səviyyəsində deyil — bir məhsulda dark mode seçən istifadəçi hamısında dark görür.
- **Vahid bildiriş konvensiyası:** bildiriş zəngi header-də eyni yerdə, eyni komponentlə (UI kit); məhsuldaxili bildirişlər məhsulda qalır, hesab/abunəlik bildirişləri hub-dan gəlir.
- Keçidlər SSO sayəsində **yenidən login tələb etmir**.

## 7. Backend

Hər məhsulun backend-i şirkət standartı ilə eynidir — məhsul olması güzəşt vermir:

- **C# (.NET) + Clean Architecture + CQRS + Native AOT** — detallar: [02-architecture.md](02-architecture.md). Java YOXDUR.
- Hər məhsul öz DB-si və öz deploy vahidi olan **müstəqil servisdir**; ortaq nöqtələr yalnız mərkəzi auth/entitlement və audit servisidir.
- Audit ([16](16-audit-logging.md)), observability ([10](10-observability.md)), API dizayn ([11](11-api-design.md)), i18n ([12](12-i18n.md)), test ([09](09-testing.md)), sənədləşmə ([17](17-documentation.md)) — hamısı olduğu kimi tətbiq olunur.

---

## ✅ Məhsul Yoxlama Siyahısı

- [ ] Landing üzü [18-landing-design.md](18-landing-design.md) xəttinə birəbir uyğundur (token, komponent lüğəti, dark-first).
- [ ] Ana panel [07-ui-ux.md](07-ui-ux.md) Core xəttinə birəbir uyğundur; məhsula xas rəng/şrift icad edilməyib.
- [ ] Domen `<məhsul>.zestudio.az` sxemindədir; footer-də "Built by ZeStudio" imzası var.
- [ ] Ayrıca istifadəçi/parol bazası YOXDUR — mərkəzi ZeStudio auth (SSO → daxili JWT self-renewal, token yalnız backend-də).
- [ ] Girişdə abunəlik yoxlanışı var; plan permission boolean-larına çevrilir (`if plan == "Pro"` yoxdur).
- [ ] Abunəlik bitmə davranışı qurulub: grace period → read-only rejim → retention.
- [ ] Landing pricing real entitlement planları ilə uzlaşır.
- [ ] UI kit fork edilməyib — `design/ui-kit/` versiyalanmış asılılıq kimi götürülür.
- [ ] Header-də məhsul-switcher + hub keçidi; profil/tema hesab səviyyəsindədir.
- [ ] Backend: C# + Clean Architecture + CQRS + Native AOT ([02-architecture.md](02-architecture.md)).
- [ ] Audit, observability, docs və digər məcburi standartlar tam tətbiq olunub.
