---
type: Concern Area
title: Hata ele alma
description: Bir iş ters gittiğinde kodun ne yapacağı; ana mantıktan ayrı, kendi başına ele alınan bir kaygı.
tags: [catalog]
x-book: "Bölüm 7 (s.103–112); Bölüm 3, Fonksiyonlar (s.46–48)"
generated: { by: "claude/opus-5.5", at: "2026-11-28T20:01:38Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-28T20:42:00Z" }
status: stable
---

## Tanım

**Girdiler olağan dışı olabilir, cihazlar arızalanabilir. İşler ters gittiğinde de kodun yapması gerekeni yapmasını sağlamak programcının sorumluluğudur.** Kitap bu işi "hata yönetimi" (error handling) diye anar. [s.103](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-103.js)

Kitap bölümü şu sonuçla kapatır: hata yönetimi, ana mantıktan bağımsız ele alınabilen ayrı bir ilgi alanı (concern) olarak görülürse kod hem okunur hem sağlam olur. [s.112](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-112.js)

## Neyden ayrılır?

**İşin normal akışından.**

- **Sistem düzeyinde:** İş mantığı hata kontrolleriyle kesilmeden, düz bir algoritma gibi okunur. Hata tespiti programın kenarlarına, dış sistemleri saran yerlere ve en üstteki yakalayıcıya itilir. Kitabın örneğinde cihaz kapatma algoritması ile hata yönetimi ayrılınca ikisi ayrı ayrı anlaşılabilir hâle gelir. [s.105](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-105.js), [s.109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js)
- **Fonksiyon düzeyinde:** Hata yönetimi tek bir iştir; hatayı yöneten fonksiyon başka bir şey yapmamalıdır. `try`/`catch` gövdelerini kendi fonksiyonlarına çıkarmak daha iyidir. Fonksiyonda `try` varsa ilk kelime o olmalı, `catch`/`finally` bloklarından sonra bir şey gelmemelidir. [s.46–47](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-47.js)

## Projede sorulacak sorular

1. Bir iş başarısız olunca ne olacağına kim karar veriyor? Bu karar tek bir yerde mi, iş mantığının içine mi dağılmış?
2. Hata nasıl bildiriliyor: hata kodu, istisna ya da `◇` sonuç değeri? Çağıranın kontrolü unutması mümkün mü? [s.104](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-104.js)
3. Bir iş yarıda kalınca program tutarlı bir durumda kalıyor mu? [s.105](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-105.js)
4. Hata bilgisi başarısız olan işlemi ve hatanın türünü söylüyor mu? [s.107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js)
5. Hata türleri, nasıl yakalanacaklarına göre mi ayrılmış? Dış kütüphane sarmalanıp hataları kendi hata türlerine çevriliyor mu? [s.107–109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-108.js)
6. Hangi durum gerçekten hata, hangisi normal akışın özel bir hâli? [s.109–110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js)
7. "Değer yok" durumu nasıl ifade ediliyor? `null` döndürülüyor ya da geçiriliyor mu? [s.110–112](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-111.js)

## Kodda nerede aranır?

- **Yakalayıcılar:** Hatanın yakalandığı yerler, özellikle yarıda kesilen işleri ele alan en üstteki işleyici. [s.109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js) `◇` Kullanıcıya ya da istemciye hata yanıtı dönen yer de buraya girer.
- **Hata türleri:** İstisna ya da hata türlerinin tanımlandığı yerler. Bütün hata kodlarının tanımlandığı tek bir sınıf ya da enum bir bağımlılık mıknatısıdır: birçok sınıf ona bağlanır, o değişince hepsi yeniden derlenip dağıtılır. Hata kodu yerine istisna kullanılınca yeni hata, istisna sınıfının türevi olarak yeniden derleme gerekmeden eklenir. [s.47–48](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-48.js)
- **Sarmalayıcılar:** Dış bir kütüphaneyi ya da sistemi saran ve onun hatalarını çeviren kod. [s.108–109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js)
- **Hata politikası:** İşi yarıda kesip üstteki işleyiciye bırakan ya da özel durum nesnesiyle normal akışı sürdüren kod. [s.109–110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js) `◇` Hatayı atlayan, sayan ya da işi yeniden deneyen kod da buraya girer.
- **"Değer yok" ifadeleri:** `null` kontrolleri, boş koleksiyon döndüren yerler ve özel durum nesneleri. [s.110–111](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-111.js)
- **`◇` Dil karşılığı:** Kitabın örnekleri Java istisnalarıyla. İstisnası olmayan dillerde hata değeri ya da sonuç türü (ör. `Result`) aranır; ilke aynıdır: hata, normal akışı gölgelemeden ve unutulamayacak biçimde taşınır.

## Ne yazılır?

**Kaygı düğümü: bir hata politikasının sahibi.** Hangi hata, nerede yakalanır, ne yapılır ve kime bildirilir. Bölümleri:

- **Sorumluluk:** Politikanın cevapladığı soru, tek cümleyle.
- **Sınır:** Politikanın kapsadığı ve kapsamadığı yollar. Aynı hata başka bir yolda farklı ele alınıyorsa burada yazılır.
- **Değişim tetikleyicileri:** Hangi değişiklik bu politikayı açar.
- **Kararlar:** Alt karar düğümlerinin listesi.
- **İlişkiler** ve **Kanıt:** Politikayı gösteren testler ve göstermedikleri. Kitabın önerisi: istisna fırlatabilecek kod yazarken işe `try`/`catch`/`finally` ile başlamak iyi bir alışkanlıktır; istisnayı zorlayan testler yazılmaya çalışılır, ardından yakalayıcıya bu testleri karşılayan davranış eklenir. [s.105–106](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-106.js)

**Karar düğümü: seçilen davranış.** Seçilen yol, seçilmeyen yol, bedeli ve hangi durumda yeniden açılacağı.

Aynı türden hata farklı yerlerde farklı ele alınıyorsa bunun bilinçli bir karar mı, tutarsızlık mı olduğu açıkça yazılır.

## Tipik kararlar

- **Durdurmak ya da sürdürmek:** Çoğu zaman iş yarıda kesilir ve üstteki işleyici ele alır. Bazen yarıda kesmek istenmez; o zaman özel durumu kendi içinde taşıyan bir nesne normal akışı korur. [s.109–110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js)
- **Bildirim biçimi:** Hata kodu yerine istisna. `◇` İstisnası olmayan dilde dilin karşılığı. [s.104](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-104.js)
- **Hata türlerinin sayısı:** Bir kod bölgesi için çoğu zaman tek bir hata türü yeter; ayrıntı hatanın taşıdığı bilgidedir. Ayrı tür, yalnız biri yakalanırken diğerinin geçip gitmesi gerekiyorsa açılır. [s.109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js)
- **Sarmalama ve çeviri:** Üçüncü taraf API sarmalanır; bu, ona bağımlılığı azaltır ve kendi hata türlerini fırlatmayı sağlar. Hangi hata gelirse gelsin yapılan iş kabaca aynıysa sarmalayıcı hataları ortak bir hata türüne çevirir. [s.108–109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js)
- **"Değer yok" durumu:** `null` döndürmek yerine istisna, özel durum nesnesi ya da boş koleksiyon düşünülür. `null` bekleyen bir API ile çalışılmıyorsa `null` geçirmekten kaçınılır; kitaba göre akılcı yaklaşım onu varsayılan olarak yasaklamaktır. [s.110–112](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-112.js)
- **Denetlenen istisna (Java'ya özgü):** Sağlam yazılım için gerekli değildir. Genel uygulama geliştirmede bağımlılık maliyeti faydasından ağır basar; kritik bir kütüphanede bazen işe yarayabilir. [s.106–107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js)

## Kitabın uyarıları

- **Mantığı gölgelemek:** Hata yönetimi önemlidir, ama mantığı gölgeliyorsa yanlıştır. [s.103](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-103.js)
- **Unutulan kontrol:** Hata kodu, çağıranı hemen kontrol etmeye zorlar ve bu kontrolü unutmak kolaydır. [s.104](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-104.js)
- **Amaçsız iz:** Yığın izi başarısız olan işlemin amacını söylemez. Bunun için istisnayla birlikte bilgilendirici bir mesaj iletilir: başarısız olan işlem ve hatanın türü. [s.107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js)
- **Yanlış öncelik:** Hatalar kaynağına (hangi bileşen) ya da türüne (cihaz, ağ, programlama hatası) göre sınıflandırılabilir. Ama hata türü tanımlarken öncelik, nasıl yakalanacağıdır. [s.107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js)
- **Kapsüllemenin bozulması (Java'ya özgü):** Denetlenen istisnalarda alt seviyedeki hatanın ayrıntısı, fırlatmanın yolu üzerindeki her fonksiyonun imzasına yayılır. [s.107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js)
- **Çok fazla `null` kontrolü:** Sorun eksik bir kontrol değil, kodun `null` kontrolleriyle dolu olmasıdır. [s.110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js)

## İlişkiler

- **korur:** [İş mantığı](business-logic.md) — Hata ele alma ayrı tutulunca iş mantığı hata kontrolleriyle kesilmeden okunur (s.105, s.109).
- **kullanır:** [Sınırlar](boundaries.md) — Dış API sınırda sarmalanır; sarmalayıcı onun hatalarını kendi hata türlerine çevirir ve bağımlılığı azaltır (s.108–109).
- **kullanır:** [Kesişen kaygılar](cross-cutting.md) — Uygulama günlük tutuyorsa istisna, `catch` bloğunda günlüğe yazılabilecek kadar bilgi taşımalıdır (s.107). `◇` Günlüğü kesişen kaygı saymak kataloğun sınıflandırmasıdır.
