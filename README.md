# Türkiye Mutfak Atlası — Açık Veri Seti

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24582576.svg)](https://doi.org/10.5281/zenodo.24582576)

**81 ilin yöresel yemekleri: 655 yemek, 971 il–yemek kaydı, 99 malzeme işareti.**
*Regional cuisine of Turkey's 81 provinces: 655 dishes, 971 province–dish records, 99 ingredient flags. (English summary below.)*

Bu veri seti, [whattowants.com](https://whattowants.com/) sitesindeki il il yöresel yemek
derlemesinin yapılandırılmış hâlidir. Verinin görselleştirilmiş analizi:
**[Türkiye Mutfak Atlası](https://whattowants.com/yiyecek-onerileri/turkiye-mutfak-atlasi/)**.

Sürüm 1.0.0 · 27 Kasım 2026 · Lisans: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.tr)

## Atıf

> whattowants.com. (2026). *Türkiye Mutfak Atlası: 81 ilin yöresel yemekleri veri seti* (Sürüm 1.0.0) [Veri seti]. https://doi.org/10.5281/zenodo.24582576

Kullanırken kaynak olarak hem DOI'yi hem de
https://whattowants.com/yiyecek-onerileri/turkiye-mutfak-atlasi/ adresini gösterin.

## Dosyalar

| Dosya | İçerik |
|---|---|
| `data/kayitlar.csv` | Her satır bir il–yemek kaydı (971 satır) |
| `data/malzeme_matrisi.csv` | Her kayıt için 99 malzemenin var (1) / yok (0) işareti |
| `data/malzeme_sozlugu.csv` | Malzeme işaretlerinin tanımı: grup, ad, eşleşme deseni |
| `data/bolge_ozeti_yuzde.csv` | Her malzemenin 7 bölgede ve Türkiye genelinde kayıtların yüzde kaçında geçtiği |

Tüm dosyalar UTF-8, virgülle ayrılmış CSV'dir.

### `kayitlar.csv` alanları

| Alan | Açıklama |
|---|---|
| `kayit_id` | `il_kodu--yemek` biçiminde tekil kimlik |
| `yemek` | Yemeğin ortak adı |
| `yemek_adi_ilde` | O ilde kullanılan ad (bölgesel adlandırma farkları için) |
| `il`, `il_kodu` | İl adı ve ASCII kodu |
| `bolge` | Coğrafi bölge (7 bölge) |
| `il_sayisi` | Bu yemeğin derlemede kaç ilde yer aldığı (1 = yalnız bu ilde) |
| `porsiyon` | Tarifin porsiyonu |
| `sure`, `sure_dk` | Hazırlık + pişirme süresi; dakika karşılığı (gün/hafta süren bekletmeli tariflerde boş) |
| `kcal_porsiyon` | Porsiyon başına yaklaşık kalori |
| `malzeme_sayisi`, `malzemeler` | Malzeme listesi (` \| ` ile ayrılmış) |
| `aci` | Tarifte herhangi bir acı biber (pul biber, isot, Maraş/Antep biberi, kırmızı toz biber…) var mı |
| `il_yemek_sayfasi` | İlin yöresel yemekler sayfası |
| `tarif_sayfasi` | Ayrıntılı tarif sayfası (varsa) |

## Kayıt sayıları

| Bölge | Kayıt |
|---|---|
| Marmara | 132 |
| Ege | 96 |
| Akdeniz | 96 |
| İç Anadolu | 156 |
| Karadeniz | 216 |
| Doğu Anadolu | 168 |
| Güneydoğu Anadolu | 107 |
| **Toplam** | **971** |

## Öne çıkan bulgular

- Yemeklerin **%80'i (524/655) yalnız tek ilde** kayıtlı.
- Kayıtların **%34'ünde** acı biber var. En yüksek oran Akdeniz'de (%44,8), en düşük Marmara'da (%22,0).
- Tereyağı Doğu Anadolu (%73,2), İç Anadolu (%70,5) ve Karadeniz (%68,1) kayıtlarının çoğunda geçiyor.
  Zeytinyağı en çok Ege'de (%22,9), en az Doğu Anadolu'da (%1,2).
- Bulgur ve pirinç en yüksek oranla Güneydoğu Anadolu'da (%17,8 ve %22,4).

## Yöntem ve sınırlar

- Kayıtlar, whattowants.com'un il yöresel yemek sayfalarında yer alan yemekler için derlenen
  tariflerden oluşur. Her il sayfası, bilgilerin karşılaştırılabileceği resmî kaynakları listeler
  (il kültür ve turizm müdürlüğü, Türk Patent Coğrafi İşaret Portalı, Kültür ve Turizm Bakanlığı
  Araştırma ve Eğitim Genel Müdürlüğü, Tarım ve Orman Bakanlığı).
- Malzeme işaretleri, malzeme metni Türkçe karakterlerden arındırılıp küçük harfe çevrildikten sonra
  `malzeme_sozlugu.csv`'deki desenlerle eşleştirilerek otomatik hesaplanır.
- Derleme, illerin bütün mutfağını kapsamaz. Yüzdeler bu derlemeyi tanımlar; bir bölgenin
  mutfağının tamamı hakkında kesin ölçü değildir.
- Süre ve kalori yaklaşık değerlerdir.
- Tariflerin yapılış adımları ve açıklama metinleri veri setinde yoktur; bunlar sitedeki tarif sayfalarındadır.

## Lisans

[Creative Commons Atıf 4.0 Uluslararası (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.tr).
Kaynak göstermek koşuluyla ticari kullanım dahil serbestçe kullanabilir, dönüştürebilir ve paylaşabilirsiniz.

---

## English summary

A structured dataset of regional dishes from all 81 provinces of Turkey: 655 dishes, 971 province–dish
records, with region, servings, time, approximate calories, ingredient lists and 99 binary ingredient
flags. Visual analysis: [Türkiye Mutfak Atlası](https://whattowants.com/yiyecek-onerileri/turkiye-mutfak-atlasi/).
Field names are Turkish; see the table above. Licensed CC BY 4.0. Please cite the DOI and link to
whattowants.com.

> whattowants.com. (2026). *Türkiye Mutfak Atlası: Regional cuisine dataset of Turkey's 81 provinces* (Version 1.0.0) [Data set]. https://doi.org/10.5281/zenodo.24582576
