---
type: Concern Area
title: Kurulum
description: Nesnelerin oluşturulup birbirine bağlandığı başlangıç süreci; uygulamanın çalışma zamanı mantığından ayrı tutulur.
tags: [catalog]
x-book: "Bölüm 11 (s.154–157, s.163–164); Bölüm 10 (s.149–150); Bölüm 12 (s.172); Bölüm 3 (s.38–39); Bölüm 2 (s.25); Bölüm 17, G35 (s.306)"
generated: { by: "claude/opus-5.5", at: "2026-11-28T20:51:36Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-28T21:48:55Z" }
status: stable
---

## Tanım

**Uygulama nesnelerinin oluşturulduğu ve bağımlılıkların birbirine bağlandığı (wiring) başlangıç süreci.** Kitap bunu her uygulamanın ele alması gereken bir kaygı olarak anar ve başlangıçtan sonra devralan çalışma zamanı mantığından ayrılmasını ister. Oluşturma (construction), kullanımdan çok farklı bir süreçtir. [s.154](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-154.js)

`◇` Katalogda "kurulum" bu anlamdadır: programın derlenmesi ya da bir makineye yüklenmesi değil, program başlarken nesnelerin oluşturulup birbirine bağlanması. Katalog, yapılandırma değerlerinin üst seviyede tutulmasını (G35) ve kurucu adlandırmasını da bu başlığa alır; kitap bunları kurulum bağlamında anmaz.

## Neyden ayrılır?

**Çalışma zamanı mantığından.**

- **Kullanımdan:** Kitabın tipik örneği tembel başlatmadır (lazy initialization): nesne, ilk kullanıldığı yerde oluşturulur. Bunun üstünlükleri vardır; nesne kullanılmadıkça oluşturulmaz ve `null` dönmez. Ama kullanan kod artık somut sınıfa ve onun kurucusunun istediği her şeye bağlıdır. Ağır bir nesneyse birim testinde önce yerine bir test çifti konmalıdır. Metot hem oluşturur hem kullanır; bu, Tek Sorumluluk İlkesi'nin küçük ölçüde ihlalidir. [s.154–155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js)
- **Doğru nesneyi çalışma zamanı kodunun seçmesinden:** `◇` Kitap bunu soru olarak bırakır; ayrım kataloğun çıkarımıdır. Kitap aynı örnekte sorar: bu metoda sahip sınıf neden global bağlamı bilmek zorunda? Tek bir tür bütün olası bağlamlar için doğru olabilir mi? [s.155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js)

## Projede sorulacak sorular

1. Nesneler nerede oluşturulup birbirine bağlanıyor? Bu iş tek bir stratejiyle mi yapılıyor, yoksa uygulamanın her yanına mı dağılmış? [s.155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js)
2. Bağımlılık okları hangi yöne gidiyor? Uygulama kodu kurulumu biliyor mu? Kitabın Spring örneğinde en üst seviye nesneleri kaptan istemek için yalnızca birkaç satır gerekir; uygulama kaptan neredeyse tamamen ayrışır. [s.164](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-164.js) [s.155–156](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-156.js)
3. Bir sınıf bağımlılıklarını kendisi mi oluşturuyor, bir dizinden kendisi mi arıyor, yoksa kurucu argümanı ya da setter ile dışarıdan mı alıyor? [s.157](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js)
4. Uygulamanın bir nesneyi ne zaman oluşturacağına kendisinin karar vermesi gerekiyorsa, nasıl oluşturulacağının ayrıntısı uygulamadan ayrı mı? [s.155–156](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-156.js)
5. Hangi somut nesnenin kullanılacağı nerede belirleniyor: bir yapılandırma dosyasında mı, bir kurulum modülünde mi, yoksa kullanan kodun içinde mi? [s.157](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js)
6. Varsayılan ve yapılandırma değerleri üst seviyede mi duruyor, yoksa alt seviye fonksiyonlara mı gömülmüş? [s.306](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-306.js)

## Kodda nerede aranır?

- **Giriş noktası:** `main` ve main'in çağırdığı modüller. Kitabın gösterdiği yollardan biri, kurulumun bütün yönlerini buraya taşımaktır. [s.155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js) `◇` Bir çerçeve kullanılıyorsa uygulamanın başlatıldığı yer de buraya girer.
- **Kap yapılandırması:** Hangi nesnelerin birbirine bağlanacağını söyleyen yapılandırma dosyası ya da özel amaçlı kurulum modülü. [s.157](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js), [s.163–164](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-164.js)
- **Fabrikalar:** Uygulamanın oluşturma zamanını kontrol ettiği, ama oluşturmanın ayrıntısını bilmediği yerler. [s.155–156](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-156.js) Kitabın `switch` için genel kuralı: yalnız bir kez görünüyorsa, çok biçimli nesneler oluşturmak için kullanılıyorsa ve bir kalıtım ilişkisinin arkasına, örneğin bir Soyut Fabrika'nın içine gizlenmişse hoş görülebilir. Kitap bu kuralı zaman zaman kendisinin de çiğnediğini söyler. [s.38–39](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-39.js) `◇` Kitap bunu kurulum değil `switch` tekrarını giderme bağlamında söyler; katalog oluşturmayla ilgili olduğu için buraya alır.
- **Çalışma zamanı kodunun içinde oluşturma:** Tembel başlatma kalıbı (`null` ise oluştur) ve bağımlılığını kendisi oluşturup sabit kodlayan kod. [s.154–155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js) `◇` Somut bir sınıfı doğrudan oluşturan her kod sorun değildir; iz, bağımlılığın sabitlenmesi ve oluşturma ile kullanımın aynı metotta olmasıdır.
- **Gömülü sabitler:** Alt seviye bir fonksiyonun içine gömülmüş varsayılan ya da yapılandırma değerleri. [s.306](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-306.js)

## Ne yazılır?

**Kaygı düğümü: kurulum stratejisinin sahibi.** Nesneler nerede oluşturulur, kim bağlar ve hangi somut seçim nerede verilir. Bölümleri:

- **Sorumluluk:** Kurulumun yapıldığı yer ve izlediği strateji.
- **Sınır:** Kurulumun kapsadığı ve kapsamadığı nesneler. Uygulamanın kendi oluşturduğu nesneler (fabrikalar) ayrıca yazılır.
- **Bağlama haritası:** Hangi ihtiyaca hangi somut nesnenin bağlandığı ve bunun nerede belirlendiği (kod ya da yapılandırma dosyası).
- **Değişim tetikleyicileri:** Hangi değişiklik kurulumu açar (yeni bağımlılık, yeni ortam, yeni yapılandırma değeri).
- **Kararlar**, **İlişkiler** ve **Kanıt.** Kanıt, kurulumun doğru bağladığını ve çalışma zamanı kodunun test çiftleriyle kurulabildiğini gösteren testlerdir.

**Karar düğümü: seçilen kurulum yolu.** Seçilen yol (main, fabrika, bağımlılık enjeksiyonu), seçilmeyen yol, bedeli ve hangi durumda yeniden açılacağı.

Nesneler birden çok yerde, farklı yollarla oluşturuluyorsa bunun bilinçli bir karar mı, dağınıklık mı olduğu açıkça yazılır.

## Tipik kararlar

- **Kurulum nerede yapılır:** Kurulumun bütün yönleri main'e ya da main'in çağırdığı modüllere taşınabilir. Sistemin geri kalanı, bütün nesnelerin doğru oluşturulup bağlandığını varsayar. [s.155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js)
- **Oluşturma zamanı uygulamadaysa:** Kitabın sipariş işleme örneğinde Soyut Fabrika kullanılır: uygulama ne zaman oluşturacağını kontrol eder, hatta uygulamaya özgü kurucu argümanlarını verebilir. Nasıl oluşturulacağı ise main tarafındaki gerçekleştirimde kalır. [s.155–156](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-156.js)
- **Bağımlılık enjeksiyonu:** Nesne bağımlılıklarını kendisi örneklemeyi üstlenmemeli; bu sorumluluğu yetkili bir mekanizmaya devretmelidir. Bu mekanizma genellikle main ya da özel amaçlı bir kaptır. Sınıf, enjeksiyon için kurucu argümanları ya da setter metotları sağlar. Kontrolün tersine çevrilmesi, ikincil sorumlulukları başka nesnelere taşıyarak Tek Sorumluluk İlkesi'ni destekler. Bağımlılığı bir dizinden kendisi arayan sınıf (JNDI araması) DI'ın yalnız "kısmi" bir gerçekleştirimidir; gerçek DI'da sınıf bağımlılıklarını çözmek için hiçbir doğrudan adım atmaz, tamamen pasiftir. [s.157](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js) Kurucudan alınan bağımlılık, testte onu taklit eden bir gerçekleştirimle değiştirilebilir; sınıf böylece somut ayrıntıya değil soyutlamaya bağlı olur (DIP). [s.149–150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js) Test yazdıkça da bağımlılık enjeksiyonu ve arayüzler gibi araçlara daha çok başvurulur. [s.172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js)
- **Somut seçimin yeri:** Hangi nesnelerin kullanılacağı bir yapılandırma dosyasında ya da özel amaçlı bir kurulum modülünde programlı olarak belirtilir. [s.157](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js) Kitabın Spring örneğinde XML yapılandırması ayrıntılı ve okunması güç olabilir, ama oradaki "politika" gizlenen vekil ve görünüm mantığından daha basittir. Açık bağlama, yapılandırmadan çok kural (convention over configuration) ilkesi ve ek açıklamalarla azaltılabilir. [s.164](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-164.js)
- **Tembel başlatma kalır mı:** Bağımlılık enjeksiyonuyla birlikte hâlâ bazen yararlıdır. Çoğu kap nesneyi gerekene kadar oluşturmaz; birçoğu da tembel değerlendirme gibi optimizasyonlar için fabrika çağırma ya da vekil kurma mekanizmaları sağlar. [s.157](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js)
- **Yapılandırma değerleri:** Üst seviyede bilinen bir varsayılan ya da yapılandırma değeri alt seviye fonksiyona gömülmez; ona argüman olarak geçirilir. [s.306](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-306.js)
- **Kurucu adları:** Kurucular aşırı yüklendiğinde kitap, argümanları betimleyen adlara sahip statik fabrika metotlarını önerir; kurucuları private yaparak bunları zorunlu kılmak da düşünülebilir. [s.25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js)

## Kitabın uyarıları

- **Geçici yazılmış kurulum:** Çoğu uygulama bu kaygıyı ayırmaz; başlangıç kodu ad hoc yazılır ve çalışma zamanı mantığına karışır. [s.154](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-154.js)
- **Küçük deyimlerin birikmesi:** Tek bir tembel başlatma ciddi bir sorun değildir. Ama bu küçük kurulum deyimleri çoğalınca global kurulum stratejisi, varsa bile, az modülerlikle ve çoğu zaman tekrarla uygulamanın her yanına dağılır. Küçük ve kullanışlı deyimlerin modülerliği çökertmesine izin verilmemeli; büyük bağımlılıkları çözmek için global ve tutarlı bir strateji olmalıdır. [s.155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js)
- **Bütün yolları test etmek:** Oluşturma mantığı çalışma zamanı işleyişine karışınca, `null` kontrolü ve bloğu gibi bütün yürütme yollarının test edilmesi gerekir. [s.155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js)
- **Erken optimizasyon:** Tembel örnekleme yalnızca bir optimizasyondur, belki de erken bir optimizasyon. [s.157](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js)

## İlişkiler

- **kullanır:** [İş mantığı](business-logic.md) — Kurulum, sistem için gereken nesneleri oluşturup uygulamaya geçirir; bağımlılık okları kurulumdan uygulamaya gider, uygulama kurulumu bilmez (s.155–156). `◇` Katalog, uygulamanın kural taşıyan kısmını İş mantığı olarak ele alır.
- **kullanır:** [Kesişen kaygılar](cross-cutting.md) — Kitabın Spring örneğinde kalıcılık, işlem, güvenlik gibi kesişen kaygılar bildirimsel yapılandırma dosyaları ya da API'lerle eklenir; bu bildirimler DI kabını yönlendirir. Kap ana nesneleri oluşturup bağlarken onları bu kaygıları ekleyen iç içe vekillerle sarar (s.163–164).
