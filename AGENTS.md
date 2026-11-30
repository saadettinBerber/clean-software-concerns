# clean-software-concerns

Bu repo yalnız md düğümleri tutar; kod eklenmez. Düğümleri `catalog/` altında doğrudan md olarak yaz.

- Sorgu ve HTML için `kb` kullan (kaynak: [knowledge-bank](https://github.com/saadettinBerber/knowledge-bank)). Banka adı `catalog`.
- Komutları `kb tools` anlatır; `--json` ile çalıştır. Bilgi ararken `kb catalog top` ve `kb catalog search <metin>` ile başla.
- Düğümü değiştirmeden önce etkisine bak: `kb catalog dependents <id>`; id, `.md` olmadan yoldur.
- Değiştirdikten sonra `kb catalog render` çalıştır. `catalog/html/` üretilir, elle düzenlenmez.
- Araçta eksik görürsen burada betik yazma; knowledge-bank reposunda çöz.

Katalog başlığı yazarken:

- Kaynak yalnız kitap metni (`blocks`); kitapta olmayan her şey `◇`. Bölümler `catalog/index.md` içinde.
- Yaz, sonra bağımsız bir alt ajan (Sonnet 5.5, high) kitaba karşı denetlesin. Bulguların kanıtını kitapta kontrol edip düzelt; yeni iddia eklendiyse ikinci tur denetlet.
- Onay `verified: { by: "human:saadettinBerber", at: ... }` ile kaydedilir. Anlam değişince `generated.at` güncellenir, `status: draft` olur ve onay yeniden istenir.
- Açık işler `decision.md` içinde.
