# 💼 Ticari Otomasyon Projesi

![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.7.2-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-WinForms-239120)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-CC2927?logo=microsoftsqlserver&logoColor=white)
![DevExpress](https://img.shields.io/badge/DevExpress-22.1-FF7200)

İşletmelerin ürün, stok, müşteri, firma, personel, fatura ve gider kayıtlarını tek uygulamadan yönetmesini sağlayan Windows masaüstü programı.

> Bu projeyi Murat Yücedağ'ın Udemy'de bulunan C# ile DevExpress'de SQL Tabanlı Ticari Otomasyon kursunu takip ederek geliştirdim.

## 📑 İçindekiler

- [Özellikler](#-özellikler)
- [Teknolojiler](#-teknolojiler)
- [Proje Yapısı](#-proje-yapısı)
- [Kurulum](#-kurulum)
- [Ekran Görüntüleri](#-ekran-görüntüleri)
- [Yol Haritası](#-yol-haritası)
- [Geliştirici](#-geliştirici)

## ✨ Özellikler

| Modül | Açıklama |
|---|---|
| Ana Sayfa | Azalan stoklar, ajanda, son 5 müşteri hareketi, döviz kurları (TCMB) |
| Ürünler ve Stoklar | Ürün kayıtları, stok grafiği, ürün bazında stok detayı |
| Müşteri, Firma, Personel | Kayıt ekleme, listeleme, güncelleme ve silme |
| Rehber ve Mail | Müşteri ve firma iletişim bilgileri, e-posta gönderme |
| Faturalar | Fatura bilgisi ve fatura detayı yönetimi |
| Kasa ve Hareketler | Müşteri ve firma hareketleri, toplam tutar, ödemeler, özet sayılar |
| Giderler ve Bankalar | Aylık gider ve banka hesabı kayıtları |
| Notlar | Ajanda notları |
| Ayarlar | Kullanıcı adı ve şifre yönetimi |

## 🛠 Teknolojiler

| Katman | Kullanılan |
|---|---|
| Dil | C# |
| Arayüz | Windows Forms, DevExpress 22.1 |
| Veri erişimi | ADO.NET |
| Veritabanı | SQL Server (stored procedure kullanımı) |

## 📁 Proje Yapısı

```
├── Ticari_Otomasyon.sln
└── Ticari_Otomasyon/
    ├── Frm*.cs              Ekranlar (formlar)
    ├── baglantiSinifi.cs    Veritabanı bağlantısı
    ├── Program.cs           Giriş noktası
    └── Properties/          Proje ayarları
```

## 🚀 Kurulum

**Gereksinimler:** Visual Studio 2022, .NET Framework 4.7.2, SQL Server (Express yeterli), DevExpress 22.1

1. Depoyu indirin veya klonlayın.
2. SQL Server'da `DboTicariOtomasyon` veritabanını, tabloları ve stored procedure'leri oluşturun.
3. `baglantiSinifi.cs` içindeki bağlantı cümlesini kendi sunucunuza göre düzenleyin.
4. Giriş yapabilmek için `TBL_ADMIN` tablosuna bir kullanıcı ekleyin.
5. `Ticari_Otomasyon.sln` dosyasını açın, NuGet paketlerini geri yükleyin ve çalıştırın.

Mail gönderimi için `FrmMail.cs` içine kendi e-posta adresinizi ve uygulama şifrenizi yazın.

> ℹ️ Depoda veritabanı script'i ve örnek veri yoktur.

## 🖼 Ekran Görüntüleri

| Ana Sayfa | Ürünler | Kasa |
|---|---|---|
| ![Ana Sayfa](screenshots/anasayfa.png) | ![Ürünler](screenshots/urunler.png) | ![Kasa](screenshots/kasa.png) |

## 🗺 Yol Haritası

- [ ] Veritabanı script'ini eklemek
- [ ] Şifreleri hash'leyerek saklamak
- [ ] Bağlantı ve mail ayarlarını yapılandırma dosyasına taşımak

## 👤 Geliştirici

[@eeyuparslan](https://github.com/eeyuparslan)
