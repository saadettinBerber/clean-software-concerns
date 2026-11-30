---
title: Kaygı ağacı kuralları
---

## Bu belge nedir?

**Bir projenin kaygılarını, katalogdaki başlıklara göre bir düğüm ağacı olarak kurmanın kuralları.** Katalog (`catalog/`) neye bakılacağını söyler; bu belge nasıl yazılacağını, nasıl doğrulanacağını ve nasıl güncel tutulacağını söyler. Biçim [Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format) v0.3'ün çekirdeğidir.

## Banka

**Bir projenin kaygıları tek bir klasördür; bu klasöre banka denir.**

- Kökte iki dosya bulunur:
  - `index.md`: Frontmatter'da `okf_version`, `title`, kaynak depo için `x-repo`, `x-branch` ve düğümlerin kodla doğrulandığı commit için `x-commit`. Gövdesi alt sistemlerin listesidir.
  - `log.md`: Frontmatter'sız değişiklik kaydı. İlk satırı `# Başlık`; sonra her gün bir `## YYYY-MM-DD` başlığıdır, en yenisi üstte; altında her değişiklik bir madde. İçinde backtick'li `...Test` adı yazılmaz; `render` onu da test adı sayar.
- `x-repo` git deposunun kök dizinidir; alt klasör olamaz. Alt klasör verilirse `render` ile `stale` farklı köklere göre çalışır ve `stale` sessizce yanlış sonuç verir. Yol mutlak ya da `~/` ile başlar; göreli yol, komutun çalıştığı dizine göre çözülür.
- `x-commit` her zaman tırnak içinde yazılır (`x-commit: "a1b2c3d4"`). Sayıya benzeyen tırnaksız bir hash metin olarak okunmaz. İlk değer `git rev-parse --short HEAD` ile alınır.
- `x-branch` yalnız bilgi içindir. `kb`, depoda o an çıkış yapılmış hâli kullanır; izleme ve denetim bu dal üzerinde yapılır.
- Kurulum:
  1. Banka klasörünü aç; kökte `index.md` ve `log.md` olsun. `kb` aracı `knowledge-bank` deposundan kurulur.
  2. `mkdir -p ~/.local/share/knowledge-bank` (`XDG_DATA_HOME` ayarlıysa onun altındaki `knowledge-bank`; `XDG_DATA_HOME` mutlak yol olmalı).
  3. `ln -s <klasör> ~/.local/share/knowledge-bank/<ad>`. Ad boş olamaz, `.` ile başlamaz, `/` içermez ve `tools` olamaz. Sonra her dizinden `kb <ad> <komut>` çalışır.
  4. `render` için `notion-page` komutu `PATH` içinde olmalı.
- Banka içindeki gizli (`.` ile başlayan) girdiler ve sembolik bağlar okunmaz.
- `html/` klasörünü `kb <ad> render` üretir; elle düzenlenmez. Kökte `html` adlı bir alt sistem açılmaz. `render` eski sayfaları silmez: düğüm taşındıysa ya da silindiyse `html/` klasörünü silip `render`'ı yeniden çalıştır.

## Ağaç

**Alt sistem → katalog başlığı → kaygı → karar.**

- **Alt sistem:** Kökün altında her alt sistem bir klasördür; düğümü `overview.md`, türü `Subsystem`.
- **Başlık klasörleri:** Alt sistemin altında katalog başlıkları, katalogdaki dosya adlarıyla açılır: `business-logic/`, `construction/`, `error-handling/`, `boundaries/`, `concurrency/`, `cross-cutting/`. Klasörün düğümü `overview.md`, türü `Concern Area`.
- **Karşılığı olmayan başlık:** Klasör açılmaz. Alt sistemin `overview.md` dosyasındaki başlık listesinde "bu projede yok" yazılır. Karşılığı olmayan bir kesişen kaygı alt başlığı (ör. önbellekleme) için de `cross-cutting/overview.md` listesine "bu projede yok" yazılır; düğüm açılmaz.
- **Klasör kuralı:** Kaygı tek dosya olarak başlar (`x.md`). İlk alt düğümü (ör. bir kararı) gelince klasöre dönüşür: `x/overview.md`.
  - Dönüşümde düğümün kimliği `x` iken `x/overview` olur. Ona giden bütün bağlantıları güncelle; `kb <ad> missing` boş dönmeli.
- **Her klasörde `overview.md`:** Kök hariç her klasörün `type` taşıyan bir `overview.md` dosyası olmalı. Yoksa `kb` uyarmaz, çocukların ebeveyni sessizce boş kalır; `kb <ad> show <çocuk>` ile ebeveyn kontrol edilir.
- **Başlık dışına çıkılmaz:** Projeye özgü düğüm eklenebilir, ama bir katalog başlığının altına girer. Hiçbir başlığa sığmayan bir kaygı çıkarsa önce katalog tartışılır.

## Düğüm türleri

| Tür | Ne | Kendi alanları | Bölümleri |
|---|---|---|---|
| `Subsystem` | Alt sistem | `x-owner`, `x-paths` | Ne yapar?, Kaygı alanları |
| `Concern Area` | Bir katalog başlığının alt sistemdeki karşılığı | `x-paths` (isteğe bağlı) | Alandaki kaygılar ve kararlar (kaygıların listesi; kararlar kaygının altındadır), İlişkiler (varsa) |
| `Concern` | Projenin somut kaygısı | `x-owner`, `x-paths`, `x-layer` (isteğe bağlı) | Katalog başlığının "Ne yazılır" bölümündeki kaygı düğümü bölümleri |
| `Decision` | Bir tercihin kaydı | `x-decision` (karar kaydındaki kimlik; kayıtta kimlik yoksa yazılmaz), `x-state`: `alındı`, `açık` ya da `askıda`; `x-layer` (isteğe bağlı) | Karar, Seçilmeyenler, Bedel, Yeniden açılır, Durum, İlişkiler, Kanıt (varsa) |

- `Subsystem` için İlişkiler bölümü isteğe bağlıdır; alt sistemler arası bir dayanma varsa yazılır.
- `Decision` bölümleri katalogdaki karar düğümü içeriğini taşır: Karar seçilen yolu, Seçilmeyenler seçilmeyen yolu, Bedel bedelini, Yeniden açılır hangi durumda yeniden bakılacağını söyler. Durum, kararın uygulanıp uygulanmadığını ve ilgili commit'i yazar; `x-state` onun kısa hâlidir. İçerik korunduğu sürece bölümler birleştirilebilir (ör. "Seçilmeyenler ve bedel").
- `x-owner`, kaygıyı değiştirme kararını veren modül ya da ekibin adıdır.

Bütün düğümlerde ortak alanlar:

- `type`, `title`, tek cümlelik `description`, `tags` ve `generated` zorunludur. Tablodaki alanlar "isteğe bağlı" yazılmadıkça o tür için zorunludur.
- `type` yoksa dosya düğüm sayılmaz ve `kb` bunu bildirmez. Türler büyük/küçük harf dahil tablodaki gibi yazılır; yanlış yazılan tür hata vermez, grafta "Henüz yazılmamış" etiketiyle görünür.
- `generated: { by, at }` son anlamlı değişikliği, `verified: { by: "human:<ad>", at }` insan onayını kaydeder. `verified` alanını yalnız insan ekler; ajan yazmaz.
- `status`: `draft`, `stable` ya da `deprecated`. Yazılmazsa `stable` sayılır. Yeni düğüm `draft` başlar, insan onayından sonra `stable` olur.
- `superseded_by`: Yerine yenisi geçen `deprecated` düğümde, yeni düğümün banka köküne göre dosya yolu (ör. `report/error-handling/x.md`). Komutlara verilen kimlik ise aynı yolun `.md`'siz hâlidir.
- `x-layer` yalnız projenin kendi katman adıdır (ör. heksagonal katman). Katalog katman varsaymaz.

## Düğüm içeriği

- **Şablon:** Her `Concern` ve `Decision`, ait olduğu katalog başlığının "Ne yazılır" bölümüne göre yazılır.
- **Kaynak:** Her iddia koda, teste, karar kaydına ya da commit'e dayanır ve kaynağı gösterilir. Gerekçe uydurulmaz; bilinmiyorsa "bilinmiyor" yazılır. Projenin kayıtlarında yazılı bir ölçüm kaynağıyla anılabilir. Düğümü yazarken yapılan tek seferlik ölçüm (süre, bellek) kaynak sayılmaz ve sayı olarak yazılmaz.
- **Kod yolları:** `x-paths` bir YAML listesidir. Her öğe `x-repo` köküne göre bir dosya ya da klasör yoludur; klasör yolu `/` ile bitmez, glob yazılmaz. Tek metin olarak yazılan `x-paths` sessizce yok sayılır. Yol kaygıya dar tutulur: bütün bir modülü gösteren düğüm her değişiklikte `stale` olur.
- **Test adları:** Testler metinde backtick içinde, `Test` ile biten adla anılır (`ReportTest`). `kb`, bu ad ve ardından bir uzantı taşıyan bir dosyanın git'te izlendiğini denetler; sınıfın ya da metodun içine bakmaz. Bu biçime uymayan testler (ör. Rust `tests/render.rs`) `x-paths` içine dosya yolu olarak yazılır.
- **Kanıt:** Kanıt bölümü testin neyi gösterdiğini ve neyi göstermediğini birlikte yazar.
- **Düğüm açma ölçütü:** Bir parça, ancak katalog başlığının "Ne yazılır" bölümündeki kaygı ya da karar düğümü tanımına uyuyorsa düğüm olur (ör. bir kural kümesinin, bir dış kodun sınırının ya da bir hata politikasının sahibi). Her sınıf, dosya ya da metot düğüm değildir; aynı kaygıya hizmet eden parçalar tek düğümde anlatılır.
- **Ne yazılmaz:** Düğüm, başlığın "Projede sorulacak sorular"ına ve "Ne yazılır" bölümlerine cevap veren bilgiyi taşır; gerisi yazılmaz. Yazılmayanlar:
  - kodun adım adım anlatımı; sınıf, metot ya da alan listesi;
  - yapılandırma değerlerinin, bağımlılıkların ya da API uçlarının dökümü (kaygıyı belirleyen tek bir değer anılabilir);
  - kurulum, çalıştırma ya da kullanım talimatı;
  - başka bir düğümde yazılmış bilginin tekrarı: bilgi tek düğümde durur, öbürü onu ilişkiyle anar.
- **Küçük gerekçeler:** Kendi karar düğümünü gerektirmeyen gerekçeler `Concern` içinde "Gerekçe ve bedel" bölümünde durabilir. Seçilmeyen yolu ve bedeli olan bir tercih ise `Decision` düğümüne gider. Kayıtta seçilmeyen yol yoksa `Decision` açılmaz.

## İlişkiler

**Graftaki her ok, bir düğümün `## İlişkiler` bölümündeki bir satırdır.**

- Satır biçimi: `- **tür:** [ad](yol) — gerekçe`. Gerekçe okun neden var olduğunu tek cümleyle söyler.
- Her ilişki tek satırdır ve satır başında `- ` ile başlar. Girintili madde, `*` ile başlayan madde ve alt satıra taşan gerekçe okunmaz.
- `yol`, dosyanın bulunduğu klasöre göre göreli bir `.md` yoludur. Banka dışına çıkan, `/` ile başlayan ya da `.md` ile bitmeyen bağlantı ok sayılmaz. Başlık tam olarak `## İlişkiler` yazılır; farklı yazılırsa hiçbir ilişki okunmaz.
- Satırdaki her banka bağlantısı ayrı bir ok sayılır. Bu yüzden gerekçedeki kaynak, banka içindeki bir `.md` dosyasına bağlanmaz; adıyla anılır.
- Ok, dayanan düğümden dayanılan düğüme gider. İlişki dayanan düğüme yazılır; aynı bağ öbür düğümde ters yönde ikinci kez yazılmaz. Gelen ilişkileri `render` sayfaya kendisi ekler.
- Ebeveyn bağı klasör yapısından gelir ve PageRank'e katılmaz. Ebeveyne yalnız gerçek bir dayanma ya da değiştirme varsa ilişki yazılır (ör. bir kararın kaygının kuralını değiştirmesi).
- Aşağıdaki dört türün dışında tür yazılmaz; `kb` yazım hatasını yakalamaz, yeni bir tür sayar.

| Tür | Anlamı |
|---|---|
| `kullanır` | Onun kodunu, arayüzünü ya da sonucunu kullanır |
| `bildirir` | Sonucu, kararı veren düğüme bildirir |
| `korur` | Bir karar ya da güvence o düğümün kuralını korur |
| `değiştirir` | Bir karar o düğümün kuralını değiştirdi ya da değiştirecek |

Graftaki düğüm boyutu PageRank'e göredir; dolaylı bağlılığı da sayar.

## Kodda izleme

**Ağaç koddan çıkarılır, kitaptan değil.**

1. Alt sistemin giriş noktalarını bul: komutlar, istekler, olaylar, zamanlanmış işler.
2. Bir işlemi girişten sonuca izle. Yol üzerindeki parçaları katalogdaki "Kodda nerede aranır" izleriyle bir başlığa yerleştir; yalnız düğüm açma ölçütüne uyanlar düğüm olur.
3. Her başlık için katalogdaki "Projede sorulacak sorular"ı sor; cevabı bir `Concern` düğümüne yaz.
4. Kararları projenin kendi kayıtlarından çıkar: karar dosyası, araştırma notları, commit mesajları. Kaydı olmayan karar için gerekçe uydurma.
5. İlişkileri yaz. `kb <ad> missing` boş dönene kadar eksik düğümleri tamamla. `missing` yalnız ilişkilerde adı geçen düğümleri bulur; hiç yazılmamış bir başlığı göstermez, başlık listesini elle karşılaştır.
6. `index.md` dosyasındaki `x-commit` değerini izlemenin yapıldığı commit'e ayarla. İzleme commit'lenmiş kodla yapılır: `stale` yalnız commit'lenmiş değişikliği sayar, `render` denetimi ise git'in izlediği dosyalara (indeks) bakar.
7. Bağımsız denetim: Düğümleri yazmayan ayrı bir ajan (ör. Sonnet 5.5, high) her iddiayı `x-commit` üzerindeki koda, testlere ve commit geçmişine karşı denetler. Düğüm açma ölçütüne uymayan düğümü ve "Ne yazılmaz" kapsamındaki ayrıntıyı da bulgu sayar. Her bulgunun kanıtı kodda kontrol edilir; doğru çıkan bulgu düzeltilir, kullanıcıya karar olarak bırakılmaz. Düzeltilen düğümler yeniden denetlenir; denetim ancak bir tur bulgu vermeden dönünce biter. Son tur bulgusuz değilse ağaç bitmiş sayılmaz ve bu kullanıcıya söylenir. Ayrı ajan çalıştırılamıyorsa adım atlanmaz, kullanıcıya bildirilir. İnsan onayı bu adımdan sonra istenir.

## Doğrulama

| Komut | Neyi bulur |
|---|---|
| `kb <ad> render` | `x-paths` yolları ve test adları depoda yoksa uyarır. Uyarı stderr'e gider, `render` durmaz. `x-repo` yoksa bu denetim yapılmaz; okunamıyorsa tek bir uyarı verir. Denetim `log.md` ve `index.md` dahil bütün sayfalara uygulanır |
| `kb <ad> stale` | `x-commit` ile `HEAD` arasında değişen dosyalara dayanan düğümleri ve onlara doğrudan dayananları listeler. `index.md`'de `x-repo` ve `x-commit` yoksa hata verir |
| `kb <ad> missing` | İlişkilerde adı geçen ama düğümü olmayan hedefleri listeler: dosyası yok ya da `type`'ı yok |
| `kb <ad> dependents <id>` | Bir düğüme doğrudan dayananları listeler; dolaylı etki için listedeki düğümlerle yeniden çağrılır. `id`, düğümün `.md` olmadan banka köküne göre yoludur |

- Liste bölümlerindeki bağlantıları (Kaygı alanları, Alandaki kaygılar ve kararlar, Kararlar) `kb` denetlemez; `render` sonrası elle kontrol edilir.
- İnsan onayı `verified` ile kaydedilir. Onay, ancak `verified.at` değeri `generated.at` değerinden yeni ya da ona eşitse geçerlidir.
- Onay yalnız `generated.at` güncellenince düşer. Bu yüzden düğümün anlamı değişince `generated.at` güncellenmek zorundadır.
- İki zaman da aynı biçimde, UTC ve tırnak içinde yazılır: `"2026-11-28T20:42:00Z"`. `kb` onları metin olarak karşılaştırır; biçim karışırsa onay yanlışlıkla düşebilir ya da geçerli kalabilir.

## Güncelleme

**Bir düğüm dört yoldan eskir:** dayandığı dosya değişir (`stale`), kod yolu silinir ya da taşınır (`stale` düğümün andığı eski yolu listeler; yeni yol yalnız düğüm onu ya da klasörünü anıyorsa görünür; `render` eski yol için "yol yok" uyarır), bir karar değişir (`x-state`) ya da katalog başlığı değişir. Son ikisini `kb` algılamaz.

Kod değişince:

1. `kb <ad> stale` çalıştır.
2. Listelenen her düğümü kodla karşılaştır ve düzelt. Asıl doğrulama budur.
3. Anlam değiştiyse `generated.at` güncellenir, `status: draft` olur; düğüm bağımsız denetimden (Kodda izleme, 7. adım) geçtikten sonra onay yeniden istenir.
4. `kb <ad> dependents <id>` ile dayanan düğümlere bak; gerekiyorsa onları da düzelt.
5. 2–4. adımlar bitince `index.md` dosyasındaki `x-commit` değerini kontrol edilen commit'e çek. Bundan sonra `stale` zaten boş döner; bu boşluk bir doğrulama sayılmaz.
6. `log.md` dosyasına o günün başlığı altında bir madde yaz ve `kb <ad> render` çalıştır. Düğüm taşındıysa ya da silindiyse önce `html/` klasörünü sil.

Bir karar ya da katalog başlığı değişince:

1. Değişen kararın ya da başlığın düğümlerini bul; `kb <ad> dependents <id>` ile onlara dayananlara bak.
2. Etkilenen her düğümde içeriği, `generated.at`'i ve `status`'u, karar düğümünde ayrıca `x-state`'i güncelle; bağımsız denetimden sonra onayı yeniden iste.
3. `log.md` dosyasına yaz ve `kb <ad> render` çalıştır.

Bir kaygı ortadan kalkarsa düğüm silinmez: `status: deprecated` yazılır, yerine yenisi geçtiyse `superseded_by` ile gösterilir. `kb` bu iki alana göre davranmaz: `deprecated` düğüm graf, `stale` ve `missing` hesabında kalır. Eski düğüme dayanan ilişkiler elle yeni düğüme yönlendirilir.
