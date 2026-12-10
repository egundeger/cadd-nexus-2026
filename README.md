# Bir molekülün yolculuğu: Bilgisayar Destekli İlaç Tasarımı Atölyesi

Eczacılık lisans öğrencileri için 60 dakikalık, karma düzeyli (modelleme altyapısı
olan ve olmayan) bir bilgisayar destekli ilaç tasarımı (CADD) atölyesinin materyali.

Atölye **NEXUS Sempozyumu-II** kapsamında hazırlanmıştır
(10 Aralık 2026, İstanbul Sağlık ve Teknoloji Üniversitesi).

**Yazar:** Dr. Öğr. Üyesi Ersin Gündeğer, İSTÜN Eczacılık Fakültesi, Hesaplamalı Biyokimya Grubu (CoBiG)

**Atölye sayfası:** https://egundeger.github.io/cadd-nexus-2026/

## İçerik

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Atölyenin yürütme sayfası. Tek dosyadır, kurulum gerektirmez. Bölüm süreleri, hoca notları, ileri notlar, sınıf etkinlikleri, 3B görselleştirmeler ve APA kaynakça içerir. |
| `cadd_atolye_defteri.ipynb` | Colab defteri (43 hücre): protonasyon durumu, "beşler kuralı" tanımları, konformasyonel örnekleme, kristal suyu ve AutoDock Vina ile baştan sona çalıştırılabilir bir yerleştirme (docking) bölümü. |
| `cadd_atolye_sunum.pptx` | 38 slaytlık görselli sunum. Yürütme sayfasının yerine geçmez, onu projeksiyon için destekler. [İndir](https://github.com/egundeger/cadd-nexus-2026/raw/main/cadd_atolye_sunum.pptx) |

Atölyenin ana fikri: *CADD molekül bulma işi değil, neyi denemeyeceğimize erkenden
karar verme işidir.* Docking skoru bağlanma afinitesi olarak okunmaz.

## Sayfayı çevrimdışı kullanmak

`index.html` dosyasını indirip tarayıcıda açmanız yeterlidir. 3B görüntüleyiciler
sayfaya gömülü bir canvas çizicisiyle çalışır, koordinatlar dosyanın içindedir ve
harici bir kütüphane (CDN) gerekmez. İnternet yoksa yalnızca yazı tipleri
(Google Fonts) sistem yazı tiplerine düşer.

## Colab defterini açmak

1. Şu bağlantıya tıklayın:
   [Colab'da aç](https://colab.research.google.com/github/egundeger/cadd-nexus-2026/blob/main/cadd_atolye_defteri.ipynb)
2. Bir Google hesabıyla giriş yapın. Kendi kopyanız için **Dosya → Drive'a kopya kaydet**.
3. İlk hücreyi (kurulum) çalıştırın. AutoDock Vina ve Python paketleri kurulur;
   ücretsiz Colab'da tipik olarak birkaç dakika sürer.
4. Hücreleri sırayla çalıştırın. Defter iki modda kullanılabilir: *gösterim*
   (hoca çalıştırır) ve *uygulama* (öğrenci kendi çalıştırır).

Defter yapıları (1HVR, 1HXB) doğrudan RCSB PDB'den çeker ve 3B görüntüleyiciler
tarayıcıda çizilir, bu yüzden internet bağlantısı gerekir.

## Yazılım ve sürümler

| Yazılım | Sürüm | Kullanım |
|---|---|---|
Defterin tamamı 10 Aralık 2026'da ücretsiz Colab'da hatasız çalıştırıldı. O
çalıştırmadaki sürümler:

| Yazılım | Sürüm | Kullanım |
|---|---|---|
| Python | 3.13 (Colab varsayılanı) | Defter çekirdeği |
| RDKit | 2026.09.3 | Tanımlayıcılar, ETKDGv3 konformer üretimi, MMFF |
| AutoDock Vina | 1.2.5 (apt ile derlenmiş hâli) | Yerleştirme (docking) |
| Open Babel | 3.1.0 | Dosya biçimi dönüşümleri, PDBQT hazırlığı |
| gemmi | 0.7.5 | Yapı dosyalarının okunması |
| spyRMSD | PyPI'deki güncel sürüm | Poz RMSD'si (simetriyi dikkate alır) |
| py3Dmol | 3.0.0 | Defterde 3B görüntüleme |
| pandas, NumPy | Colab'daki sürüm | Tablolar ve hesaplar |

Kurulum hücresi sürüm sabitlemez; kullanılan sürümleri hücre çıktısında
yazdırır. Defterdeki bütün rastgelelik tek bir tohuma (`TOHUM = 42`) bağlıdır.

Sayfadaki konformer koordinatları RDKit ETKDGv3 ile sabit tohumla üretilip
MMFF ile iyileştirilmiştir. HIV-1 proteaz kapak suyu ölçümleri 1HVR ve 1HXB
mmCIF dosyalarından hesaplanmıştır; ayrıntılar ve sınırlılıklar sayfada yazılıdır.

## Lisans önerisi

Depoya henüz bir lisans dosyası eklenmedi. Öneri:

- **Metin ve öğretim materyali:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.tr)
  (atıf yapılarak serbestçe kullanılabilir ve uyarlanabilir).
- **Kod (defter hücreleri ve sayfadaki çizici):** [MIT](https://opensource.org/license/mit).
- **NEXUS Sempozyumu logosu** bu lisansların dışındadır; hakları düzenleyicilere aittir.

Defterde kullanılan yazılımlar kendi lisanslarıyla gelir (AutoDock Vina: Apache-2.0,
RDKit: BSD-3-Clause, Open Babel: GPL-2.0). Bunlar depodaki materyale değil,
kendi dağıtımlarına uygulanır.

Kaynaklardaki bulgular, ilgili yayınların kendi lisanslarına tabidir; sayfada
APA biçiminde DOI'leriyle verilmiştir.

## Atıf

Gündeğer, E. (2026). *Bir molekülün yolculuğu: Bilgisayar destekli ilaç tasarımı
atölyesi* [Öğretim materyali]. İSTÜN Eczacılık Fakültesi, CoBiG.
https://github.com/egundeger/cadd-nexus-2026

Materyal yapay zekâ desteğiyle hazırlanmış ve öğretim üyesi tarafından denetlenmiştir.
