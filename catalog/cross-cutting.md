---
type: Concern Area
title: Kesişen kaygılar
description: Kalıcılık, işlem, güvenlik, önbellekleme ve hata devri gibi birçok nesneye yayılan kaygılar; iş mantığına karışmadan, tek bir stratejiyle eklenir.
tags: [catalog]
x-book: "Bölüm 11 (s.160–169); Bölüm 6 (s.101); Bölüm 7 (s.107); Bölüm 8 (s.116–118); Bölüm 17, G26 (s.301)"
generated: { by: "claude/opus-5.5", at: "2026-11-28T22:23:21Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-29T07:45:53Z" }
status: stable
---

## Tanım

**Bir alanın doğal nesne sınırlarını kesen kaygılar.** Kitabın örneği kalıcılıktır: bütün nesneler genellikle aynı stratejiyle kalıcı hâle getirilmek istenir; belirli bir veritabanı, tablolar ve sütunlar için belirli adlandırma kuralları, tutarlı işlem anlamı. İlke olarak bu strateji modüler biçimde düşünülebilir, ama pratikte özünde aynı kod pek çok nesneye yayılır. Kitap bu tür kaygılara çapraz kesim kaygıları (cross-cutting concerns) der; katalog başlığı bunu "kesişen kaygılar" diye adlandırır. Kalıcılık çerçevesi de alan mantığı da tek başına modüler olabilir; sorun, ikisinin ince taneli kesişimidir. [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js)

Kitap kesişen kaygılara örnek olarak kalıcılık, işlemler, güvenlik, önbellekleme ve hata devrini anar; liste kapalı değildir. [s.163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js)

`◇` Katalog günlüklemeyi de bu başlığa alır; kitap onu bu örnekler arasında anmaz. Kitapta günlükleme, hata ele almada `catch` bloğunda günlüğe yazmak için ([s.107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js)) ve sınırlarda bir günlük kütüphanesini öğrenme örneği olarak ([s.116–118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)) geçer.

## Neyden ayrılır?

**İş mantığından.**

- **Kaynak koddan:** Kitaba göre EJB2 mimarisi bile bazı alanlarda kaygıların ayrılmasına oldukça yaklaşır: işlem, güvenlik ve kalıcılık davranışının bir kısmı kaynak koddan bağımsız olarak dağıtım betimleyicilerinde bildirilir. Kitap, EJB'nin bu kaygıları ele alışının AOP'yi "öngördüğünü" söyler. [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js)
- **İş nesnelerinden:** Kitabın Spring örneğinde iş mantığı POJO'larla yazılır. POJO'lar tamamen kendi alanlarına odaklıdır ve kurumsal çerçevelere hiçbir bağımlılıkları yoktur. Kesişen kaygılar dahil uygulama altyapısı, bildirimsel yapılandırma dosyaları ya da API'lerle eklenir. [s.163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js)
- **Hedef kaynak koddan:** Görünüm yönelimli programlamada (AOP) görünüm (aspect) adı verilen modüler yapılar, bir kaygıyı desteklemek için sistemdeki hangi noktaların davranışının tutarlı biçimde değiştirileceğini belirtir. Davranış değişikliği AOP çerçevesi tarafından hedef koda müdahalesiz uygulanır; hedef kaynak kodun elle düzenlenmesi gerekmez. [s.160–161](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-161.js)
- **Onu gerçekleştiren teknikten (karıştırılmaması gereken):** Kaygıyı modüler eklemenin yolu olan AOP bazen onu gerçekleştiren tekniklerle, örneğin metot araya girme ve vekillerle sarmalama ile karıştırılır. Kitaba göre bir AOP sisteminin gerçek değeri, sistemik davranışları öz ve modüler biçimde belirleyebilmesidir. [s.163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js)

## Projede sorulacak sorular

1. Projede hangi kaygılar birçok nesneye yayılıyor: kalıcılık, işlem, güvenlik, önbellekleme, hata devri, `◇` günlükleme? [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js), [s.163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js)
2. Her biri için tek bir strateji var mı, yoksa her nesnede ayrı ayrı mı yazılmış? [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js)
3. Bu kaygıların kodu iş mantığının içine mi yayılmış, yoksa yapılandırmayla, ek açıklamayla ya da görünümle mi ekleniyor? [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js), [s.163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js), [s.165–166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js)
4. İş mantığı bu kaygılar ve onları sağlayan çerçeve olmadan test edilebiliyor mu? [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js), [s.163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js)
5. `◇` Kesişen davranışın nereye uygulandığı tek bir yerden okunabiliyor mu? Kitapta bu noktaları görünüm belirtir; vekiller ise bu noktaları belirleyen bir mekanizma sağlamaz. [s.160–161](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-161.js), [s.163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js)
6. Kullanılan çerçeve ya da standart projeye kanıtlanabilir bir değer katıyor mu? [s.168](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-168.js)

## Kodda nerede aranır?

- **Tekrarlanan altyapı kodu:** Pek çok nesneye yayılmış, özünde aynı altyapı kodu; kitabın örneği kalıcılıktır. [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js) `◇` İşlem ve güvenlik kodu da aynı biçimde aranır.
- **Bildirimler:** Dağıtım betimleyicileri, yapılandırma dosyaları ve ek açıklamalar; kitapta EJB2 betimleyicileri, Spring yapılandırma dosyası ve EJB3 ek açıklamaları. [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js), [s.163–166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js)
- **Vekiller ve süsleyiciler:** İş nesnesini saran nesneler. Kitabın Spring örneğinde iş nesnesini bir veri erişim nesnesi, onu da bir veri kaynağı sarar; işlem ve önbellekleme için başka süsleyiciler de eklenebilir. [s.161–164](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-164.js)
- **Görünüm tanımları:** AOP çerçevesindeki ya da AspectJ'deki görünümler. [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js), [s.166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js)
- `◇` **Alt başlıkların izleri:** Kalıcılık için veritabanı erişimi ve eşleme; işlem için işlemin başlayıp bittiği yerler; güvenlik için kimlik ve yetki denetimleri; önbellekleme için önbellekten okuyan ve ona yazan yerler; hata devri için yeniden bağlanan ya da yedek kaynağa geçen kod; günlükleme için günlük çağrıları.

## Ne yazılır?

**Kaygı düğümü: tek bir kesişen kaygının sahibi.** Projede her alt başlık (kalıcılık, işlem, güvenlik, önbellekleme, hata devri, günlükleme) ayrı bir düğüm olur. Projede karşılığı olmayan alt başlık için "bu projede yok" yazılır. Bölümleri:

- **Sorumluluk:** Kaygının stratejisi tek cümleyle; örneğin "bütün kayıtlar aynı veritabanına, aynı adlandırmayla yazılır".
- **Sınır:** Kaygının uygulandığı nesneler ve noktalar; uygulanmadığı yerler.
- **Mekanizma:** Nasıl eklendiği (doğrudan kod, yapılandırma, ek açıklama, vekil, görünüm) ve nerede tanımlandığı.
- **Değişim tetikleyicileri:** Yeni bir veritabanı, yeni bir güvenlik kuralı, ölçeğin büyümesi.
- **Kararlar**, **İlişkiler** ve **Kanıt.** Kanıt, iş mantığının bu kaygı olmadan sınandığını ve kaygının doğru uygulandığını gösteren testlerdir.

**Karar düğümü: seçilen mekanizma ya da strateji.** Seçilen yol, seçilmeyen yol, bedeli ve hangi durumda yeniden açılacağı.

Aynı kaygı farklı yerlerde farklı stratejiyle uygulanıyorsa bunun bilinçli bir karar mı, tutarsızlık mı olduğu açıkça yazılır.

## Tipik kararlar

- **Kaygı nasıl eklenir:** Kitabın özeti: en uygun sistem mimarisi, sade nesnelerle (kitapta POJO; kitap "ya da başka bir dil" diye ekler) gerçekleştirilen modüler kaygı alanlarından oluşur; farklı alanlar en az istilacı görünümler ya da görünüm benzeri araçlarla bir araya getirilir. Bu mimari de kod gibi test güdümlü geliştirilebilir. [s.167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js) Bölümün sonucuna göre niyetin her soyutlama düzeyinde açık kalması da buna bağlıdır; kitap her düzeyde işe yarayabilecek en basit şeyi kullanmayı önerir. [s.169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-169.js)
- **Hangi mekanizma:** Kitap Java'daki üç mekanizmayı karşılaştırır. [s.161–166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js)
  - **Java vekilleri:** Tek tek nesne ya da sınıflardaki metot çağrılarını sarmalamak gibi basit durumlar için uygundur. JDK'nın dinamik vekilleri yalnız arayüzlerle çalışır; sınıfları vekillemek için bir bayt kodu kütüphanesi gerekir. Kod hacmi ve karmaşıklığı temiz kod oluşturmayı zorlaştırır; sistem genelinde yürütme noktalarını belirleyecek bir mekanizma da sunmazlar.
  - **Saf Java AOP çerçeveleri:** Vekillerle ilgili basmakalıp kodun çoğu araçlar tarafından otomatik olarak halledilebilir. Kitaba göre görünümlerin en yararlı olduğu durumların yüzde 80–90'ı için yeterlidir.
  - **AspectJ:** Kaygıları görünümlerle ayırmanın en kapsamlı aracıdır; dezavantajı yeni araçları ve dil yapılarını öğrenme gerekliliğidir. Kitaba göre bu benimseme sorunu, görünümleri ek açıklamalarla tanımlayan biçimle kısmen hafifletilmiştir.
- **Bilgi nerede durur:** Kitabın EJB3 örneğinde kalıcılık bilgisi ek açıklamalarda durur; istenirse bir kısmı ya da tamamı XML betimleyicilere taşınabilir ve geriye saf bir POJO kalır. Eşleme ayrıntıları sık değişmeyecekse birçok takım ek açıklamaları korumayı seçebilir. [s.166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js) Spring örneğinde ise bilgi XML'de durur: XML ayrıntılı ve okunması güç olabilir, ama oradaki politika gizlenen vekil ve görünüm mantığından daha basittir; açık bağlama, yapılandırmadan çok kural ilkesi ve ek açıklamalarla azaltılabilir. [s.164](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-164.js)
- **Ne zaman eklenir:** Kaygılar iyi ayrılmışsa projeye "safça basit" ama güzelce ayrıştırılmış bir mimariyle başlanabilir ve ölçek büyüdükçe altyapı eklenebilir. Kitaba göre dünyanın en büyük Web sitelerinden bazıları gelişmiş önbellekleme, güvenlik ve sanallaştırmayla çok yüksek kullanılabilirlik ve performans elde etmiştir; bunu, asgari bağımlı ve her düzeyde basit tasarımları sayesinde verimli biçimde yapabilmiştir. Bu, projeye yönsüz girmek demek değildir: kapsam, hedefler, takvim ve sistemin genel yapısı hakkında beklentiler olur, ama rotayı değiştirebilme yeteneği korunur. [s.167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js) Kitaba göre kaygıları ayrılmış bir sistem, kararları mümkün olan son ana kadar ertelemeye ve en güncel bilgiyle tam zamanında karar almaya da izin verir. [s.168](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-168.js)
- **Standart kullanmak:** Standartlar fikirleri ve bileşenleri yeniden kullanmayı, deneyimli insan bulmayı, iyi fikirleri kapsüllemeyi ve bileşenleri bağlamayı kolaylaştırır. Ama standart oluşturma süreci bazen sektörün beklemek istemeyeceği kadar uzayabilir ve bazı standartlar hizmet etmesi gereken kullanıcıların gerçek ihtiyaçlarından kopar. Kitap standartları kanıtlanabilir değer kattıklarında kullanmayı önerir. [s.168](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-168.js)

## Kitabın uyarıları

- **Altyapıya bağlı iş mantığı:** Kitabın EJB2 karşı örneğinde iş mantığı konteynere sıkı bağlıdır: konteynerin türlerinden türetmek ve onun istediği yaşam döngüsü metotlarını sağlamak gerekir. İzole birim testi zorlaşır, bu mimarinin dışında yeniden kullanım fiilen imkânsızlaşır. [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js)
- **Gereksiz türler:** Aynı örnekte davranışsız veri aktarım nesneleri tanımlamak yaygındır; bu genellikle özünde aynı veriyi tutan gereksiz türlere ve veriyi kopyalayan basmakalıp koda yol açar. [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js)
- **Vekil kodunun yükü:** Vekillerin kod hacmi ve karmaşıklığı temiz kod oluşturmayı zorlaştırır. [s.162–163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js)
- **Aşırı mühendislik:** Kitaba göre ilk EJB mimarisi, kaygıların ayrılmasını tehlikeye atan aşırı mühendislik ürünü API'lerden yalnız biridir. İyi tasarlanmış API'ler bile gerçekten gerekmiyorsa fazlalık olabilir; iyi bir API zamanın çoğunda gözden kaybolmalıdır. [s.167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js)
- **Olası değil diye işlemi atlamak:** Kitabın G26 sezgisi: eşzamanlı güncellemenin olası olmadığını düşünüp kilitleri ya da işlem yönetimini ihmal etmek en iyi ihtimalle tembelliktir. [s.301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js)
- **Kalıcılık kaydına iş kuralı koymak:** Veritabanı tablosunun doğrudan karşılığı olan bir kayda (Aktif Kayıt) iş kuralı metodu koymak melez bir yapı üretir; ayrıntı [İş mantığı](business-logic.md) başlığında. [s.101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js)
- **İstilacı mimari:** Kitabın bölüm sonucuna göre istilacı bir mimari iş mantığını ezer ve çevikliği olumsuz etkiler; iş mantığı gölgelenince hatalar kolay saklanır, hikâyeleri gerçekleştirmek zorlaşır. [s.169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-169.js)
- **Standarda kapılmak:** Kitap, daha hafif tasarımlar fazlasıyla yeterliyken EJB2'yi standart olduğu için kullanan ekiplerden ve abartılan standartlara takılıp müşteriye değer üretmeyi bırakan ekiplerden söz eder. [s.168](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-168.js)

## İlişkiler

- **kullanır:** [İş mantığı](business-logic.md) — Kitabın Spring örneğinde kesişen kaygılar iş nesnesini saran süsleyicilerle eklenir; istemci iş nesnesiyle konuştuğunu sanır, iş nesnesi bu kaygıları bilmez (s.163–164).
- **kullanır:** [Sınırlar](boundaries.md) — `◇` Kalıcılık çerçevesi ya da günlük kütüphanesi gibi dış kodla buluşulan yer Sınırlar başlığına göre ele alınır; kitabın günlük kütüphanesi (`log4j`) örneği Sınırlar başlığında anlatılır (s.116–118).
