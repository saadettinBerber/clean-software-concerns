# clean-software-concerns

**Yazılım kaygılarını Clean Code'a dayanan sabit bir katalogla, her projede aynı biçimde tutmak için katalog ve kurallar.**

Bir projenin kaygıları kitaptan her seferinde yeniden çıkarılmaz. Katalog bir kez yazılır; projede yalnız doldurulur. Projeye özgü düğümler eklenebilir, ama kataloğun ana başlıklarının dışına çıkmaz.

## Ne var?

- `catalog/`: Kaygı kataloğunun md düğümleri. Bu repo yalnız md tutar; kod yok.
- `rules.md`: Bir projenin kaygılarını katalog başlıklarına göre ağaç olarak kurmanın, doğrulamanın ve güncel tutmanın kuralları.
- `catalog/html/`: `kb` ile üretilen Notion stilinde sayfalar ve internetsiz düğüm grafiği (`graph.html`). Git'te izlenmez, elle düzenlenmez.

## Kullanım

Sayfaları, grafiği ve sorguları [knowledge-bank](https://github.com/saadettinBerber/knowledge-bank) reposundaki `kb` aracı üretir. Araç bir kez kurulur, katalog bir kez banka olarak bağlanır:

```bash
cargo install --path ~/Desktop/7-dev-workflow/knowledge-bank/crates/cli --locked
mkdir -p ~/.local/share/knowledge-bank
ln -s ~/Desktop/7-dev-workflow/clean-software-concerns/catalog ~/.local/share/knowledge-bank/catalog
```

Sonra herhangi bir dizinden:

```bash
kb catalog render                      # html/ yeniden üretilir
kb catalog dependents error-handling   # bu düğüme dayananlar
kb catalog missing                     # adı geçen ama yazılmamış düğümler
```

Bir projenin kaygıları da aynı biçimde bir bankadır (`kb <banka> render`). Bankanın `index.md` dosyası `x-repo` ile kaynak depoyu gösterirse `render`, kod yollarının ve test adlarının orada hâlâ bulunduğunu da denetler.

Gerekenler: `kb` ve `notion-page`.
