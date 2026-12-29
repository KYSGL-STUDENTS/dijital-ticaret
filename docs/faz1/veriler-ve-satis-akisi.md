\# Faz 1 - Veriler ve Satış Akışı



\## 1. Araştırma



\### Veritabanı nedir? Tablo, satır ve sütun ne demek?



Veritabanı, bir web sitesindeki bilgilerin düzenli şekilde saklandığı yerdir.



Tablo, benzer bilgilerin bir arada tutulduğu bölümdür.

Satır, tablodaki bir kaydı temsil eder.

Sütun ise kaydın özelliklerini gösterir.



Örneğin kullanıcılar tablosunda kullanıcı adı, e-posta ve bakiye bilgileri bulunabilir. Her satır farklı bir kullanıcıyı temsil eder.



\### Tablolar arasındaki ilişki ne demek?



Tablolar arasındaki ilişki, farklı bilgilerin birbirine bağlanmasıdır.



Bire çok ilişkiye örnek olarak bir satıcının birden fazla ilanının olması verilebilir. Her ilan yalnızca bir satıcıya bağlıdır.



\### Emanet (escrow) sistemi nedir?



Emanet sistemi, alıcının ödediği paranın ürün teslim edilene ve alıcı onay verene kadar bekletilmesidir.



İtem ve hesap satış siteleri bu sistemi alıcı ve satıcıyı korumak için kullanır. Böylece ürün teslim edilmeden para doğrudan satıcıya aktarılmaz.



\### İtemSatış ve Hesap.com.tr satış süreci



Alıcı, satın almak istediği ilanı seçer ve sipariş oluşturur. Ödeme güvenli sistemde bekletilir. Satıcı siparişi görür ve ürünü alıcıya teslim eder.



Alıcı ürünü kontrol eder ve teslimatı onaylar.Alıcı Onaylamaz ise 24 saat içinde kendiliğinden onaylanır.Onaydan sonra ödeme satıcının bakiyesine aktarılır.



Bir sorun yaşanırsa satıcı onay vermişse alıcı reddeder ise alıcı ve satıcıdan kanıtlardan istenir ve sipariş incelemeye alınır. Ürün teslim edilmezse veya hatalıysa iade işlemi uygulanabilir.



\## 2. Tutulacak veriler



\### Kullanıcılar

Alanlar: Kullanıcı ID, kullanıcı adı, e-posta,şifre özeti ve bakiye.

Neden gerekli: Kullanıcıları ve bakiyelerini takip etmek için.



\### İlanlar

Alanlar: İlan ID, satıcı ID, başlık, açıklama, fiyat, kategori ve ilan durumu.

Neden gerekli: Satışa sunulan ürünleri saklamak için.



\### Siparişler

Alanlar: Sipariş ID, alıcı ID, satıcı ID, ilan ID, fiyat, sipariş durumu ve tarih.

Neden gerekli: Alışveriş işlemlerini takip etmek için.



\### Bakiye hareketleri

Alanlar: İşlem ID, kullanıcı ID, sipariş ID, işlem türü, tutar ve tarih.

Neden gerekli: Para hareketlerini takip etmek için.



\### Mesajlar

Alanlar: Mesaj ID, gönderen ID, alıcı ID, sipariş ID, mesaj içeriği ve tarih.

Neden gerekli: Alıcı ve satıcının iletişim kurmasını sağlamak için.



\## 3. Veriler arasındaki ilişkiler



\- Bir kullanıcının birden fazla ilanı olabilir.

\- Her ilan bir satıcıya bağlıdır.

\- Bir kullanıcının birden fazla siparişi olabilir.

\- Her sipariş bir alıcıya ve bir satıcıya bağlıdır.

\- Her sipariş bir ilana bağlıdır.

\- Bir kullanıcının birden fazla bakiye hareketi olabilir.

\- Bir siparişin birden fazla bakiye hareketi olabilir.

\- Bir siparişin birden fazla mesajı olabilir.



\## 4. Satış akışı



Örnek olarak 500 TL değerinde bir oyun hesabının satıldığını düşünelim.



1\. Satıcı ilan oluşturur. Sipariş henüz yoktur.

2\. Alıcı ilanı satın alır. Sipariş durumu ödeme alındı olur ve satıcının sattığım ilanlar kısmına ve sms olarak bildirim düşer.

3\. Satıcı siparişi görür. Sipariş durumu teslimat bekleniyor olur.

4\. Satıcı ürünü teslim eder ve onay verir. Sipariş durumu alıcı onayı bekleniyor olur. Para hâlâ sitededir.

5\. Alıcı ürünü kontrol edip onaylar. Sipariş durumu tamamlandı olur.Sitenin kategoriye göre özel komisyonu otomatik olarak kesilir.Satıcının ilanda site komisyonunda sonra gördüğü fiyat düşer satıcının bakiyesine sattığı kategoriye göre blokeli veya blokesiz olarak aktarılır.



\## 5. Sorun durumları



\### Satıcı ürünü teslim etmezse



Satıcıya 24 saat teslimat süresi verilir. Süre içerisinde teslimat yapılmazsa sipariş iptal edilir ve alıcının parası kendi bakiyesine iade edilir.



\### Alıcı onay vermezse



Alıcıya 24 saat kontrol süresi verilir. Verilen sürenin sonunda cevap gelmezse satıcının sattığı kategoriye göre blokeli blokesiz olarak yönetici incelemesinden sonra aktarılır.



\### Ürün hatalı veya eksikse



Alıcı sorun bildirir. Para emanette beklemeye devam eder. İnceleme sonucunda iade veya ödeme kararı verilir.



\## 6. v1'de olmayacaklar



\- Gerçek para ile ödeme.

\- Kredi kartı ve banka entegrasyonu.

\- Mobil uygulama.

\- Kupon ve indirim sistemi.

\- İlan öne çıkarma sistemi.

\- Gelişmiş puanlama ve yorum sistemi.

\- Otomatik anlaşmazlık çözümü.



\## 7. Hâlâ anlamadıklarım



\- Gerçek ödeme sisteminin nasıl bağlanacağını henüz bilmiyorum.

\- Bakiye hareketlerinin güvenli şekilde nasıl tutulacağını daha iyi öğrenmem gerekiyor.

\-bu kadar veriyi nerede,nasıl tutacağız bilmiyorum

