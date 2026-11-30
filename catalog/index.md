---
okf_version: "0.3"
title: Yazılım kaygıları kataloğu
description: Clean Code'a dayanan ve her projede aynı kalan ana kaygı başlıkları; her birinin tanımı, projede sorulacak sorular ve nasıl yazılacağı.
---

## Bu katalog nedir?

**Bir projenin kaygıları bu başlıklara göre ele alınır. Başlıklar projeden projeye değişmez.**

- **Kaynak:** Clean Code'un Türkçe okuyucusundaki kitap metni (`kitap/data/pages/page-N.js`, `blocks` alanı). Ek açıklamalar kaynak sayılmaz. Kitapta olmayan ama gereken her şey `◇` ile işaretlenir.
- **Mimariden bağımsız:** Başlıklar katman adı (domain, servis, adapter) varsaymaz. Kitabın Java örnekleri ilkeyi anlamak içindir; dilin kendi karşılığı aranır.
- **Projede kullanım:** Projenin kaygıları bu başlıkların altına yerleşir. Projeye özgü alt düğüm eklenebilir, ama başlık dışına çıkılmaz. Bir başlığın projede karşılığı yoksa "bu projede yok" diye yazılır.

## Ana başlıklar

* [Hata ele alma](error-handling.md) - Onaylandı (2026-11-28).
* [İş mantığı](business-logic.md) - Onaylandı (2026-11-28).
* [Kurulum](construction.md) - Onaylandı (2026-11-29).
* [Sınırlar](boundaries.md) - Onaylandı (2026-11-29).
* [Eşzamanlılık](concurrency.md) - Onaylandı (2026-11-29).
* [Kesişen kaygılar](cross-cutting.md) - Onaylandı (2026-11-29). Alt başlıkları: kalıcılık, işlem, güvenlik, önbellekleme, hata devri, `◇` günlükleme.
* Sunum - Ayrı başlık değil; kitap onu bir kaygı olarak anmıyor. `◇` Ekran ve arayüz kodunun iş mantığından ayrılması [İş mantığı](business-logic.md), bir arayüz çerçevesiyle buluştuğu yer [Sınırlar](boundaries.md) başlığında ele alınır.

## Her başlığın bölümleri

**Her başlık aynı sırayla yazılır.**

1. **Tanım:** Kitaptan, sayfa bağlantısıyla.
2. **Neyden ayrılır:** Bu kaygının ayrı tutulduğu şey.
3. **Projede sorulacak sorular:** Projeye bakarken cevabı aranan sorular.
4. **Kodda nerede aranır:** Kaygıyı ele veren izler, mimariden bağımsız olarak.
5. **Ne yazılır:** Bu alanda çıkan kaygı ve karar düğümleri ve her birinin içeriği. Bu bölüm kataloğun şablonudur; kitaptan gelmediği için `◇` gerektirmez.
6. **Tipik kararlar:** Bu alanda çoğu projede verilmesi gereken kararlar.
7. **Kitabın uyarıları:** Yanlış uygulamaya ve aşırıya kaçmaya karşı.
8. **İlişkiler:** Diğer başlıklarla bağı, gerekçesiyle.
