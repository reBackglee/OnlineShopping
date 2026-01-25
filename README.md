Online Shopping API
Bu proje, temel e-ticaret süreçlerini (kullanıcı yönetimi, ürün kataloğu, stok takibi ve sipariş yönetimi) yönetmek amacıyla geliştirilmiş, katmanlı mimariye sahip bir ASP.NET Core Web API uygulamasıdır.

🚀 Kullanılan Teknolojiler
Framework: .NET 8.0

Veritabanı: Microsoft SQL Server

ORM: Entity Framework Core (Code First yaklaşımı)

Kimlik Doğrulama: JWT (JSON Web Token)

Güvenlik: Microsoft ASP.NET Core Data Protection (Şifre koruması için)

Dokümantasyon: Swagger / OpenAPI

🏗️ Proje Mimarisi
Proje üç ana katmandan oluşmaktadır:

OnlineShopping.Data: Veritabanı modelleri, Context yapısı, Repository deseni ve Migration işlemlerini içerir.

OnlineShopping.Business: İş mantığının (Service-Manager yapısı), DTO'ların (Data Transfer Object) ve veri koruma sınıflarının bulunduğu katmandır.

OnlineShopping.WebApi: Controller sınıfları, Middleware'ler ve API konfigürasyonlarını içeren sunum katmanıdır.

🛠️ Öne Çıkan Özellikler
Gelişmiş Veri Güvenliği: Kullanıcı şifreleri veritabanında IDataProtection kullanılarak şifrelenmiş halde saklanır.

Bakım Modu (Maintenance Middleware): Uygulama genelinde bir "Bakım Modu" özelliği bulunur. Bu mod aktifken giriş ve ayar sayfaları hariç tüm istekler engellenir.

Zaman Kontrol Filtresi (TimeControlFilter): Belirli endpoint'lere sadece günün belirli saatlerinde erişim izni veren özel bir Action Filter mevcuttur.

İşlem Yönetimi (Unit of Work): Sipariş oluşturma gibi birden fazla tabloyu ilgilendiren işlemlerde veri bütünlüğünü korumak için Transaction yönetimi uygulanmıştır.

Soft Delete: Veriler veritabanından tamamen silinmek yerine IsDeleted bayrağı ile işaretlenir.

📋 API Uç Noktaları
🔐 Kimlik Doğrulama (Auth)
POST /api/auth/register: Yeni kullanıcı kaydı.

POST /api/auth/login: Giriş yaparak JWT token alma.

📦 Ürün Yönetimi (Products)
GET /api/products: Tüm ürünleri listeler.

POST /api/products: Yeni ürün ekler (Sadece Admin).

PUT /api/products/{id}: Ürün bilgilerini günceller (Sadece Admin).

PATCH /api/products/{id}/price: Ürün fiyatını günceller (Sadece Admin).

🛒 Sipariş Yönetimi (Orders)
POST /api/orders: Yeni sipariş oluşturur ve stok miktarını günceller.

GET /api/orders/{id}: Belirli bir siparişin detaylarını getirir.

DELETE /api/orders/{id}: Siparişi iptal eder ve stokları iade eder.

⚙️ Sistem Ayarları (Settings)
PATCH /api/settings: Bakım modunu açıp kapatır (Sadece Admin).

⚙️ Kurulum
OnlineShopping.WebApi/appsettings.json dosyasındaki ConnectionStrings bölümünü kendi SQL Server bilgilerinize göre güncelleyin.

Paket Yönetim Konsolu'nu (Package Manager Console) açın ve veritabanını oluşturmak için şu komutu çalıştırın:

Bash
Update-Database
Projeyi ayağa kaldırdıktan sonra https://localhost:7275/swagger adresinden API dokümantasyonuna erişebilirsiniz.
