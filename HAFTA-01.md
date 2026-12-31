# NordicStock AI | 1. hafta

**Hedef** — Tek bir .NET 10 API içinde modüler yapıyı kurmak, PostgreSQL bağlantısını doğrulamak ve bağlantı durumunu React ekranında göstermek.

Bir işi tamamlayınca satırındaki `[ ]` işaretini `[x]` yap. Komutları aksi belirtilmedikçe solution klasöründe çalıştır.

## 1. gün — Proje iskeleti (3–4 saat)

- [x] Visual Studio'da boş `NordicStockAI.slnx` solution dosyasını oluştur.
- [x] Docker Desktop'ı kur.
- [x] DBeaver'ı kur.
- [x] `dotnet --list-sdks`, `node -v`, `npm -v` ve `git --version` ile .NET 10 SDK, Node.js, npm ve Git kurulumlarını kontrol et.
- [ ] Docker Desktop'ı başlat. `docker info` ve `docker compose version` komutlarını doğrula.
- [ ] Git deposunu başlat. `.gitignore` ile .vs, bin, obj, node_modules ve .env dosyalarını dışarıda bırak.
- [ ] Diskte `src/Modules`, `src/Shared`, `tests` ve `client` klasörlerini oluştur.
- [ ] `src/NordicStock.Api` altında .NET 10 Web API projesini oluştur ve solution'a ekle.
- [ ] `tests` altında `NordicStock.UnitTests` ve `NordicStock.IntegrationTests` xUnit projelerini oluştur ve solution'a ekle.
- [ ] `.editorconfig` ve `README.md` dosyalarını oluştur.
- [ ] `dotnet build` ve `dotnet test` çalıştır. API'yi başlatıp dinlediği adresi kontrol et.
- [ ] `git status` ile dosyaları gözden geçir ve ilk commit'i oluştur.

## 2. gün — Modüller ve bağımlılıklar (4–5 saat)

- [ ] İlk örnek modül için `src/Modules/Catalog/NordicStock.Catalog` Class Library projesini oluştur.
- [ ] API'den Catalog'a proje referansı ekle. Catalog'un API'ye bağımlı olmadığını kontrol et.
- [ ] `AddCatalogModule` ile servisleri kaydet ve `MapCatalogEndpoints` ile örnek endpoint'i bağla.
- [ ] API'yi çalıştır. `GET /api/catalog/status` isteğinin 200 döndürdüğünü doğrula.
- [ ] README'ye modül sınırlarını ve Shared klasörüne hangi kodların gireceğini yaz.

## 3. gün — PostgreSQL ve EF Core (4–5 saat)

- [ ] Docker Compose dosyasına PostgreSQL servisini ve kalıcı veri birimini ekle.
- [ ] Yerel parolayı Git dışında tut. `.env.example` içine örnek değerler yaz.
- [ ] `docker compose up -d` ile PostgreSQL'i başlat. `docker compose ps` ile durumunu kontrol et.
- [ ] DBeaver'da PostgreSQL bağlantısı oluştur ve `SELECT 1;` çalıştır.
- [ ] EF Core ve Npgsql paketlerini ekle. `CatalogDbContext` için `catalog` şemasını yapılandır.
- [ ] İlk migration'ı oluşturup uygula. DBeaver'da migration geçmişini kontrol et.
- [ ] Veritabanı bağlantısını sınayan `GET /health` endpoint'ini ekle. PostgreSQL açıkken 200, durduğunda 503 döndüğünü doğrula ve servisi yeniden başlat.

## 4. gün — Hata yönetimi ve API dokümantasyonu (4 saat)

- [ ] Merkezi hata yönetimini ve Problem Details yanıtlarını yapılandır.
- [ ] Serilog ile HTTP isteklerini kaydet. Loglarda parola ve bağlantı bilgisi olmadığını kontrol et.
- [ ] Geliştirme ortamında OpenAPI belgesini açıp Catalog endpoint'ini kontrol et.
- [ ] Kontrollü bir hata üret. İstemciye teknik hata ayrıntılarının sızmadığını ve hatanın loglandığını doğrula.

## 5. gün — React, TypeScript ve Material UI (4–5 saat)

- [ ] `client/nordicstock-web` altında Vite ile React + TypeScript projesini oluştur.
- [ ] Material UI, Emotion ve MUI Icons paketlerini ekle.
- [ ] Tema, CssBaseline, AppBar, Drawer ve ana içerik alanını doğrudan kodla.
- [ ] React Router ile Dashboard, Products ve Warehouses sayfalarını bağla. Şimdilik boş sayfalar yeterli.
- [ ] Mobil ve masaüstü genişliklerinde menüyü dene. Frontend klasöründe `npm run build` çalıştır.

## 6. gün — Frontend bağlantısı ve CI (3 saat)

- [ ] Vite geliştirme proxy'sini API'ye yönlendir.
- [ ] Dashboard'da TanStack Query ile `/health` sonucunu göster. Yükleniyor, bağlantı başarılı ve erişilemiyor durumlarını dene.
- [ ] API için ilk entegrasyon testini yaz. `GET /api/catalog/status` yanıtını doğrula.
- [ ] GitHub deposunu bağla ve GitHub Actions iş akışına backend build, test ve frontend build adımlarını ekle.
- [ ] Değişiklikleri gönder ve GitHub Actions çalışmasının başarılı olduğunu kontrol et.

## 7. gün — Hafta sonu kontrolü (2 saat)

- [ ] README'ye PostgreSQL, API ve frontend başlatma komutlarını ve gerekli ortam değişkenlerini ekle.
- [ ] Servisleri durdurup README adımlarıyla yeniden başlat. Dashboard'da veritabanı bağlantısını doğrula.
- [ ] `dotnet test` ve frontend klasöründe `npm run build` komutlarını tekrar çalıştır.
- [ ] Geçici kodları temizle, Git değişikliklerini kontrol et ve haftanın son commit'ini oluştur.
- [ ] Açık kalan işleri aşağıya yaz. İkinci haftanın konusu kimlik doğrulama ve yetkilendirme.

## Notlar ve açık işler

_Hafta boyunca karşılaştığımız sorunları ve aldığımız kararları buraya ekleyelim._
