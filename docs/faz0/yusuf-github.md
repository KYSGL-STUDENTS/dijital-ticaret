# Faz 0: GitHub Temel Kavramlar (Yusuf)

## 1. Git nedir, GitHub nedir? İkisi arasındaki fark ne?
Git, bilgisayarımızda çalışan bir versiyon kontrol sistemi. Bir projede ne zaman, kim, hangi satırı değiştirdi diye kayıt tutuyor; bir şey bozulduğunda da eski çalışan hale dönebilmemizi sağlıyor. GitHub ise bu Git projelerini internette sakladığımız, ekiple beraber çalıştığımız platform.

Kısaca fark şu: Git işin asıl motoru, tek başına bilgisayarda internet olmadan da çalışır. GitHub onun üstüne kurulu bir bulut/iş birliği sitesi; kodu yedeklememizi, başkalarıyla paylaşmamızı, yorum yapmamızı ve görev takip etmemizi kolaylaştırıyor.

## 2. Repo nedir? Bir repoda neler bulunur?
Repo (repository), bir projenin bütün dosyalarının ve tüm değişiklik geçmişinin durduğu ana klasör gibi düşünülebilir.

Bir repoda genelde şunlar olur:

- Projenin kaynak kodları, görseller ve ayar dosyaları

- Projenin ne işe yaradığını ve nasıl kurulup çalıştırıldığını anlatan README.md

- Şifreler, geçici dosyalar ya da node_modules gibi Git'in takip etmesini istemediğimiz şeyleri listelediğimiz .gitignore

- Varsa lisans dosyası (LICENSE)

- Arka planda tüm kayıt geçmişini tutan gizli .git klasörü

## 3. Commit nedir? İyi bir commit mesajı nasıl yazılır?
Commit, projede yaptığın değişiklikleri belirli bir anda kaydetmek demek. Oyunlardaki save noktası gibi; sonradan dönüp o noktada ne yaptığını görebilir veya gerekirse oraya geri dönebilirsin.

İyi bir commit mesajı kısa ve gerçekten ne değiştiğini anlatan bir mesaj olmalı. "düzeltme", "güncellendi", "deneme123", "son hal" gibi mesajlara iki hafta sonra bakınca hiçbir şey anlaşılmıyor. Tek bir işe odaklanıp mesela "Giriş ekranındaki boş şifre hatası düzeltildi" ya da fix: giriş formunda boş şifre kontrolü eklendi gibi net yazmak çok daha işe yarıyor.

## 4. Push ve pull nedir? Hangisi ne zaman kullanılır?
Push: Kendi bilgisayarında aldığın commit'leri GitHub'daki uzak repoya göndermek. Bir işi bitirip kaydettiğinde, gün sonunda çalışmanı yedeklemek veya ekip arkadaşlarına göstermek istediğinde kullanılır.

Pull: GitHub'daki en güncel değişiklikleri kendi bilgisayarına çekmek. Özellikle ekip çalışmasında yeni bir işe başlamadan önce yapılır; başkasının eklediği kodu almadan çalışmaya başlarsan sonradan boşuna çakışma çıkabilir.

## 5. Branch nedir? Ekipte neden herkes kendi branch'inde çalışır?
Branch, ana koddan ayrılan ayrı bir çalışma kolu gibi. Ana sürüm genelde main branch'inde temiz ve çalışır halde tutulur.

Herkes kendi branch'inde çalışır çünkü doğrudan main üzerinde deneme yapıp bir şeyleri bozarsan bütün ekibin işi etkilenir. Kendi branch'inde rahatça geliştirme ve test yapabilirsin; iş tamamen bitip sorunsuz çalıştığından emin olunca ana koda dahil edilir.

## 6. Pull request nedir? Neden doğrudan main'e eklemek yerine PR açarız?
Pull request (PR), "kendi branch'imde bu işi bitirdim, değişiklikleri main'e alabilir miyiz?" diye açılan bir inceleme ve birleştirme isteği.

Doğrudan main'e atmak yerine PR açıyoruz çünkü başka birinin gözünden geçmesi (code review) çoğu hatayı daha yayına gitmeden yakalıyor. Ayrıca ekipteki herkes neyin neden değiştiğini tek yerde görüp yorum bırakabiliyor; her şey kayıt altında oluyor.

## 7. Merge nedir? Merge conflict ne demek, ne zaman olur?
Merge, bir branch'teki değişiklikleri başka bir branch'e (çoğunlukla main'e) birleştirme işlemi. PR onaylandıktan sonra yapılan adım bu.

Merge conflict (çakışma) ise Git'in iki değişikliği kendi başına nasıl birleştireceğine karar veremediği durum. Genelde iki kişi aynı dosyanın aynı satırını farklı şekillerde değiştirdiğinde ya da biri bir dosyayı silerken diğeri o dosyayı düzenlediğinde çıkar. O durumda Git durur ve hangi kodun kalacağına bizim elle karar vermemizi bekler.

## 8. Issue nedir? Bir ekip issue'ları nasıl kullanır?
Issue, repodaki hataları (bug), yapılacak görevleri veya yeni fikirleri takip ettiğimiz kartlar gibi çalışıyor.

Bir ekip genelde bir hata çıktığında ya da yeni bir özellik istendiğinde issue açıyor; etiket (bug, enhancement vb.) ekleyip yapacak kişiye atıyor ve ilerleyişi yorumlardan konuşuyor. Açılan PR'ı ilgili issue'ya bağlayınca PR merge edildiğinde issue da otomatik kapanıyor, bu bayağı düzenli tutuyor.

## 9. Bir görev baştan sona GitHub'da nasıl ilerler?
1. Yapılacak iş için bir issue açılır ya da var olan issue sana atanır.

2. Bilgisayarında main branch'ine geçip pull ile en güncel hali çekersin.

3. Görev için yeni ve anlaşılır isimli bir branch açarsın (mesela login-hatasi-duzeltme).

4. Kodu yazar, test edersin ve değişiklikleri düzgün mesajlarla commit edersin.

5. Branch'i GitHub'a push edersin.

6. main'e doğru bir Pull Request açarsın, ne yaptığını ve hangi issue ile ilgili olduğunu kısaca yazarsın.

7. Ekip arkadaşların kodu inceler; düzeltme istenirse aynı branch'te değiştirip tekrar commit/push edersin.

8. Onay gelince PR merge edilir, gerekirse işin bittiği branch silinir ve issue kapatılır.

## Hâlâ anlamadıklarım
- Gerçek bir projede merge conflict çıktığında hiçbir kodu kaybetmeden elle nasıl temiz şekilde çözüleceğini henüz elimle denemedim.

- git merge ile git rebase arasındaki pratik farkı ve ekip içinde hangisinin ne zaman tercih edildiğini tam oturtamadım.

- Yanlışlıkla doğrudan main üzerinde commit atarsam veya hatalı bir şeyi push edersem en risksiz nasıl geri alınır, ona biraz daha bakmam gerekiyor.

- Çalışırken commit'leri ne sıklıkla atmak gerektiğini (çok küçük parçalarda mı yoksa bir alt özellik bitince mi) pratik yaptıkça daha net anlayacağım.
