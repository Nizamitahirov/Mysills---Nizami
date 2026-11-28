# 05 — Sərt Təhlükəsizlik Tələbləri (Security Rules)

## 1. API Key Mühafizəsi
- API key-i **heç bir halda** frontend layihələrində, brauzer yaddaşında və ya Git repozitoriyasında (kod daxilində) saxlamayın.
- Mütləq **server tərəfindən idarə olunan Environment Variables**-dan istifadə edin.

## 2. Token Validasiyası və Replay Attack Mühafizəsi
- Hər sorğuda mütləq **`Exp`** sahəsini yoxlayın. Format: **Unix Timestamp** (`ToUnixTimeSeconds`).
- Mərkəzi SSO/OIDC provayderindən gələn **qısaömürlü auth tokenlər** (məs. 3 dəqiqəlik ömür) vaxtı bitən kimi dərhal **rədd edilir** — uzunömürlü SSO tokeni qəbul etmə.
- Server-to-server / hub ssenarilərində `Iat` (Unix saniyə) parametri mütləq **±60 saniyəlik replay window** daxilində yoxlanılmalıdır.

## 3. HTTPS Protokolu
- Bütün `redirectUri` ünvanları mütləq **HTTPS** ilə işləməlidir.
- HTTP üzərindən yönləndirmələrə **icazə verilmir**.

## 4. İcazələrin İdarə Edilməsi (Qızıl Qayda)
- Düymələri/keçidləri istifadəçinin **qrup/rol adına görə deyil**, token daxilindəki iyerarxik strukturdan gələn **konkret icazə boolean dəyərinə görə** idarə edin:
  ```
  Permissions.Modul.AltModul.Approve == true
  ```

---

## 5. Backend Token Deşifrələnməsi (C# AES-256-CBC — legacy format)

Bəzi mərkəzi auth provayderlərinin tokeni **AES-256-CBC** ilə şifrələnmiş olur. **IV (Initialization Vector) tokenin ilk 16 baytıdır.** Qalan hissə şifrəli mətndir. Token **yalnız backend-də** deşifrə olunur — heç vaxt brauzerdə.

> ⚠️ **İnteqrallıq qeydi:** CBC rejimi **authenticated encryption deyil** — şifrəli mətnin dəyişdirilməsini (tampering / padding oracle) aşkar etmir. Bu format **xarici auth provayder tərəfindən təyin olunduqda** mövcud servislər ona uyğun qalır. Lakin **yeni daxili şifrələmələrdə CBC qadağandır** — bax: aşağıdakı **§7 Şifrələmə Standartı**.

```csharp
public AuthUser Verify(string encryptedToken, string apiKey) {
    byte[] fullCipher = Convert.FromBase64String(encryptedToken);
    byte[] keyBytes = Encoding.UTF8.GetBytes(apiKey.PadRight(32)).Take(32).ToArray();
    using (Aes aes = Aes.Create()) {
        aes.Key = keyBytes;
        aes.Mode = CipherMode.CBC;
        aes.Padding = PaddingMode.PKCS7;
        byte[] iv = fullCipher.Take(16).ToArray();
        byte[] cipher = fullCipher.Skip(16).ToArray();
        using (var decryptor = aes.CreateDecryptor(aes.Key, iv)) {
            using (var ms = new MemoryStream(cipher)) {
                using (var cs = new CryptoStream(ms, decryptor, CryptoStreamMode.Read)) {
                    using (var sr = new StreamReader(cs)) {
                        string decryptedJson = sr.ReadToEnd();
                        var user = JsonSerializer.Deserialize<AuthUser>(decryptedJson);

                        // Təhlükəsizlik Validasiyası: Exp sahəsinin yoxlanılması
                        long currentUnix = DateTimeOffset.UtcNow.ToUnixTimeSeconds();
                        if (user == null || currentUnix > user.Exp) {
                            throw new UnauthorizedAccessException(
                                "Tokenin istifadə müddəti bitib və ya etibarsızdır.");
                        }
                        return user;
                    }
                }
            }
        }
    }
}
```

---

## 6. Rate Limiting (Sorğu Tezliyinin Məhdudlaşdırılması)

**Hər API-da rate limiting MƏCBURİDİR.** Strategiya qatlıdır (*defense in depth*): **Nginx**-də kobud filtr + **.NET**-də dəqiq biznes limiti.

### Tövsiyə olunan limit profilləri (başlanğıc dəyərlər)

| Endpoint qrupu | Limit | Pəncərə / açar | Səbəb |
|----------------|-------|----------------|-------|
| **Auth** (`/api/auth/sso/callback`, `/api/auth/refresh`, `/auth/external`) | **5–10** | 1 dəq / IP | Brute-force qoruması |
| **Authenticated API** (ümumi) | **100** | 1 dəq / **istifadəçi (JWT sub)** | Suiistifadə |
| **Ağır endpointlər** (BI / hesabat / export) | **5 paralel** | concurrency / istifadəçi | DB qorunması |
| **Anonim / public** | **30** | 1 dəq / IP | Scraping / DoS |

### .NET — built-in `RateLimiter` (Native AOT uyğun, əlavə asılılıq yox)

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.OnRejected = async (ctx, ct) =>
    {
        if (ctx.Lease.TryGetMetadata(MetadataName.RetryAfter, out var ra))
            ctx.HttpContext.Response.Headers.RetryAfter = ((int)ra.TotalSeconds).ToString();
        await ctx.HttpContext.Response.WriteAsJsonAsync(
            new { error = "Çox sayda sorğu. Bir az sonra yenidən cəhd edin." }, ct);
    };

    // Qlobal: IP başına sliding window
    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(ctx =>
        RateLimitPartition.GetSlidingWindowLimiter(
            ctx.Connection.RemoteIpAddress?.ToString() ?? "unknown",
            _ => new SlidingWindowRateLimiterOptions { PermitLimit = 100, Window = TimeSpan.FromMinutes(1), SegmentsPerWindow = 6 }));

    // Auth: sərt fixed window (brute-force)
    options.AddPolicy("auth", ctx =>
        RateLimitPartition.GetFixedWindowLimiter(
            ctx.Connection.RemoteIpAddress?.ToString() ?? "unknown",
            _ => new FixedWindowRateLimiterOptions { PermitLimit = 5, Window = TimeSpan.FromMinutes(1) }));
});

app.UseRateLimiter();
app.MapPost("/api/auth/sso/callback", SsoCallback).RequireRateLimiting("auth");
app.MapPost("/api/auth/refresh",     Refresh).RequireRateLimiting("auth");
```

### Nginx reverse proxy səviyyəsində

```nginx
# http {} blokunda
limit_req_zone  $binary_remote_addr zone=api:10m  rate=100r/m;
limit_req_zone  $binary_remote_addr zone=auth:10m rate=10r/m;
limit_conn_zone $binary_remote_addr zone=conn:10m;

# server {} blokunda
location /api/auth/ { limit_req zone=auth burst=5  nodelay; limit_req_status 429; proxy_pass http://backend; }
location /api/      { limit_req zone=api  burst=20 nodelay; limit_conn conn 20; limit_req_status 429; proxy_pass http://backend; }
```

> ⚠️ **Reverse proxy arxasında IP problemi:** `proxy_pass` arxasında .NET `RemoteIpAddress` Nginx-in IP-sini göstərir. Mütləq `ForwardedHeaders` middleware (`X-Forwarded-For`) konfiqurasiya edin — əks halda həm rate limiting, həm audit log **yanlış IP** yazar.
>
> ⚠️ **Çoxlu instance (load-balanced):** in-memory limiter hər node-da ayrıca sayır → real limit istənildiyindən böyük olur. Bu halda **Redis əsaslı paylanmış rate limiter** istifadə edin.

---

## 7. Authenticated Encryption — AES-256-GCM (Yeni Servislər)

**Yeni daxili şifrələmələrdə AES-256-GCM MƏCBURİDİR.** GCM həm məxfilik, həm də **inteqrallıq** (authentication tag) verir — dəyişdirilmiş şifrəli mətn deşifrə zamanı dərhal `CryptographicException` atır. AES-CBC (HMAC-sız) **qadağandır**.

### Prinsiplər
- Açar **heç vaxt** `PadRight()` kimi sadə doldurma ilə törədilməməlidir. Düzgün KDF: **HKDF** (paylaşılan açardan) və ya **PBKDF2/Argon2id** (paroldan).
- **Nonce (12 bayt) hər şifrələmədə unikal** olmalıdır — GCM-də nonce təkrarı **fatal** təhlükəsizlik qüsurudur. Həmişə `RandomNumberGenerator` ilə yarat.
- Hər şifrələmədə təsadüfi **salt** istifadə et ki, eyni master açardan hər dəfə fərqli işçi açar alınsın.
- Parol hash-i (lazımdırsa): **Argon2id** və ya yüksək iterasiyalı **PBKDF2**; **MD5/SHA1 qadağan**.

### .NET nümunə (Native AOT uyğun — `System.Security.Cryptography`)

```csharp
using System.Security.Cryptography;
using System.Text;

// Format: [salt(16)][nonce(12)][ciphertext(N)][tag(16)] → Base64
public static class SecureCipher
{
    private const int SaltSize = 16, NonceSize = 12, TagSize = 16, KeySize = 32;

    public static string Encrypt(string plaintext, string masterKey)
    {
        byte[] salt  = RandomNumberGenerator.GetBytes(SaltSize);
        byte[] nonce = RandomNumberGenerator.GetBytes(NonceSize);
        byte[] key   = DeriveKey(masterKey, salt);

        byte[] plain  = Encoding.UTF8.GetBytes(plaintext);
        byte[] cipher = new byte[plain.Length];
        byte[] tag    = new byte[TagSize];

        using (var aes = new AesGcm(key, TagSize))
            aes.Encrypt(nonce, plain, cipher, tag);

        byte[] result = new byte[SaltSize + NonceSize + cipher.Length + TagSize];
        Buffer.BlockCopy(salt,   0, result, 0, SaltSize);
        Buffer.BlockCopy(nonce,  0, result, SaltSize, NonceSize);
        Buffer.BlockCopy(cipher, 0, result, SaltSize + NonceSize, cipher.Length);
        Buffer.BlockCopy(tag,    0, result, SaltSize + NonceSize + cipher.Length, TagSize);
        return Convert.ToBase64String(result);
    }

    public static string Decrypt(string encrypted, string masterKey)
    {
        byte[] data = Convert.FromBase64String(encrypted);
        var salt   = data.AsSpan(0, SaltSize);
        var nonce  = data.AsSpan(SaltSize, NonceSize);
        int len    = data.Length - SaltSize - NonceSize - TagSize;
        var cipher = data.AsSpan(SaltSize + NonceSize, len);
        var tag    = data.AsSpan(SaltSize + NonceSize + len, TagSize);

        byte[] key   = DeriveKey(masterKey, salt.ToArray());
        byte[] plain = new byte[len];
        using (var aes = new AesGcm(key, TagSize))
            aes.Decrypt(nonce, cipher, tag, plain); // tag uyğunsuzdursa CryptographicException
        return Encoding.UTF8.GetString(plain);
    }

    // HKDF-SHA256 ilə açar törətmə — PadRight YOX
    private static byte[] DeriveKey(string masterKey, byte[] salt) =>
        HKDF.DeriveKey(HashAlgorithmName.SHA256,
            ikm: Encoding.UTF8.GetBytes(masterKey),
            outputLength: KeySize, salt: salt,
            info: Encoding.UTF8.GetBytes("app-aead-v1")); // layihə-spesifik sabit context string
}
```

> ℹ️ Master açar env / secret store-dan gəlir (bax: §18). Tag uyğunsuzluğunda **detal sızdırma** — yalnız ümumi "decryption failed" qaytar.

## 8. Daxili JWT Təhlükəsizliyi

- İmza: **RS256** (asimmetrik, tövsiyə) və ya güclü **HS256** (≥256-bit secret env-də).
- Validasiya zəruri: `exp`, `nbf`, **`iss`**, **`aud`**. `alg: none` **qəti rədd edilir**.
- Secret/private key yalnız env / secret store-da; repo-da yox. Açar rotasiyası planlaşdırılır (`kid` ilə).

## 9. Security Headers (HTTP Təhlükəsizlik Başlıqları)

**Hər cavabda məcburi** başlıqlar dəsti. İdeal yer — **Nginx** (mərkəzləşmiş), amma backend təkbaşına da işləyə bilərsə (.NET middleware) qoyulmalıdır.

| Başlıq | Dəyər | Nəyə qarşı qoruyur |
|--------|-------|--------------------|
| `Strict-Transport-Security` (HSTS) | `max-age=31536000; includeSubDomains; preload` | SSL-strip, HTTP downgrade |
| `Content-Security-Policy` (CSP) | `default-src 'self'; frame-ancestors 'none'; object-src 'none'; base-uri 'self'` | XSS, data injection |
| `X-Content-Type-Options` | `nosniff` | MIME sniffing |
| `X-Frame-Options` | `DENY` | Clickjacking |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Referrer sızması |
| `Permissions-Policy` | `geolocation=(), camera=(), microphone=()` | Lazımsız brauzer API-ləri |
| `server_tokens` / `Server` | gizlət / sil | Versiya məlumat sızması |

### Nginx (tövsiyə — mərkəzləşmiş)

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
add_header Content-Security-Policy "default-src 'self'; frame-ancestors 'none'; object-src 'none'; base-uri 'self'" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "geolocation=(), camera=(), microphone=()" always;
server_tokens off;
```

### .NET middleware (backend birbaşa expose olunduqda)

```csharp
app.Use(async (ctx, next) =>
{
    var h = ctx.Response.Headers;
    h["X-Content-Type-Options"] = "nosniff";
    h["X-Frame-Options"]        = "DENY";
    h["Referrer-Policy"]        = "strict-origin-when-cross-origin";
    h["Content-Security-Policy"]= "default-src 'self'; frame-ancestors 'none'; object-src 'none'; base-uri 'self'";
    h["Permissions-Policy"]     = "geolocation=(), camera=(), microphone=()";
    h.Remove("Server");
    await next();
});
app.UseHsts(); // yalnız Production-da; HTTPS məcburiliyi üçün UseHttpsRedirection ilə birlikdə
```

> ⚠️ **CSP qeydi:** React + Vite frontend-də inline script/style olarsa, `'unsafe-inline'` əvəzinə **nonce/hash** istifadə edin. HSTS `preload` yalnız bütün subdomenlər HTTPS olduqda qoyulmalıdır (geri qaytarmaq çətindir).
> **HSTS-i yalnız Nginx-də VƏ YA .NET-də qoyun** — ikiqat təkrar başlığı yaratmasın.

## 10. CORS Siyasəti

- `Access-Control-Allow-Origin: *` **qadağandır**. Yalnız **məlum frontend originləri** (allowlist).
- `credentials: 'include'` istifadə olunduğu üçün origin allowlist daha kritikdir; wildcard + credentials birlikdə işləməz və təhlükəlidir.

## 11. CSRF Qorunması

- Refresh tokeni `httpOnly` cookie-də olduğundan endpoint **CSRF-ə açıqdır**.
- Tələb: cookie-lərdə **`SameSite=Strict`/`Lax` + `Secure`**, üstəlik **Origin/Referer yoxlaması** və ya anti-forgery token.

## 12. Frontend Token Saxlanması

- `localStorage`-da access JWT **XSS-ə açıqdır**.
- Tövsiyə: access tokeni də **`httpOnly + Secure + SameSite` cookie**-də saxlamaq, ən azı **güclü CSP** ilə XSS səthini azaltmaq.

## 13. Input Validasiyası və SQL Injection

- **Dapper.AOT-da HƏMİŞƏ parametrli sorğu** (`@param`). String concatenation ilə SQL qurmaq **qadağandır** — bu həm SQL injection riskidir, həm də AOT interceptor-u sındırır (dinamik SQL intercept olunmur). Dapper.AOT `DAP###` analizatorları bunu build-də işarələyir.
- Bütün gələn modellər server tərəfdə **validasiya olunur** (tip, uzunluq, aralıq, allowlist).
- **Payload ölçü limiti** (`MaxRequestBodySize`) və request timeout — DoS qoruması.

## 14. Audit Log, Xəta İdarəetməsi və Asılılıqlar

- **Audit:** auth success/fail, permission denial, kritik əməliyyatlar loglanır.
- **Masking:** token / API key / parol / şəxsi məlumat (PII) **heç vaxt log-a düşmür** (Serilog destructuring + redaction).
- **Xəta:** prod-da `ProblemDetails`; stack trace / daxili detal sızması yox; auth xətaları ümumi (user enumeration qoruması).
- **Asılılıqlar:** SCA + secret scan alətləri (məs. Aikido, Endor Labs, Dependabot, gitleaks) CI-ya bağlanır; SBOM + sirr rotasiyası.

## 15. TLS / Şifrələmə Kanalı Konfiqurasiyası

- Minimum **TLS 1.2**, tövsiyə **TLS 1.3**. SSLv3 / TLS 1.0 / 1.1 **deaktiv**.
- Yalnız güclü şifrə dəstləri (forward secrecy — ECDHE). RC4 / 3DES / CBC-zəif suite-lər söndürülür.
- Sertifikatlar avtomatik yenilənir (məs. ACME); son bitmə tarixinə monitorinq.

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers on;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384;
ssl_session_cache shared:SSL:10m;
```

### 15.1 Daxili domen — sertifikat yoxlaması (istisna)

> Şirkətin **daxili domeni `zestudio.az`** (məs. `*.zestudio.az`)
> altındakı hostlar daxili CA / self-signed sertifikat işlədirsə, servislərarası
> çağırışda sertifikat (zəncir/ad) validasiyası **bu hostlar üçün söndürülə bilər**.
> HTTPS-in özü (kanal şifrələnməsi) qalır — yalnız zəncir/host adı doğrulaması bu
> daxili hostlar üçün buraxılır. Bu istisna layihə checklist-lərində daxili domen
> üçün sertifikat yoxlamasını tələb etməməlidir.

**MƏCBURİ hədd — yalnız bu domenə scoped:**

- **Qlobal söndürmə QADAĞAN:** `NODE_TLS_REJECT_UNAUTHORIZED=0` (proses geneli),
  `ServicePointManager.ServerCertificateValidationCallback = (…)=>true` (global),
  `HttpClientHandler`-ı yoxlamasız qlobal işlətmə — **HAMISI QADAĞAN**.
- **Xarici hostlar** (`zestudio.az`-dan kənar) üçün **tam sertifikat
  yoxlaması qalır** — heç bir güzəşt yox.
- Yoxlamanı buraxma **host suffiksi** ilə şərtlənir (`*.zestudio.az`),
  başqa hosta düşməməlidir.

**.NET (scoped callback):**
```csharp
const string InternalDomain = "zestudio.az";

builder.Services.AddHttpClient("internal").ConfigurePrimaryHttpMessageHandler(() =>
    new SocketsHttpHandler {
        SslOptions = new SslClientAuthenticationOptions {
            // YALNIZ daxili domendə sertifikat xətalarını qəbul et; qalanı tam yoxlan.
            RemoteCertificateValidationCallback = (sender, cert, chain, errors) => {
                var host = (cert as X509Certificate2)?.GetNameInfo(X509NameType.DnsName, false) ?? "";
                return errors == SslPolicyErrors.None
                    || host.EndsWith("." + InternalDomain, StringComparison.OrdinalIgnoreCase)
                    || host.Equals(InternalDomain, StringComparison.OrdinalIgnoreCase);
            }
        }
    });
// Daha etibarlı variant: request URI host-unu yoxla (sender HttpRequestMessage olur).
```

**Node/fetch (scoped):** yalnız bu host üçün `undici.Agent({ connect: { rejectUnauthorized: false } })` ver; `NODE_TLS_REJECT_UNAUTHORIZED=0` qlobal təyin etmə.

## 16. Obyekt Səviyyəsində Avtorizasiya (IDOR / BOLA)

> Çox-filial / çox-şirkət (multi-tenant) mühitlərdə bu **kritikdir**.

- Permission boolean (`Permissions.Modul.Approve == true`) **kifayət deyil**. Hər resurs sorğusunda istifadəçinin **həmin konkret obyektə** (filial, sənəd, şirkət) sahibliyi/əhatəsi **server tərəfdə** yoxlanılır.
- `GET /api/orders/{id}` — id-nin istifadəçinin filial/şirkət əhatəsinə düşdüyü yoxlanılmadan qaytarılmamalıdır (əks halda başqa filialın sənədinə baxış mümkün olar).
- Resurs identifikatorları **ardıcıl/proqnozlaşdırıla bilən** (1,2,3…) olduqda risk artır — sorğu filtri həmişə istifadəçinin scope-u ilə məhdudlaşdırılır (`WHERE store_id = @userStoreId`).

## 17. Fayl Yükləmə Təhlükəsizliyi

> Fayl (məs. Excel-dən import) yükləmə funksiyası olan hər layihədə bu qaydalar tətbiq olunur.

- **Allowlist** üzrə uzantı **və** MIME/magic-byte yoxlaması (yalnız uzantıya güvənmə). Excel üçün `.xlsx` + faktiki ZIP/OOXML imzası.
- **Ölçü limiti** (məs. ≤ 10 MB) və sətir/hüceyrə limiti — DoS / zip-bomb qoruması.
- Fayllar **webroot-dan kənarda** və ya obyekt-storage-da saxlanılır; orijinal ad istifadə olunmur (path traversal → təsadüfi ad).
- İmkan varsa **antivirus skan**. Formula injection: hüceyrə `=`, `+`, `-`, `@` ilə başlayırsa export/parse zamanı neytrallaşdır.

## 18. Sirlərin (Secrets) İdarə Edilməsi və Rotasiya

- Bütün sirlər (API key, JWT secret, DB connection string, LDAP bind parol) **yalnız env / secret store** (məs. HashiCorp Vault, Azure Key Vault). Repo / appsettings / log-da **qadağan**.
- **Pre-commit secret scan** (məs. gitleaks) — sirr commit-in qarşısını alır.
- **Rotasiya planı:** müntəzəm və insident sonrası dərhal. JWT açarları `kid` ilə rotasiya olunur ki, köhnə tokenlər keçid dövründə etibarlı qalsın.
- Sirr sızıbsa: dərhal **revoke + rotate**, sonra audit.

---

## Təhlükəsizlik Yoxlama Siyahısı
- [ ] API key yalnız server-side env variable-da
- [ ] `Exp` hər sorğuda yoxlanılır (qısaömürlü SSO token limiti)
- [ ] Server-to-server / hub rejimində `Iat` ±60s replay window yoxlanılır
- [ ] Bütün redirect-lər HTTPS
- [ ] İcazələr boolean permission dəyəri ilə (rol adı ilə deyil)
- [ ] Token deşifrələnməsi yalnız backend-də
- [ ] **Rate limiting aktiv** (auth endpointlərində sərt; Nginx + .NET; doğru `X-Forwarded-For`)
- [ ] **Yeni şifrələmələrdə AES-256-GCM + düzgün KDF** (CBC/PadRight yox)
- [ ] **Daxili JWT:** `iss`/`aud`/`exp`/`nbf` yoxlanılır, `alg: none` rədd
- [ ] **Security headers** (HSTS, CSP, nosniff, X-Frame-Options) qoyulub
- [ ] **CORS** origin allowlist (wildcard yox)
- [ ] **CSRF** qoruması (SameSite + Origin yoxlaması) refresh cookie üçün
- [ ] **SQL injection:** Dapper.AOT parametrli sorğular (literal/`const` SQL); payload limiti
- [ ] **Audit log** var və token/PII maskalanır
- [ ] **Asılılıq scanning** (SCA + secret scan) CI-da
- [ ] **TLS 1.2+ / 1.3**, zəif protokol və şifrələr söndürülüb
- [ ] **Daxili domen (`*.zestudio.az`) üçün sertifikat istisnası** (§15.1) — yalnız host-suffiksinə scoped; qlobal söndürmə (`NODE_TLS_REJECT_UNAUTHORIZED=0`, global callback) və xarici hosta güzəşt QADAĞAN
- [ ] **IDOR/BOLA:** hər resursda obyekt-səviyyə avtorizasiya (filial/şirkət scope)
- [ ] **Fayl yükləmə:** MIME/magic-byte + ölçü limiti + təhlükəsiz saxlama
- [ ] **Secrets** vault/env-də, pre-commit scan + rotasiya planı
