# Faz 1: Kullanıcılar ve Ekranlar (Yusuf)

## Araştırma

### 1. Proje tanımı nedir? Ekipler neden koda başlamadan önce bunu yazar?
Proje tanımı, yapacağımız sitenin ne işe yarayacağını, kimlerin kullanacağını ve ilk aşamada hangi özelliklerin olup hangilerinin olmayacağını baştan yazdığımız kısa bir özet belgesidir.

Ekipler koda geçmeden önce bunu yazar çünkü herkesin kafasında aynı proje oluşsun istenir. Ne yapılacağı baştan netleşmezse işin ortasında gereksiz özellikler eklenir, iş uzar ve ekip arkadaşları birbiriyle çakışan şeyler kodlar. Kısacası yol haritasını netleştirmek ve vakit kaybetmemek için yazılır.

### 2. Kullanıcı hikayesi nedir? İyi bir kullanıcı hikayesi nasıl yazılır?
Kullanıcı hikayesi, sitedeki bir özelliği teknik detaylara girmeden, doğrudan siteyi kullanacak kişinin gözünden anlatan kısa cümledir. "Şu tablo eklenecek, bu buton konacak" demek yerine kullanıcının ne yapmak istediğini ve bunun ona ne fayda sağlayacağını yazarız.

İyi bir kullanıcı hikayesi genelde "Bir [rol] olarak, [ne yapmak istiyorum], çünkü [neden / faydası ne]" kalıbıyla yazılır. Tek bir işe odaklanmalı, net olmalı ve okuyan herkes ne istendiğini kolayca anlayabilmelidir.

Kötü örnek:
Sitede kategori ve fiyat kutularının olduğu bir filtreleme alanı yapılacak. (Kimin ne işine yarayacağı belli değil, sadece ekranı tarif ediyor.)

İyi örnek:
Bir alıcı olarak, ilanları oyuna ve fiyata göre filtrelemek istiyorum, çünkü bütçeme uygun ilanı tek tek aramadan hızlıca bulmak istiyorum.

### 3. Wireframe nedir? Hangi araçlarla çizilir?
Wireframe, bir web sayfasının renklerine, yazı tiplerine veya süslü tasarımına girmeden sadece hangi kutunun, menünün ve butonun nerede duracağını gösteren kaba taslak çizimdir. Sayfa düzenini ve sayfalar arası geçişleri önceden görmek için çizilir.

Figma, Excalidraw, Balsamiq, Draw.io gibi araçlarla çizilebilir. İlk aşamada en hızlısı kağıt kalemle çizip fotoğrafını çekmektir.

### 4. itemsatis.com ve hesap.com.tr incelemesi

**Ana sayfa:**
En üstte logo, arama çubuğu, kategori menüsü, ilan ekle butonu ve giriş/kayıt butonları var. Orta kısımda kampanya görselleri ve popüler oyunların (Valorant, LoL, Steam vb.) kısayolları duruyor. Aşağı indikçe vitrin ilanları ve son eklenen ilanlar kartlar halinde sıralanıyor.

**İlan listesi:**
Sol tarafta oyun kategorisi, fiyat aralığı ve teslimat şekli gibi filtreler bulunuyor. Sağ tarafta ise ilan kartları alt alta/yan yana diziliyor. Her kartta ilanın görseli, başlığı, fiyatı ve satıcının adı ile puanı görünüyor. Üstte de fiyata veya tarihe göre sıralama seçeneği var.

**İlan detayı:**
Üstte ve solda ilanın görseli, başlığı, hangi kategoriye ait olduğu ve satıcının yazdığı açıklama yer alıyor. Sağ tarafta ürünün fiyatı, "Satın Al" butonu ve satıcının profil özeti (kaç satış yaptığı, puanı vb.) bulunuyor. Alt kısımda ise daha önce alışveriş yapanların yorumları görünüyor.

**Satıcı mağaza sayfası:**
En üstte satıcının profil fotoğrafı, mağaza adı, siteye ne zaman katıldığı, toplam satış sayısı ve ortalama puanı yer alıyor. Alt tarafta ise satıcının şu an yayında olan tüm ilanları ve alıcıların bıraktığı değerlendirmeler sekmeler halinde listeleniyor.

**İncelediğim sayfalar (hesap.com.tr ekran görüntüleri):**

![hesap.com.tr ana sayfa](gorseller/hesap-ana-sayfa.png)
![hesap.com.tr ilan listesi](gorseller/hesap-ilan-listesi.png)
![hesap.com.tr ilan detayı](gorseller/hesap-ilan-detayi.png)

**v1 için gerekli olanlar / olmayanlar:**
İlk sürümde kayıt olma ve giriş yapma, kategori ve fiyata göre ilan arama, yeni ilan ekleme/düzenleme, ilan detayını görme, sahte bakiye yükleyip bu bakiyeyle satın alma/sipariş takibi yapma ve adminin ilanları kontrol edebilmesi yeterli.
Gerçek kredi kartı veya banka ödeme sistemi, ana sayfa kampanya banner'ları ve ücretli ilan öne çıkarma (vitrin/doping), otomatik kod gönderme sistemleri, anlık canlı sohbet ve mobil uygulama ise ilk sürüm için gerekli değil.

## Proje ne
Oyuncuların oyun hesaplarını, oyun içi eşyalarını ve e-pin kodlarını alıp satabileceği web tabanlı bir ilan ve alışveriş sitesi yapıyoruz. Alıcılar istedikleri oyunu ve bütçelerine uygun ilanları filtreleyip hesaplarındaki sahte bakiyeyle sipariş verebilecek, satıcılar ise kendi ilanlarını ekleyip satışlarını takip edebilecek. Admin de kurallara uymayan ilanları veya kullanıcıları kontrol edecek. İlk sürümde gerçek ödeme sistemleri yerine sahte bakiye kullanarak temel ilan verme ve sipariş akışının sorunsuz çalışmasını hedefliyoruz.

## Kim kullanacak

### Alıcı
- Bir alıcı olarak, hesabıma sahte bakiye yüklemek ve güncel bakiyemi görmek istiyorum, çünkü gerçek kart bilgisi girmeden ilan satın alabilmek istiyorum.
- Bir alıcı olarak, ilanları oyun kategorisine ve fiyat aralığına göre filtrelemek istiyorum, çünkü aradığım hesabı veya kodu bütçeme göre hızlıca bulmak istiyorum.
- Bir alıcı olarak, ilan detayında satıcının puanını ve önceki yorumlarını görmek istiyorum, çünkü alışveriş yapmadan önce satıcıya güvenip güvenemeyeceğimi anlamak istiyorum.
- Bir alıcı olarak, beğendiğim ilanı bakiyemle satın alıp sipariş durumunu takip etmek istiyorum, çünkü ürünün bana teslim edilip edilmediğini görmek istiyorum.

### Satıcı
- Bir satıcı olarak, başlık, açıklama, kategori, fiyat ve görsel ekleyerek ilan açmak istiyorum, çünkü elimdeki hesabı veya kodu alıcılara satmak istiyorum.
- Bir satıcı olarak, açtığım ilanların fiyatını değiştirmek veya satılan ilanı yayından kaldırmak istiyorum, çünkü ilanlarımı güncel tutmak istiyorum.
- Bir satıcı olarak, bana gelen siparişleri görüp teslim ettiğimi işaretlemek istiyorum, çünkü siparişi tamamlayıp satış bakiyemi almak istiyorum.

### Admin
- Bir admin olarak, yeni eklenen veya şikayet edilen ilanları inceleyip yayından kaldırmak istiyorum, çünkü sitede sahte veya kurallara aykırı ilan kalmasını istemiyorum.
- Bir admin olarak, dolandırıcılık yapan veya kuralları bozan kullanıcıları engellemek istiyorum, çünkü siteyi kullanan diğer kişileri korumak istiyorum.
- Bir admin olarak, oyun kategorilerini ekleyip düzenlemek istiyorum, çünkü ilanların doğru başlıklar altında toplanmasını istiyorum.

## Ekranlar

Not: Tablodaki "Ziyaretçi" rolü, siteye henüz giriş yapmamış kişiyi ifade eder.

| Ekran | Rol | Ekranda neler var | Buradan nereye gidilir |
|---|---|---|---|
| Ana Sayfa | Ziyaretçi, Alıcı, Satıcı | Üst menü (arama çubuğu, bakiye bilgisi, giriş/kayıt, ilan ekle), oyun kategorileri ve son eklenen ilan kartları | İlan Listesi, İlan Detayı, Giriş / Kayıt Ol, İlan Ekle / Düzenle, Bakiye / Cüzdan, Siparişlerim |
| Giriş / Kayıt Ol | Ziyaretçi | Kullanıcı adı, e-posta ve şifre kutuları, giriş yap ve kayıt ol butonları | Ana Sayfa |
| İlan Listesi | Ziyaretçi, Alıcı, Satıcı | Sol tarafta kategori ve fiyat filtreleri, üstte sıralama, ortada ilan kartları | İlan Detayı, Satıcı Mağazası, Ana Sayfa |
| İlan Detayı | Ziyaretçi, Alıcı, Satıcı | İlan görseli, başlık, açıklama, fiyat, bakiyeyle Satın Al butonu, satıcı bilgi kutusu ve yorumlar | Siparişlerim, Bakiye / Cüzdan, Satıcı Mağazası, İlan Listesi |
| Satıcı Mağazası | Ziyaretçi, Alıcı, Satıcı | Satıcı profili, satış sayısı, puanı, satıcının aktif ilanları ve aldığı yorumlar | İlan Detayı, İlan Ekle / Düzenle |
| İlan Ekle / Düzenle | Satıcı | Kategori seçimi, başlık, açıklama, fiyat ve görsel yükleme formu | Satıcı Mağazası, İlan Detayı |
| Bakiye / Cüzdan | Alıcı, Satıcı | Mevcut sahte bakiye tutarı, bakiye yükleme kutusu/butonları ve geçmiş bakiye hareketleri | Ana Sayfa, İlan Listesi, Siparişlerim |
| Siparişlerim | Alıcı, Satıcı | Alınan ve satılan siparişlerin listesi, sipariş durumu, teslimat onay ve yorum butonu | İlan Detayı, Satıcı Mağazası, Bakiye / Cüzdan |
| Admin Paneli | Admin | İlan listesi (yayından kaldırma), kullanıcı listesi (engelleme) ve kategori ekleme alanı | İlan Detayı, Satıcı Mağazası, Ana Sayfa |

## Wireframe

### Ana sayfa
![Ana sayfa](gorseller/ana-sayfa.png)

### İlan detayı
![İlan detayı](gorseller/ilan-detayi.png)

### İlan listesi
![İlan listesi](gorseller/ilan-listesi.png)

## v1'de olmayacaklar
- Gerçek kredi kartı veya sanal POS ile ödeme alma (v1'de ödemeler sistem içindeki sahte bakiye ile yapılacak)
- Ana sayfada kampanya banner'ı, reklam alanı ve ücretli vitrin/doping sistemi (v1 ana sayfasında sadece arama, kategoriler ve son eklenen ilanlar yer alacak)
- Dış sitelerden otomatik e-pin kodu çekip teslim etme
- Sayfa yenilemeden çalışan anlık mesajlaşma kutusu
- Fatura kesme ve detaylı komisyon hesaplama ekranları
- Mobil uygulama (sadece web sitesi olacak)

## Hâlâ anlamadıklarım
- Alıcı bakiyeyle satın al dediğinde para satıcının bakiyesine hemen mi geçecek yoksa alıcı teslim aldım onayını verdikten sonra mı geçecek?
- Yeni kayıt olan kullanıcılara başlangıçta otomatik sahte bakiye tanımlanacak mı yoksa Bakiye / Cüzdan ekranından kendileri mi yükleyecek?
- Satıcı yeni ilan eklediğinde ilan hemen ana sayfada görünecek mi yoksa önce adminin onaylaması mı gerekecek?
- Aynı hesapla hem ilan verip hem alışveriş yapabilecek miyiz yoksa kayıt olurken alıcı/satıcı diye seçmemiz mi gerekecek?