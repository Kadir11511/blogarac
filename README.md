# Otonom Araç Kiralama Platformu (Web)

ASP.NET MVC ile geliştirilmiş araç kiralama ve blog web sitesi. Kullanıcılar araç modellerini inceleyebiliyor, blog yazılarını okuyup yorum yapabiliyor ve iletişim formu gönderebiliyor. Yönetici paneli üzerinden içerikler yönetiliyor.

## Özellikler

- Araç modelleri listesi ve detay sayfaları
- Blog yazıları ve yorum sistemi
- Form tabanlı kimlik doğrulama ile giriş ve yönetici paneli
- İletişim ve hakkımızda sayfaları
- Unsplash API ile araç görsellerinin çekilmesi
- Entity Framework (Code First, Migrations) ile SQL Server veritabanı

## Kullanılan teknolojiler

C#, ASP.NET MVC 5 (.NET Framework 4.6.2), Entity Framework, SQL Server, HTML/CSS, Bootstrap, jQuery

## Çalıştırma

1. Projeyi Visual Studio ile açın (`triptravelnew.csproj`). NuGet paketleri ilk derlemede geri yüklenir.
2. `Web.config` içindeki `Context` bağlantı dizesini kendi SQL Server sunucunuza göre düzenleyin.
3. Veritabanını `db/TravelDb.bak` yedeğinden geri yükleyin ya da Package Manager Console'da `Update-Database` çalıştırın.
4. Unsplash görselleri için `Web.config` içindeki `UnsplashAccessKey` alanına kendi Unsplash erişim anahtarınızı yazın.
5. Projeyi IIS Express ile çalıştırın.
