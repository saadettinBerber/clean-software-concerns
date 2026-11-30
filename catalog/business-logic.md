---
type: Concern Area
title: İş mantığı
description: Bir işin ne yapacağına ve neye izin vereceğine karar veren kod; teknolojiden ayrı tutulur, diğer kaygılar ona dayanır.
tags: [catalog]
x-book: "Bölüm 11 (s.154, s.160, s.162–169); Bölüm 10 (s.138–150); Bölüm 8 (s.119); Bölüm 7 (s.104–109); Bölüm 6 (s.95–101)"
generated: { by: "claude/opus-5.5", at: "2026-11-28T20:01:38Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-28T20:42:00Z" }
status: stable
---

## Tanım

`◇` **Bir işin kurallarını taşıyan kod: neye izin verildiği, hangi durumda ne olacağı ve sonucun ne olduğu.** Kitap terimi tanımlamaz; bu cümle kataloğun tanımıdır.

Kitap "iş mantığı" (business logic) [s.109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js), [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js), [s.162–163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js) ve "alan mantığı" (domain logic) [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js), [s.166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js), [s.168–169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-169.js) terimlerini kullanır. `◇` İkisini aynı şey saymak kataloğun tercihidir; kitap bunu açıkça söylemez. Alan mantığı, mimari kaygılardan ayrıştırılmış sade nesnelerle yazılabiliyorsa mimari, basitten karmaşığa doğru gerektikçe büyütülebilir. [s.166–167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js)

Kitabın sistemler bölümündeki sonucu: istilacı bir mimari alan mantığını ezer ve çevikliği olumsuz etkiler. Alan mantığı gölgelenince kalite zarar görür: hatalar daha kolay saklanır, hikâyeleri (stories) gerçekleştirmek zorlaşır. [s.169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-169.js)

`◇` Bu başlık bir katman adı değildir. Projede iş mantığı ayrı bir "domain" katmanında, bir serviste ya da tek bir modülde olabilir; aranan şey katman değil, kararın kendisidir.

## Neyden ayrılır?

- **Teknolojiden:** Kitabın karşı örneğinde iş mantığı uygulama kabına (container) sıkı bağlıdır: yalıtılmış birim testi zorlaşır, o mimarinin dışında yeniden kullanım fiilen imkânsızlaşır. Aynı örnekte kalıcılık, işlem ve güvenlik davranışlarının bir kısmı kaynak koddan ayrı bildirilir. [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js) `◇` Katalog bunu genelleştirir: çerçeve, veritabanı, ağ ya da mesajlaşma ve ekran da iş mantığının dışında kalır.
- **Hata yönetiminden:** Kitabın önerileri uygulanınca iş mantığı ile hata yönetimi arasında iyi bir ayrım elde edilir. [s.109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js) Ayrıntı: [Hata ele alma](error-handling.md).
- **Kurulumdan:** Kitap, nesnelerin kurulup birbirine bağlandığı başlangıç sürecinin, başlangıçtan sonra devralan çalışma zamanı mantığından ayrılmasını ister. [s.154](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-154.js) `◇` İş mantığı bu çalışma zamanı mantığının içinde sayılır.
- **Kendi içinde, değişme nedenine göre:** Bir sınıfın ya da modülün değişmesi için tek bir nedeni olmalıdır. Kitabın örneğinde küçük görünen bir sınıf hem sürüm bilgisini hem arayüz bileşenlerini yönettiği için iki nedenle değişir. [s.138–139](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js) `◇` Kitap bunu sınıf ve modül için söyler; katalog iş mantığının kural kümelerine de uygular.
- **Veriyi açık tutan yapıdan:** Kitabın örneği Aktif Kayıt, yani bir veritabanı tablosunun doğrudan karşılığı olan veri yapısı. İçine iş kuralı metodu koymak, yarı nesne yarı veri yapısı olan bir melez üretir. Kitabın çözümü, kaydı veri yapısı olarak bırakıp iş kurallarını veriyi gizleyen ayrı nesnelere almaktır. [s.99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js), [s.101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js) Nesne ile veri yapısı arasındaki genel seçim de geçerlidir: bazen gerçekten de üzerinde prosedürlerin çalıştığı basit veri yapıları istenir. [s.97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-97.js)

## Projede sorulacak sorular

1. Bu işin kuralları nerede? "Buna izin var mı, sonuç ne olur?" sorusuna hangi kod cevap veriyor?
2. İş mantığı kullandığı teknolojiyi tanıyor mu? Teknoloji değişince kural da değişmek zorunda kalıyor mu? [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js)
3. İş mantığı gerçek bir sunucu ya da dış sistem olmadan, bir test içinde çalıştırılabiliyor mu? [s.149–150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js), [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js)
4. Her sınıf ya da modül tek bir nedenle mi değişiyor? Sınıf "eğer", "ve", "veya", "ama" demeden yaklaşık 25 kelimeyle tarif edilebiliyor mu? [s.138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js)
5. Kurallar veriyi gizleyen nesnelerde mi, veri yapıları üzerinde çalışan prosedürlerde mi? Verisi açık bir yapının içine kural metodu konmuş mu? [s.99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js), [s.101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js)
6. Bu alanda daha çok yeni tür mü eklenir, yoksa yeni işlem mi? [s.96–97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-97.js), [s.101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js)
7. Kod, alan uzmanının kullandığı kavramlarla mı konuşuyor? Kitap bunu alana özgü diller (DSL) bağlamında söyler: alan uzmanının dili kullanılırsa alanı koda yanlış aktarma riski düşer. [s.168–169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-168.js)

## Kodda nerede aranır?

- `◇` **Kararın verildiği yer:** Bir kullanıcı işlemi girişten sonuca izlenir. Yol üzerinde "buna izin var mı, sonuç ne" kararının verildiği kod iş mantığıdır; geri kalanı onu taşır, çağırır ya da sonucunu iletir.
- `◇` **Durum ve geçişler:** Bir şeyin hangi durumda ne yapabileceğini söyleyen kurallar.
- `◇` **Doğrulama ve hesaplama:** Girdinin işe uygunluğunu denetleyen ve sonucu hesaplayan kurallar.
- `◇` **Teknoloji izi:** Kuralların yanında çerçeve, veritabanı, ağ ya da ekran türleri varsa kaygılar karışmış olabilir. Kitabın dayanağı: somut ayrıntıya bağımlı kod o ayrıntı değişince risk altındadır ve zor test edilir. [s.149–150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js), [s.160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js)
- **Sorumluluk toplayan adlar:** `Manager`, `Processor`, `Super` gibi belirsiz adlı sınıflar çoğu zaman sorumlulukların bir araya toplandığına işaret eder. [s.138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js)
- **Bütünlük kaybı:** Yalnız bazı metotların kullandığı değişkenler çoğaldıysa, kitaba göre bu neredeyse her zaman içeride ayrılmak isteyen bir sınıf olduğu anlamına gelir. [s.140–141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-141.js)
- **Başka nesnenin içinde gezinen kod:** Bir nesneye ne yapacağını söylemek yerine iç yapısını sorup işi kendisi yapan kod. Zincirleme çağrılar (tren kazası) bunun izi olabilir; zincirdeki parçalar davranışı olmayan veri yapılarıysa Demeter geçerli olmaz. [s.97–100](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js) `◇` Böyle kodda kuralın çoğu zaman yanlış nesnede durması kataloğun çıkarımıdır.
- **Melez yapılar:** Önemli iş yapan metotları olan ama verisini public alanlarla ya da erişimcilerle fiilen dışarı açan yapılar. Aktif Kayıt gibi bir veri yapısına yazılmış iş kuralı metotları da buna girer. [s.99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js), [s.101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js)

## Ne yazılır?

**Kaygı düğümü: bir kural kümesinin sahibi.** Hangi kararı verir, neyi bilmez ve hangi değişiklik onu açar. Bölümleri:

- **Sorumluluk:** Kuralların cevapladığı soru. Kurallar durum ve komutlarla anlatılabiliyorsa bir tablo (komut, geçerli olduğu durum, sonuç).
- **Sınır:** Bilmedikleri (teknoloji, zaman, iş parçacığı) ve karar vermedikleri. Kararı başka bir yer veriyorsa o yer gösterilir.
- **Değişim tetikleyicileri:** Hangi iş değişikliği bu kuralları açar.
- **Kararlar**, **İlişkiler** ve **Kanıt.** Kanıt, kuralları dış sistem olmadan çalıştıran testlerdir.

**Karar düğümü: bir kuralın neden böyle olduğu.** Seçilmeyen kural, bedeli ve hangi durumda yeniden açılacağı.

Aynı kural birden çok yerde yazılmışsa (ör. hem işi yapan kodda hem istemcide) bu açıkça yazılır.

## Tipik kararlar

- **Kural nerede yaşar:** Veriyi gizleyen bir nesnede mi, veri üzerinde çalışan bir prosedürde mi? Nesneler yeni tür eklemeyi, veri yapıları ve prosedürler yeni işlem eklemeyi kolaylaştırır. Her seçim öbür yöndeki eklemeyi zorlaştırır, çünkü bütün sınıfların ya da bütün fonksiyonların değişmesi gerekir. Seçim eldeki işe göre yapılır. [s.97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-97.js), [s.101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js)
- **Ne zaman bölünür:** Bütünlüğünü kaybeden sınıf bölünür. [s.141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-141.js) Kitabın `Sql` örneğinde ise harekete geçiren asıl şey değişimin kendisidir: sınıf mantıksal olarak tamamsa ve öngörülebilir gelecekte yeni işlev gerekmiyorsa rahat bırakılır. Sınıfı değiştirmek için açtığımızda tasarımı düzeltmeyi düşünürüz. [s.147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js)
- **Yeni davranış nasıl eklenir:** İdeal olarak mevcut kodu değiştirerek değil, sistemi genişleterek; sınıflar genişletmeye açık, değişikliğe kapalı olur (OCP). [s.149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js)
- **Dış ayrıntıya nasıl bağlanır:** Somut bir sınıfa değil, ihtiyacı anlatan bir soyutlamaya (DIP). Böylece kural hem değişimden yalıtılır hem test edilebilir. [s.149–150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js)
- **Altyapı ne zaman gelir:** "Safça basit" ama iyi ayrışmış bir yapıyla başlanabilir, altyapı ölçek büyüdükçe eklenir. Bu, projeye dümensiz girmek değildir: kapsam, hedef, takvim ve genel yapı için beklenti yine vardır; değişen koşullarda rota değiştirebilme korunur. Kitap, kaygıları iyi ayrılmış bir sistemin çevikliğiyle kararları mümkün olan son ana kadar ertelemeyi en iyisi sayar. [s.167–168](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-168.js)

## Kitabın uyarıları

- **İstilacı mimari:** Alan mantığını gölgeler; hatalar daha kolay saklanır, çeviklik düşer. [s.169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-169.js)
- **"Çalışıyor, bitti" yanılgısı:** Program çalışınca düzene ve temizliğe geçmeden bir sonraki işe atlamak, çok iş yapan sınıflar bırakır. [s.139](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js)
- **Küçük parçalardan korkmak:** Çok sayıda küçük ve tek amaçlı sınıfı olan bir sistemde, az sayıda büyük sınıfı olan bir sistemden daha fazla hareketli parça yoktur. [s.139–140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js)
- **Aşırıya kaçmak:** Önceden her şeyi tasarlamak (BDUF) değişime uyumu engeller. İyi tasarlanmış bir API bile gerçekten gerekmiyorsa fazlalık olabilir. Her düzeyde işe yarayabilecek en basit şey kullanılır. [s.167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js), [s.169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-169.js)
- **Melez yapı:** İki dünyanın en kötü yanlarını birleştirir; yeni fonksiyon eklemeyi de yeni veri yapısı eklemeyi de zorlaştırır. Kitap bunlardan kaçınmayı söyler. [s.99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js)
- **Kalıcılık ek açıklamaları:** Kalıcılık eşleme ayrıntıları sık değişmeyecekse birçok takım bunları nesnenin üstündeki ek açıklamalarda (annotation) tutmayı seçebilir; bunun sakıncası EJB2'nin istilacılığına kıyasla çok daha azdır. [s.166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js)

## İlişkiler

**Kitabın yönü: alan mantığı, kurumsal çerçevelere ve diğer mimari kaygılara bağımlı olmayan sade nesnelerle yazılır.** [s.163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js), [s.166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js), [s.169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-169.js) `◇` Bunu "teknolojiye dayanmamak" diye genellemek kataloğun dilidir. Kitabın örneklerinde istemci kod, dış ayrıntıya olan ihtiyacını kendi kontrolündeki bir arayüzle anlatır; ayrıntıyı başkası karşılar. [s.119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js), [s.149–150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js) `◇` Katalog iş mantığını bu istemci kod olarak ele alır; bu yüzden diğer başlıkların çoğu ona dayanır. Gelen ilişkiler grafta ve sayfanın sonunda görünür.

Bilinen istisna: kalıcılık ek açıklamaları nesnede tutulursa iş nesnesi kalıcılık eşlemesine bağlanır (yukarıdaki uyarı, s.166). Bu durumda projede ilgili düğüme bir `kullanır` ilişkisi yazılır.

- **bildirir:** [Hata ele alma](error-handling.md) — İş kodu başarısızlığı çoğu zaman bir istisnayla bildirir (s.104–105); bazen özel durum, istisna yerine normal akışta ele alınır (s.109). `◇` Hatayla ne yapılacağına yakalayan yerin karar vermesi kataloğun çerçevesidir.
