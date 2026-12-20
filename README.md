# Staj ve İş İlanı Panosu

**Ad Soyad:** Elyesa Omer Celik  
**Canlı Site (GitHub Pages):** https://elyesaomer.github.io/webtek-ilan-panosu/

## Yapılan Adımlar

- **Adım 0 – Depo ve Yayın:** `webtek-ilan-panosu` adında herkese açık GitHub deposu oluşturdum, ilk `index.html` dosyasını ekleyip GitHub Pages yayını için ayarladım.
- **Adım 1 – Anlamsal İskelet:** Sayfanın temel yapısını `header`, `nav`, `main`, `section` ve `footer` etiketleriyle kurdum; ilanlar bölümü için `#durum` ve `#ilanlar` öğelerini ekledim.
- **Adım 2 – Başvuru Formu:** Gerekli alanları ve HTML5 doğrulama kurallarını (e-posta, telefon deseni, URL, seçim kutusu ve onay kutusu) içeren `#basvuru` formunu oluşturdum. `form.js` dosyasında form gönderilince sayfanın yenilenmesini engelleyip onay mesajı gösterdim ve formu sıfırladım.
- **Adım 3 – Tema:** `stil.css` dosyasını oluşturup sayfaya bağladım. `:root` içinde kendi renk tonumla `--ton` ve `--ana` değişkenlerini tanımlayarak sayfanın renklerini ve temel yazı düzenini ayarladım.
- **Adım 4 – Duyarlı İlan Izgarası:** İlan kartlarının telefonda tek sütun, geniş ekranda birden fazla sütun olması için CSS Grid (`repeat(auto-fit, minmax(260px, 1fr))`) kullandım ve menüyü yatay hâle getirdim.
- **Adım 5 – İlanları Veriden Üretmek:** `ilanlar.json` ve `app.js` dosyalarını projeye ekledim, `ilanlar.json` içine kendi uydurduğum iki yeni ilan (9 ve 10 numaralı) yazdım. `app.js` içindeki boşlukları doldurup HTTP hata kontrolünü ve JSON okuma kısmını tamamladım.
- **Adım 6 – Süzgeç ve Arama:** İlan listesinin üstüne alan seçimi (`#alan`) ve arama kutusu (`#arama`) ekledim. İkisinin birlikte çalışıp pozisyon ve firma adında büyük/küçük harf fark etmeden süzme yapmasını sağladım.
- **Adım 7 – Başvuracaklarım:** Her ilanın altına listeye ekleme/çıkarma düğmesi (`.basvur`) ve üst kısma sayaç (`#liste-sayisi`) koydum. Seçilen ilanların numaralarını `localStorage` içinde `basvuracaklarim` anahtarıyla dizi olarak sakladım ve `#ilanlar` üzerinde tek tıklama dinleyicisi kullandım.
- **Adım 8 – Modüllere Bölmek:** Veri çekme işini ayrı bir `veri.js` dosyasına alıp `export` ettim. `app.js` içinde `./veri.js` yolundan `import` ederek kullandım ve `index.html` tarafında betiği `type="module"` olarak bağladım.

## Yapay Zeka Kullanımı

Ödev boyunca takıldığım yerlerde (özellikle CSS Grid yerleşimi, `fetch` hata kontrolü, `localStorage` veri dönüşümü ve ES modülleri) konuları daha iyi anlamak, yazdığım kodları kontrol etmek ve ödev kurallarına göre eksik kalıp kalmadığını gözden geçirmek için google'ın yapay zeka araçlarından yararlandım.
