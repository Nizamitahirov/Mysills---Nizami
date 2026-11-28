# 17 — Layihə Sənədləşməsi (İstifadəçi / Administrator / Developer Təlimatları)

> **Hər layihədə MƏCBURİDİR.** Hər layihə (web app, servis, worker, utility — fərq etməz)
> öz kökündə `docs/` qovluğunda **üç təlimat** saxlamalıdır: **İstifadəçi**, **Administrator**,
> **Developer**. Yeni layihə bootstrap-ında bunlar yaradılır; mövcud layihədə yoxdursa, iş
> "Done" sayılmadan əvvəl yaradılır. Bu standart bu üç sənədin **formatını, məzmununu və
> saxlanmasını** təyin edir.

---

## 1. Niyə və məcburilik

Kod özünü izah edir, amma **kimin necə istifadə edəcəyini, admin-in necə idarə edəcəyini və
developer-in necə davam etdirəcəyini** izah etmir. Bu üç sənəd həmin boşluğu bağlayır:

- **İstifadəçi** bilməlidir: bu nədir, necə girirəm, hansı ekranlar var, problem olanda nə edim.
- **Administrator** bilməlidir: hansı konfiq açarları, istifadəçi/icazə idarəsi, backup, monitorinq, servis.
- **Developer** (və AI agent) bilməlidir: memarlıq, stack, DB, cədvəllər, struktur, endpointlər, deploy.

**Qayda:** `docs/` və üç faylın hamısı **hər layihə üçün tələbdir**. Mövcuddursa yenilə; yoxdursa
əvvəlcə qur. Frontend olmayan (worker/servis) layihələrdə də üçü də yazılır — "İstifadəçi" o zaman
**operator/çağıran sistem** perspektivindən, "yoxdur" olan bölmələr isə açıq **"Yoxdur"** kimi
qeyd olunur (bölmə silinmir).

---

## 2. Fayl strukturu və adlandırma (dəyişməz)

Layihə kökündə **`docs/`** qovluğu, içində **dəqiq bu adlarla** üç fayl:

```
<Layihə>/
  docs/
    01-Istifadeci-Telimati.md      # User Guide      — son istifadəçi
    02-Administrator-Telimati.md   # Admin Guide     — konfiq / idarəetmə / operasiya
    03-Developer-Telimati.md       # Developer Guide — memarlıq / kod / deploy
```

- Ad ASCII (ç/ə YOX) — `Istifadeci`, `Telimati`. Nömrə prefiksi (`01-`, `02-`, `03-`) sıra üçün.
- Bir fayl da atlanmır. Layihəyə aid olmayan bölmə **silinmir**, məzmununda **"Yoxdur"** yazılır.

---

## 3. Ümumi format qaydaları (üç sənədə də aid)

1. **Başlıq bloku** — hər faylın ilk sətirləri:
   ```markdown
   # <Layihə> — <İstifadəçi | Administrator | Developer> Təlimatı

   **Layihə:** <tam ad> (<qısa təsvir>)
   **Sonuncu yeniləmə:** <YYYY-MM-DD>

   ---
   ```
2. **Dil:** `az` (məcburi). Ehtiyac varsa `en` paralel fayl (`docs/en/`) — amma **az əsasdır**.
3. **Ton auditoriyaya görə:**
   - 01 — sadə, jarqonsuz, "bir dəfə giriş edirsən, açılır" səviyyəsində. Son istifadəçi terminologiyası.
   - 02 — operativ, cədvəl-ağır (açar → təyinat), konkret endpoint/əmr/servis adı.
   - 03 — texniki, diaqram + kod yolu (`file:line`), stack versiyaları, DB parametrləri.
4. **Cədvəl-üstünlük:** konfiq açarları, ekranlar, rollar, endpointlər, cədvəllər — **cədvəllə** ver.
5. **Sirlər:** parol/açar/connection string sənəddə **maskalanır** (`Password=****`), açıq yazılmır.
6. **Həqiqət mənbəyi koddur:** sənəd izah edir, kodu təkrarlamır; kod dəyişəndə sənəd **"Sonuncu
   yeniləmə" tarixi ilə** yenilənir (bax §8). Uydurma yoxdur — yalnız kodda/deploydə real olan.
7. **Uzunluq oriyentiri:** 01 ~60–100 sətir, 02 ~85–120, 03 ~190–250. (Ölçü deyil, dolğunluq hədəfi.)

---

## 4. `01-Istifadeci-Telimati.md` — tələb olunan bölmələr

| # | Bölmə | Məzmun |
|---|-------|--------|
| 1 | **Bu nədir / nə işə yarayır** | Layihənin son istifadəçi dilində 2–4 abzas izahı; ekosistemdə yeri |
| 2 | **Sistemə giriş (auth)** | Auth axını (mərkəzi SSO varsa onun axını; Windows avtomatik giriş; terminal/əl ilə giriş halı — varsa) |
| 3 | **Əsas ekranlar və funksiyalar** | Ekran → kim görür → nə üçündür cədvəli + "gündəlik istifadə (addım-addım)" |
| 4 | **Rollar (qısa)** | user/manager/admin və s. — kimin nəyi görməsi |
| 5 | **Tez-tez verilən suallar / problem həlli** | "S: … C: …" formatında real problemlər (401, boş icazə, keçid və s.) |

> Frontend olmayan servisdə: §2/§3/§4 "İstifadəçi bu servislə birbaşa işləmir" + operator/nəticə
> (məs. e-poçt alan filial) perspektivi; §5 real operativ suallar.

---

## 5. `02-Administrator-Telimati.md` — tələb olunan bölmələr

| # | Bölmə | Məzmun |
|---|-------|--------|
| 1 | **Konfiqurasiya və parametrlər** | `appsettings.json`/`application.yml`/`.env` açar → təyinat cədvəli; token/CORS siyasəti; **sirlər maskalı** + env/secret-store xəbərdarlığı |
| 2 | **İstifadəçi və icazə idarəetməsi** | Rollar necə hesablanır; admin əməliyyatları (funksiya → endpoint); icazə (permission) strukturunun idarəsi |
| 3 | **Xarici servis / inteqrasiya** | Mərkəzi SSO qoşulması (varsa), API_KEY axını, digər servislərlə inteqrasiya (varsa) |
| 4 | **Hesabatlar və inzibati funksiyalar** | Audit, data keyfiyyəti, planlı işlər — admin görüntüsü |
| 5 | **Backup / monitorinq / log** | Backup skripti + DB yedəyi; log yeri/formatı; `/health` probu; **servis (NSSM/IIS/systemd)** adı + start/stop |

> Hər layihədə **audit** ([16-audit-logging.md](16-audit-logging.md)) və **`/health`**
> ([10-observability.md](10-observability.md)) olduğundan §4/§5 bunları əks etdirməlidir.

---

## 6. `03-Developer-Telimati.md` — tələb olunan bölmələr

| # | Bölmə | Məzmun |
|---|-------|--------|
| 1 | **Ümumi arxitektura** | 2–4 abzas + **mətnli data-axını diaqramı** (ASCII) — komponentlər, DB, xarici sistemlər, portlar |
| 2 | **Texnologiya stack-ı** | Backend (dəqiq versiya: .NET 10, AOT/Dapper.AOT, CQRS, Serilog…), Frontend (React+Vite/AG Grid…), infra |
| 3 | **Verilənlər bazası** | Növ/host/port/service/user cədvəli; connection string **maskalı**; pooling/qeydlər |
| 4 | **Cədvəllər və səlahiyyətlər** | Toxunulan obyekt → növ → əməliyyat (SELECT/INSERT…) → harada; GRANT skripti; nümunə SQL (DBA-clean: `SELECT *`/`DISTINCT` yox) |
| 5 | **Layihə strukturu** | Qovluq ağacı (şərhli) + əsas iş axını (kod səviyyəsində, `file`/`method` ilə) |
| 6 | **API endpointləri** | Marşrut → metod → təyinat; yoxdursa açıq **"Yoxdur"** (CLI/servis idarəsi izah olunur) |
| 7 | **Deploy və konfiqurasiya** | nginx/IIS/NSSM yeri; build (AOT publish əmri); deploy skripti ardıcıllığı; port/host |
| 8 | **Lokal işə salma** | `dotnet run`/`mvn`/`vite` əmrləri; lazımi ön şərtlər; sirlərin env ilə verilməsi |

> §1 diaqramı **məcburidir** — komponentlər arası axın (istək → servis → DB → nəticə) görünməlidir.
> §7 [03-devops.md](03-devops.md), §3–4 [02-architecture.md](02-architecture.md)
> qaydaları ilə uyğun olmalı.

---

## 7. Nümunə götürmə

Yeni sənəd yazanda ekosistemdəki **mövcud, bu standarta uyğun layihələrin** `docs/`
qovluğundan şablon götür. Yaxşı nümunə seçimi üçün oriyentir:

| Nümunə tipi | Nə üçün yaxşı nümunə |
|-------------|----------------------|
| SSO/hesab idarəetmə app-ı | Tam auth/rol/icazə axını, admin endpoint cədvəlləri |
| Frontend-siz servis/worker | "Yoxdur" bölmələri düzgün saxlanmış, diaqram, CLI idarə |
| DB-oxuyan hesabat app-ı | DB/cədvəl/GRANT bölmələrinin dolğun nümunəsi |

---

## 8. Saxlama və "Done" inteqrasiyası

- **Yeni layihə:** bootstrap-da `docs/` + üç fayl **yaradılır** (bax [project/PROCESSES.md §0](../project/PROCESSES.md)).
- **Hər dəyişiklik:** funksiya/ekran/endpoint/DB/deploy dəyişəndə aidiyyəti sənəd və **"Sonuncu
  yeniləmə"** tarixi yenilənir. Sənədi köhnə saxlamaq = yarımçıq iş.
- **"Done" tərifi:** iş yalnız o zaman bitmiş sayılır ki, `docs/` üç sənədi mövcud və cari olsun
  (bax [project/PROCESSES.md §5](../project/PROCESSES.md)).

## 9. AI agent axını

- Yeni layihə bootstrap axını (bax [project/PROCESSES.md §0](../project/PROCESSES.md)) bu üç
  sənədi **avtomatik yaradır**.
- Mövcud layihədə işə başlayan agent: `docs/` yoxdursa və ya köhnədirsə, **əvvəlcə** bu standartı
  və ekosistemdəki uyğun nümunəni oxuyub üç sənədi qurur/yeniləyir, sonra kodu.
