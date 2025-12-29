Laravel'in "kendi" icat ettiği gizli bir mimarisi yok; Laravel, dünyadaki en popüler ve en düzgün MVC uygulayan framework'lerden biridir.

Sadece işlerimi kolaylaştıran "Route" (Rota) dediğim bir karşılama elemanı var. Mantığı şu şekilde kafanda oturtabilirsin:

### Projemde Bu Parçalar Nerede?

Şu an projede bu parçalar tam olarak şurada duruyor, ben de buraları kullanacağım:

**1. MODEL (Veritabanı ve Mantık)**

* **Görevi:** Veritabanı (SQL Server) ile konuşurum. "Bana şu müşteriyi getir", "Yeni siparişi kaydet" derim.
* **Dosya Yeri:** `📂 app/Models`
* **Örnek:** Buraya `User.php`, `Order.php` gibi dosyalarımı koyacağım.

**2. VIEW (Görüntü / Vitrin)**

* **Görevi:** Kullanıcının ekranda gördüğü HTML sayfasıdır.
* **Dosya Yeri:** `📂 resources/views`
* **Durum:** Az önce değiştirdiğim `welcome.blade.php` dosyası işte tam olarak benim View katmanımdı. ✅

**3. CONTROLLER (Beyin / Garson)**

* **Görevi:** Trafik polisimdir. Kullanıcıdan gelen isteği alırım, Model'e "bana veri ver" derim, o veriyi alıp View'a "bunu ekrana bas" diye gönderirim.
* **Dosya Yeri:** `📂 app/Http/Controllers`
* **Planım:** Giriş yap butonuna basılınca çalışacak kodları buraya yazacağım.

---

### Bir Restoran Örneğiyle Özetleyeyim 🍽️

Laravel'de süreci şöyle işletirim:

1. **Müşteri (Kullanıcı):** Restorana girer ve "Menüyü görmek istiyorum" der (Tarayıcıya adresi yazar).
2. **Karşılayıcı (Route):** "Hoş geldiniz, sizinle Garson Ahmet (HomeController) ilgilenecek" derim.
3. **Garson (Controller):** Siparişi alırım, Mutfağa (Model) gidip "Bana günün menüsünü (Verileri) ver" derim.
4. **Mutfak (Model):** Buzdolabından (SQL Server) malzemeleri çıkarır, hazırlar ve garsona veririm.
5. **Sunum (View):** Yemeği alırım, şık bir tabağa (HTML/CSS) koyar ve müşterinin önüne koyarım.
