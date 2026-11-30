# clean-software-concerns

**Yazılım kaygılarını her projede aynı başlıklarla tutmak için Clean Code'a dayanan bir katalog ve kurallar.**

Katalog bir kez yazılır; her projede yalnız doldurulur. Projeye özgü düğümler eklenebilir, ama kataloğun ana başlıklarının dışına çıkılmaz.

## Ne var?

- `catalog/`: Kaygı kataloğunun md düğümleri. Repo yalnız md tutar; kod yok.
- `rules.md`: Bir projenin kaygı ağacını kurma, doğrulama ve güncel tutma kuralları.
- `AGENTS.md`: Bu repoda çalışan ajanlar için kurallar.
- `decision.md`: Açık işler.

## Kurulum

1. [knowledge-bank](https://github.com/saadettinBerber/knowledge-bank#kurulum) içindeki adımlarla `kb` aracını kur.
2. Repoyu indir ve kataloğu `catalog` adıyla banka olarak bağla:

   ```bash
   git clone https://github.com/saadettinBerber/clean-software-concerns.git
   mkdir -p ~/.local/share/knowledge-bank
   ln -s "$PWD/clean-software-concerns/catalog" ~/.local/share/knowledge-bank/catalog
   ```

## Kullanım

Her dizinden:

```bash
kb catalog top                         # en çok dayanılan başlıklar
kb catalog dependents error-handling   # bu başlığa dayananlar
kb catalog render                      # catalog/html/ yeniden üretilir
```

`catalog/html/` git'te izlenmez ve elle düzenlenmez.

Bir projenin kaygıları ayrı bir bankadır; `rules.md`'ye göre kurulur ve aynı komutlarla sorgulanır. Bankanın `index.md`'si `x-repo` ile kod deposunu gösterirse `render` kod yollarının ve test adlarının hâlâ var olduğunu denetler, `kb <banka> stale` da kodu değişen düğümleri bulur.

## Lisans

MIT
