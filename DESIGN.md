# DESIGN.md — Ömer Külhancı Web Kimliği

Bu belge, `kulhanciomer/omerkulhanci` (ana bağlantı merkezi) ve `kulhanciomer/omer-cizimler` (Çizimler & Fikirler galerisi) projelerinin ortak görsel dilini, renk/tipografi standartlarını ve yapay zekâ kodlama ajanlarının (Antigravity, Claude Code, Codex) uyması gereken tasarım sınırlarını tanımlar.

## 1. Tasarım Felsefesi ve Atmosfer
- **Tema:** Gece editoryal / kozmik dinginlik. Koyu zemin üzerinde yalnızca eserlerin ve tipografinin öne çıktığı, süssüz ama karakterli bir atmosfer.
- **Ana Sayfa İmza Öğeleri (`omerkulhanci`):** Üstte mor-altın radyal ışık hüzmesi, yavaş akan iki katmanlı yıldız alanı (`#stars`, `#stars2`) ve dönen konik gradyan haleli **ÖK** monogramı. Bu hareketli arka plan sakin bir atmosfer sağlar; ön plandaki metin ve kartlarla yarışmaz.
- **Galeri İmza Öğeleri (`omer-cizimler`):** Çizimlerin doğal en-boy oranını koruyan kırpmasız **Duvar (Masonry)** ve tıklamadan büyük boyda kaydırarak gezmeyi sağlayan **Odak** modu.

## 2. Renk Paleti ve Tokenlar
| Rol | Değer | Kullanım |
|---|---|---|
| Zemin (Ana Sayfa) | `#111111` | `omerkulhanci` ana arka planı |
| Zemin (Galeri) | `#0a0a0a` | `omer-cizimler` ana arka planı |
| Yüzey / Kart | `#121215` / `#171717` | Kartlar ve kontrol çubukları |
| Birincil Vurgu (Altın) | `#e1bc83` | Aktif durumlar, monogram, hover kenarlığı, odak halkası |
| İkincil Vurgu (Mor) | `#9079b6` | Radyal üst parıltı ve monogram gradyanı |
| Monogram Gradyanı | `linear-gradient(135deg, #e1bc83 0%, #9079b6 100%)` | ÖK amblemi |
| İnce Kenarlık | `rgba(255, 255, 255, 0.07)` | Kart ve ayırıcı çizgiler |
| Hover Kenarlığı | `rgba(225, 188, 131, 0.45)` | Etkileşimli kart vurgusu |
| Birincil Metin | `#f8fafc` / `#f3f4f6` | Başlıklar ve ana bağlantılar |
| İkincil Metin | `#a1a1aa` | Açıklamalar ve pasif sekmeler |
| Meta / Alt Bilgi | `#71717a` | Sayaçlar, tarih etiketleri ve telif |

## 3. Tipografi
- **Başlıklar ve Monogram:** `'Playfair Display', Georgia, serif`
- **Arayüz, Kontroller ve Gövde:** `'Inter', -apple-system, BlinkMacSystemFont, sans-serif`
- **Sayfa Sayaçları ve Teknik Etiketler:** Monospace (`font-mono`), `tabular-nums`

## 4. Bileşen ve Etkileşim Kuralları
- **Kırpma Yasağı (Galeri):** Çizimler `aspect-square` + `object-cover` ile kesilmez; `width: 100%; height: auto;` ile kendi doğal oranında sergilenir.
- **Az Tıklama İlkesi:** Kullanıcı galeriyi tek tek kart açmadan gezebilmelidir (Masonry Duvar + tek sütunlu Odak modu; Lightbox içinde mobilde dokunmatik swipe, masaüstünde klavye okları ve `1.65x` yakınlaştırma).
- **Erişilebilirlik:** Tüm etkileşimli öğelerde `:focus-visible` için `2px solid #e1bc83` odak halkası bulunur; `@media (prefers-reduced-motion: reduce)` ile animasyonlar otomatik olarak sıfırlanır.

## 5. Sıfır-Bakım ve Teknik Sınırlar (Ajanlar İçin)
- **Build Adımı Yok:** Her iki repo da doğrudan GitHub Pages üzerinde çalışan tekil `index.html` yapısındadır. React/Vite/npm gibi derleme zinciri veya harici ağır 3D kütüphane eklenmez.
- **Otomasyon Sözleşmesi (`omer-cizimler`):** `update_gallery.py` betiği `index.html` içindeki `const drawingList = [...];` ve `const photoList = [...];` bloklarını düzenli ifade (regex) ile günceller. Bu değişken adları ve dizi formatı kesinlikle değiştirilmez.
- **Sıfır Manuel Veri:** Eser başlığı veya sabit vitrin listesi elle tutulmaz; dönem bilgisi klasör yolundaki `YYYYMM` kalıbından otomatik türetilir.
