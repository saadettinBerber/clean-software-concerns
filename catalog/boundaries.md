---
type: Concern Area
title: Sınırlar
description: Kendi kodumuzun kontrol etmediğimiz kodla buluştuğu yer; dış kodun ayrıntısı az sayıda yerde tutulur ve testlerle korunur.
tags: [catalog]
x-book: "Bölüm 8 (s.113–120); Bölüm 7 (s.108–109); Bölüm 10 (s.149–150)"
generated: { by: "claude/opus-5.5", at: "2026-11-28T22:03:28Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-28T22:05:58Z" }
status: stable
---

## Tanım

**Kendi kodumuzun kontrol etmediğimiz kodla buluştuğu yer.** Sistemlerdeki yazılımın tamamını nadiren biz kontrol ederiz: üçüncü taraf paketler, açık kaynak yazılımlar ya da şirketteki başka ekiplerin ürettiği bileşenler. Bu yabancı kodu kendi kodumuzla temiz biçimde bütünleştirmek gerekir. [s.113–114](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-114.js)

Kitap bir sınır türünü daha anar: bilineni bilinmeyenden ayıran sınır. Bazen sınırın öbür tarafında ne olduğunu bilmek henüz mümkün değildir; bazen de sınırın ötesine bakmamayı kendimiz seçeriz. [s.118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)

`◇` Bu başlıktaki "sınır", kodun sınırıdır. Bir algoritmanın uç değerleri anlamındaki sınır koşulları ayrı bir konudur; kitapta kokular ve testler arasında geçer ([s.289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js), [s.304](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-304.js), [s.314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js)).

## Neyden ayrılır?

**Kendi kodumuzdan.**

- **Sağlayıcının ihtiyacından:** Bir arayüzü sağlayanla kullanan arasında doğal bir gerilim vardır. Sağlayıcı pek çok ortamda çalışmak için geniş bir uygulanabilirlik ister; kullanıcı ise kendi ihtiyacına odaklı bir arayüz ister. Bu gerilim sınırlarda soruna yol açabilir. [s.114](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-114.js)
- **Kodun geri kalanından:** Kodun çok büyük bir kısmının üçüncü tarafa özgü ayrıntılardan haberdar olmasına izin vermemeliyiz. Kontrol etmediğimiz bir şeye bağımlı olmaktansa kontrol ettiğimiz bir şeye bağımlı olmak daha iyidir. [s.120](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-120.js)
- **Öğrenmekten:** Üçüncü taraf kodu öğrenmek de bütünleştirmek de zordur; ikisini aynı anda yapmak iki kat zordur. Kitap, yeni bir kütüphaneyi üretim kodunda kurcalamak yerine onu testlerle denemeyi önerir. [s.116](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js)

## Projede sorulacak sorular

1. Projede hangi kodu biz kontrol etmiyoruz: üçüncü taraf paketler, başka ekiplerin alt sistemleri, henüz tanımlanmamış API'ler? [s.113](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-113.js), [s.118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)
2. Dış bir arayüz sistemin içinde oradan oraya dolaşıyor mu? Public API'lerden dönüyor ya da onlara argüman olarak geçiyor mu? [s.115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js)
3. Kodda dış koda başvuran kaç yer var? Dış kod değişirse kaç yerin değişmesi gerekir? [s.115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js), [s.120](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-120.js)
4. Dış kodun bizim kullandığımız davranışı testlerle sabitlenmiş mi? Yeni sürüm gelince bu testler davranış farkını gösterir mi? [s.118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)
5. Henüz var olmayan ya da belirsiz bir API için kendi tanımladığımız bir arayüz var mı? [s.118–119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js)
6. Kendi kodumuz, dış kodun yerine sahte bir gerçekleştirim konarak test edilebiliyor mu? [s.109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js), [s.119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js), [s.149–150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js)

## Kodda nerede aranır?

- **Dış türlerin dolaştığı yerler:** Dış bir türü alan ya da döndüren public metotlar; dış türün, kullanıldığı sınıfın ya da yakın sınıf ailesinin dışına taşındığı yerler. [s.115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js)
- **Tekrarlanan dönüştürmeler:** Kitabın `Map` örneğinde, `Map` içinden alınan nesnenin her kullanımda doğru türe dönüştürüldüğü kod; bu kod yalnız bir kez değil, kodun her yerinde tekrar tekrar görülür. [s.115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js) `◇` Aynı iz, türü zayıf tanımlı başka dış arayüzlerde de aranabilir.
- **Sarmalayıcılar ve adaptörler:** Dış arayüzü saran ya da kendi arayüzümüze çeviren sınıflar; kitapta `Sensors`, `LocalPort` ve `TransmitterAdapter`. [s.108–109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js), [s.115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js), [s.119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js)
- **Öğrenme ve sınır testleri:** Dış API'yi üretim kodunun kullandığı biçimde çağıran testler. [s.116–118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)
- **Sahte gerçekleştirimler:** Testte dış sistemin yerine konan sahte nesneler; kitapta `FakeTransmitter`. Kitaba göre kendi arayüzünü tanımlayıp dış API'ye adaptörle bağlanan tasarım, test için kullanışlı bir dikiş noktası (seam) sağlar; sahte nesne o noktaya konur. [s.119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js)
- `◇` **Bağımlılık listesi:** Derleme dosyasındaki paket listesi hangi dış kodun kullanıldığını gösterir; her dış paket için onun sınırı aranır.

## Ne yazılır?

**Kaygı düğümü: bir dış kodun sınırı.** Hangi dış kod, onu kim sarar ve kodun geri kalanı onu ne kadar bilir. Bölümleri:

- **Sorumluluk:** Sınırın karşıladığı ihtiyaç, uygulamanın kendi diliyle.
- **Dış kod:** Adı, sürümü ve sahibi (üçüncü taraf, başka bir ekip ya da henüz tanımlanmamış).
- **Sınır:** Dış koda başvuran yerler ve sarmalayıcının dışına sızan dış türler.
- **Değişim tetikleyicileri:** Yeni sürüm, başka bir kütüphaneye geçiş, karşı tarafın API'yi tanımlaması.
- **Kararlar**, **İlişkiler** ve **Kanıt.** Kanıt, dış API'yi üretim kodunun kullandığı biçimde çalıştıran sınır testleri ve kendi kodu sahte gerçekleştirimle sınayan testlerdir. Hangisinin olmadığı da yazılır.

**Karar düğümü: seçilen sınır biçimi.** Sarmalama, adaptör ya da doğrudan kullanım; seçilmeyen yol, bedeli ve hangi durumda yeniden açılacağı.

Aynı dış kod birden çok yerden doğrudan kullanılıyorsa bunun bilinçli bir karar mı, sızıntı mı olduğu açıkça yazılır.

## Tipik kararlar

- **Dış arayüz ne kadar yayılır:** Kitap her `Map` kullanımının kapsüllenmesi gerektiğini söylemez. Önerisi, bir sınır arayüzünü sistemin içinde oradan oraya aktarmamaktır: onu kullanıldığı sınıfın ya da yakın sınıf ailesinin içinde tutmak, public API'lerden döndürmekten ve onlara argüman olarak vermekten kaçınmak. [s.115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js)
- **Sarmalama ya da adaptör:** Dış kod, `Map` örneğindeki gibi sarmalanabilir ya da kendi arayüzümüzden sağlanan arayüze dönüşüm yapan bir adaptör kullanılabilir. İkisinde de kod kendini daha iyi anlatır, sınır boyunca tutarlı kullanım teşvik edilir ve dış kod değişince daha az bakım noktası kalır. [s.120](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-120.js)
- **Sarmalamanın getirisi:** Kitap üçüncü taraf API'leri sarmalamayı en iyi uygulamalardan biri sayar. Bağımlılık en aza iner ve ileride fazla bedel ödemeden başka bir kütüphaneye geçilebilir. Testte üçüncü taraf çağrılarını taklit etmek kolaylaşır. Belirli bir satıcının API tasarım tercihlerine bağlı kalınmaz. [s.109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js) Kitabın `LocalPort` örneğinde sarmalayıcı, dış kütüphanenin istisnalarını ortak bir türe çevirip çağıran kodu sadeleştirir; ayrıntı [Hata ele alma](error-handling.md) başlığında. [s.108](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-108.js) `Sensors` örneğinde ise sarmalayıcı arayüzü uygulamanın ihtiyacına göre biçer ve sınırlar: kod anlaşılması daha kolay, yanlış kullanılması daha zor hâle gelir; sınıf tasarım kurallarını ve iş kurallarını zorunlu kılabilir. [s.115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js)
- **Henüz var olmayan API:** Kitabın verici örneğinde ekip engellenmemek için kendi arayüzünü tanımlar: "keşke elimizde olsaydı" dediği arayüz. Bu arayüz onun kontrolündedir ve istemci kodu okunur tutar. API tanımlanınca aradaki boşluğu `TransmitterAdapter` kapattı; API evrildikçe değişiklik yapılacak tek yer o oldu. [s.118–119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js)
- **Dış kodun oynaklığı ve test:** Somut ayrıntılara bağımlılık test etmeyi zorlaştırır; kitabın borsa örneğinde her beş dakikada farklı yanıt veren bir dış API ile test yazmak zordur. Sınıf dış API'ye değil, kendi tanımladığı soyut arayüze bağımlı olur (DIP); test için o arayüzün sabit değer döndüren bir gerçekleştirimi konur. [s.149–150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js)
- **Dış kodu öğrenmek:** Kitap öğrenme testlerini önerir: dış API, uygulamada kullanılması beklendiği biçimde, kontrollü deneylerle çağrılır. Kitabın `log4j` örneğinde öğrenilen bilgi kendi sınıfımıza kapsüllenebilir; böylece uygulamanın geri kalanı dış arayüzden yalıtılabilir. Kitaba göre öğrenme testleri bedavadan da iyidir: API nasılsa öğrenilecekti, testler de olumlu bir yatırım getirisi sağlar. Kitap, üçüncü taraf kodu test etmenin bizim işimiz olmadığını, yine de kullandığımız üçüncü taraf kod için test yazmanın yararımıza olabileceğini söyler. [s.116–118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)
- **Sınırı korumak:** Öğrenme testlerine ihtiyaç olsun ya da olmasın, temiz bir sınır, arayüzü üretim kodunun kullandığı biçimde çalıştıran dışa dönük testlerle desteklenmelidir. Dış kod bu testlerle bağdaşmayacak biçimde değişirse bu hemen fark edilir. [s.118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)

## Kitabın uyarıları

- **Geniş arayüzü dolaştırmak:** Kitaba göre geniş bir arayüzün gücü ve esnekliği işe yarar, ama bir risk de oluşturabilir: ihtiyaç duyulmayan yetenekleri de kullanana açar. Kitabın örneğinde `Map` nesnesini alan herkes onu `clear()` ile boşaltabilir. Arayüz bir gün değişirse düzeltilecek çok yer olur. Kitap, bu yüzden jenerik türleri kullanamaz hâle gelmiş sistemler gördüğünü söyler. [s.114–115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js)
- **Üretim kodunda kurcalamak:** Yeni kütüphane üretim kodunda denenince hatanın bizim kodumuzda mı, onların kodunda mı olduğunu anlamaya çalışırken uzun hata ayıklama oturumlarına saplanılabilir. [s.116](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js)
- **Eski sürümde takılı kalmak:** Bütünleştirdikten sonra dış kodun ihtiyaçlarımızla uyumlu kalacağının garantisi yoktur; her yeni sürüm yeni riskler getirir. Sınır testleri olmadan eski sürümde olması gerekenden uzun kalma cazibesine kapılınabilir. [s.118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)
- **Kontrolü kaptırmak:** Kontrol etmediğimiz bir şeye bağımlı olursak sonunda o bizi kontrol etmeye başlar. [s.120](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-120.js)

## İlişkiler

- **kullanır:** [İş mantığı](business-logic.md) — Kitabın verici örneğinde istemci kod (`CommunicationsController`) kendi arayüzünü tanımlar; adaptör bu arayüze dayanır, onunla dış API arasındaki boşluğu kapatır ve API ile etkileşimi kapsüller. İstemci kod böylece dış API'den yalıtılır (s.119). `◇` Katalog, istemci kodu İş mantığı olarak ele alır.
