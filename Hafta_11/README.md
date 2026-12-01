
## 1. Clickjacking

**Nedir:** Hedef sayfa, saldırganın sayfasındaki görünmez/yarı saydam bir `<iframe>` içine gömülür. Kullanıcı kendi gördüğü sahte bir öğeye tıkladığını sanırken, üstteki gerçek sayfadaki butona tıklar. Yani "tıklama çalma".

**Adım adım:**

1. Harici bir test sayfası (`clickjacking_test.html`) oluşturdum.
2. İçine hedefi gömen bir iframe ekledim:
   ```html
   <iframe src="http://172.16.107.45:9005/clickjacking/"></iframe>
   ```
3. CSS ile iframe'i yarı saydam yaptım (`opacity: 0.40`). Gerçek saldırıda bu değeri 0'a yakın tutup kurbanın çerçeveyi görmesini engellerdim.
4. Sayfayı tarayıcıda açtım. Hedefin harici bir sayfanın iframe'i içinde sorunsuz yüklenmesi, çerçeveleme koruması olmadığını kanıtladı.

**Çözüm:** Sunucu yanıtına `X-Frame-Options: DENY` (veya `SAMEORIGIN`) ya da `Content-Security-Policy: frame-ancestors 'self'` eklenmeli.

## 2. CSRF (Cross-Site Request Forgery)

**Nedir:** Kurbanın oturumu açıkken, saldırgan onu kandırarak hedef siteye kurbanın adına istek göndertir. Site, isteğin gerçekten kullanıcının niyetiyle gelip gelmediğini doğrulamadığı için kabul eder.

**Adım adım:**

1. Hedefin dışında bir sayfa (`csrf_test.html`) hazırladım.
2. İçine hedefe POST atan bir form ekledim:
   ```html
   <form action="http://172.16.107.45:9005/csrf/" method="POST">
       <input type="hidden" name="test" value="harici_istek">
       <button type="submit">Laboratuvar isteğini gönder</button>
   </form>
   ```
3. Sayfayı açıp butona tıkladım.
4. Sunucu **"CSRF korumasız POST alındı"** yanıtını döndü. Farklı kaynaktan gönderdiğim POST'un token kontrolü olmadan kabul edilmesi zafiyeti kanıtladı.

**Çözüm:** Her forma sunucu tarafından üretilen tekil CSRF token eklenip istek işlenmeden doğrulanmalı. Çerezlerde `SameSite=Strict/Lax` kullanılmalı.

## 3. IDOR (Insecure Direct Object Reference)

**Nedir:** Uygulama, kayıtlara URL'deki bir `id` parametresiyle doğrudan erişim verirken "bu kullanıcı bu kayda bakabilir mi?" yetki kontrolünü yapmıyor. Parametreyi değiştiren herkes başkasının verisine ulaşabiliyor.

**Adım adım:**

1. Adres çubuğuna hedef endpoint'i parametreyle girdim:
   ```
   http://172.16.107.45:9005/idor/?user_id=2
   ```
2. Sunucu o id'ye ait kullanıcının bilgilerini döndürdü: **"Kullanıcı: admin, Email: ***"**.
3. `user_id` değerini değiştirerek (1, 2, 3 ...) bana ait olmayan hesapların, bu örnekte **admin** hesabının bilgilerine eriştim. Yetki kontrolü olmaması IDOR'u kanıtladı.

**Çözüm:** Her istekte oturum sahibinin istenen kayda erişim hakkı sunucuda doğrulanmalı. Tahmin edilebilir sıralı id yerine rastgele/UUID tanımlayıcılar tercih edilmeli.

## 4. Reflected XSS (Cross-Site Scripting)

**Nedir:** Kullanıcıdan gelen veri (ör. URL parametresi) sayfaya hiçbir temizleme/kaçış yapılmadan basılır. Saldırgan bu alana JavaScript enjekte ederek kurbanın tarayıcısında kod çalıştırabilir (çerez çalma, oturum ele geçirme vb.).

**Adım adım:**

1. XSS endpoint'ine bir parametre girdim:
   ```
   http://172.16.107.45:9005/xss/?comment=Merhaba
   ```
2. Sayfa, `comment` parametresinin değerini **"Yorum: Merhaba"** şeklinde doğrudan ekrana bastı. Girdinin olduğu gibi yansıması, zararlı payload'ın da çalışacağını gösterdi.
3. Zafiyeti doğrulamak için parametreye bir script payload'ı verdim (örn. `?comment=<script>alert(1)</script>`). Payload'ın kaçışsız yansıması Reflected XSS'i kanıtladı.

## 5. SQL Injection

**Nedir:** Kullanıcı girdisi SQL sorgusuna doğrudan eklendiğinde, saldırgan sorgunun mantığını değiştirip veritabanından yetkisiz veri çekebilir veya kimlik doğrulamayı atlayabilir.

**Adım adım:**

1. Giriş/sorgu alanına bir SQL injection payload'ı girdim (ör. `' OR '1'='1` veya `UNION SELECT ...` türevi).
2. Uygulama sorguyu olduğu gibi çalıştırıp veritabanı satırını döndürdü.
3. Dönen sonuçta kullanıcıya ait hassas alanlar açığa çıktı: parolanın **hash** değeri (`pbkdf2_sha256$...`), kullanıcı adı ve e-posta adresi. Veritabanı kaydının doğrudan dönmesi SQL Injection'ı kanıtladı.

## 6. Session Fixation

**Nedir:** Saldırgan, kurbanın oturum (session) ID'sini giriş öncesinden belirler/bilir. Kurban bu ID ile giriş yaptıktan sonra uygulama aynı ID'yi kullanmaya devam ederse, saldırgan aynı ID ile kurbanın oturumunu ele geçirir.

**Adım adım:**

1. Giriş öncesi mevcut bir oturum ID'si ile `sessions` endpoint'ine gittim.
2. Aynı oturum ID'sini koruyarak giriş yaptım.
3. Uygulama **"Giriş başarılı, session fixation açık"** yanıtını döndü. Giriş sonrası oturum ID'sinin değişmemesi zafiyeti kanıtladı.

Oturumun ele geçirilebildiğini doğruladıktan sonra, zayıf korunan yönetim paneli üzerinden ayrıcalıklı işlemlerin de yapılabildiğini gösterdim:

4. Django yönetim paneline girdim:
   ```
   http://172.16.107.45:9005/admin/
   ```
5. **admin** olarak oturum açtım ve "Site administration" panelini görüntüledim.
6. **Authentication and Authorization → Users → Add user** yolundan yeni bir kullanıcı (`zsenatasolar`) oluşturdum.
7. Kullanıcı listesinde yeni hesabın eklendiğini ve tüm kullanıcıların e-postalarının listelendiğini gördüm. Yetkisiz yönetimsel işlem yapabilmem, erişim kontrolünün de eksik olduğunu gösterdi.


