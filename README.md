# mypdfbook

İnternetten indirdiğin kitap PDF'lerini metne dönüştürüp gerçek bir kitap gibi okuyan web uygulaması.
Kitaplar ve notlar yalnızca bu cihazda (tarayıcının IndexedDB'sinde) saklanır.

## Ekran görüntüleri

![Çift sayfa okuma: PDF metne dönüştürülüp kitap gibi dizilmiş](docs/screenshots/okuma-cift-sayfa.png)

| Kitaplık | Aa paneli (görünüm ayarları) |
|:---:|:---:|
| ![Kitaplık ekranı](docs/screenshots/kitaplik.png) | ![Tema, yazı tipi, punto ve kenar ayarları](docs/screenshots/gorunum-ayarlari.png) |
| **Koyu tema** | **Telefonda tek sayfa** |
| ![Koyu temada çift sayfa](docs/screenshots/koyu-tema.png) | <img src="docs/screenshots/telefon.png" width="220" alt="Telefonda koyu tema, tek sayfa"> |

### Okuma modları ve araçlar

| Hızlı okuma (RSVP) | Hızlı okuma (cümle cümle) | Sesli okuma |
|:---:|:---:|:---:|
| <img src="docs/screenshots/hizli-okuma-rsvp.png" width="280" alt="Kelimeler tek tek, odak harfi vurgulu"> | <img src="docs/screenshots/hizli-okuma-cumle.png" width="280" alt="Okunan cümle açık, kalanı soluk"> | <img src="docs/screenshots/sesli-okuma.png" width="280" alt="Okunan cümle vurgulu, hız ve ses seçimi"> |
| Kelime kelime, 200–800 kelime/dk, yavaş başlama | Süreli ya da kelime/dk hızında cümle vurgusu | Okunan cümle vurgulanır, sayfa kendiliğinden çevrilir |
| **Odak modu** | **Kitap içinde arama** | **Kalem ve fosforlu kalem** |
| <img src="docs/screenshots/odak-modu.png" width="280" alt="Odaktaki satırlar dışı karartılır"> | <img src="docs/screenshots/arama.png" width="280" alt="Arama sonuçları bölüm ve sayfa bilgisiyle"> | <img src="docs/screenshots/kalem-fosforlu.png" width="280" alt="Fosforlu kalemle işaretlenmiş satırlar ve yuvarlak içine alınmış kelime"> |
| Kelime penceresi ya da cümle dışını karartır | Sonuçlar bölüme göre gruplu, sayfa numaralı | Fosforlu kalem, kalem, silgi ve not |
| **İçindekiler** | **Yer imleri** | **Orijinal sayfa** |
| <img src="docs/screenshots/icindekiler.png" width="280" alt="Bölüm listesi"> | <img src="docs/screenshots/yer-imleri.png" width="280" alt="Yer imleri listesi"> | <img src="docs/screenshots/orijinal-sayfa.png" width="280" alt="PDF'in aslı"> |
| Bölümler PDF'ten çıkarılır | Köşeye dokunarak ya da B tuşuyla eklenir | PDF'in aslına tek dokunuşla geçiş |
| **Kaldığın yerden devam** | **İstatistikler ve hedefler** | **Telefonda hızlı okuma** |
| <img src="docs/screenshots/kaldigin-yerden.png" width="280" alt="Kitaplıkta devam kartı"> | <img src="docs/screenshots/istatistikler.png" width="280" alt="Yıllık hedef ve günlük okuma"> | <img src="docs/screenshots/telefon-hizli-okuma.png" width="150" alt="Telefonda RSVP"> |
| İlerleme yüzdesiyle devam kartı | Günlük okuma süresi ve yıllık kitap hedefi | Aynı modlar dar ekranda da çalışır |

## Okuma

- Metin ekrana göre sayfalara bölünür. Ekran yatay ve yeterince genişse (iPad yatay) kitap çift sayfa açılır.
- **Sayfa çevirme:**
  - sağ/sol kenara dokunma; ortaya dokunmak menüyü açar;
  - kaydırma ya da köşeden çekme;
  - ←/→, PageUp/PageDown, Boşluk;
  - isteğe bağlı alt düğmeler.
- **Esc** ya da **M** menüyü açıp kapatır.
- **Aa** paneli:
  - tema, yazı tipi, punto, satır aralığı, kenar boşluğu, hizalama, heceleme, tek/çift sayfa;
  - çevirme efekti: kıvrılan sayfa, slayt, efektsiz.

  Ayar değişince okunan yer korunur.

- **☰** içindekiler; **Orijinal sayfa** PDF'in aslını gösterir.
- Sayfalama, kitap ve ayar başına cihazda saklanır; kitap yeniden açılınca ölçülmeden gelir.

## Çalıştırma

```bash
pnpm install      # bağımlılıklar + pdf.js varlıkları (public/pdfjs)
pnpm dev          # http://localhost:5173
pnpm dev:ipad     # HTTPS + yerel ağ: iPad'den https://<bilgisayarın-ip>:5173 (sertifika uyarısını kabul et)
```

## Test

```bash
pnpm test         # birim + dönüştürücü testleri (Node, gerçek PDF'lerle)
pnpm exec playwright install chromium webkit   # tarayıcı ve uçtan uca testler için bir kez
pnpm test:browser # sayfalayıcı testleri (Vitest tarayıcı kipi: Chromium + WebKit, gerçek yazı tipleriyle)
pnpm e2e          # uçtan uca testler (masaüstü Chrome, iPad WebKit, Pixel); 5174 portu boş olmalı
pnpm typecheck
pnpm lint
```

## Dönüştürücüyü gerçek bir kitapla denemek

```bash
pnpm convert "C:\Kitaplar\kitap.pdf"          # okunabilir döküm
pnpm convert "C:\Kitaplar\kitap.pdf" --json   # ham çıktı
```

## Kıvrılan sayfa kütüphanesi (page-flip) yaması

`page-flip` 2.0.7 `patches/page-flip@2.0.7.patch` ile yamalıdır (`pnpm install` uygular):

- Program içinden çağrılan `flipNext`/`flipPrev`, "tıklamayla çevirme kapalı" ayarına takılmaz. Yamasız hâlde dikey görünümde geri çevirme çalışmıyordu.
- Dikey görünümde sürüklenen sayfa, köşe sayfanın ortasını geçince çevrilir.

Yamayı değiştirmek için `pnpm patch page-flip@2.0.7` kullanılır. `dist/js/page-flip.module.js` düzenlenir, ardından `pnpm patch-commit <klasör>` çalıştırılır.

## Test PDF'lerini yeniden üretmek

```bash
pnpm exec playwright install chromium
pnpm fixtures
```

## Yapı

| Klasör             | İçerik                                                    |
| ------------------ | --------------------------------------------------------- |
| `src/app`          | uygulama kabuğu, rotalar, tema                            |
| `src/convert`      | PDF → metin dönüştürücü (DOM'suz, saf TypeScript)         |
| `src/pdf`          | pdf.js bağdaştırıcıları                                   |
| `src/db`           | IndexedDB şeması (Dexie)                                  |
| `src/import`       | içe aktarma akışı                                         |
| `src/library`      | kütüphane ekranı                                          |
| `src/layout`       | tipografi, sayfa kutusu, sayfalayıcı, sayfalama önbelleği |
| `src/reader`       | okuma ekranı, sayfa çevirme motorları, ayarlar paneli     |
| `scripts`          | fixture üretici, dönüşüm dökümü, pdf.js varlıkları        |
| `tests`, `e2e`     | birim testleri (Vitest) ve uçtan uca testler (Playwright) |
| `docs/superpowers` | tasarım ve uygulama planları                              |
