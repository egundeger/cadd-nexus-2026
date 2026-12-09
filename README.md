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
| `cadd_atolye_defteri.ipynb` | Ligand ve yapı hazırlığı bölümünü çalıştırılabilir hale getiren Colab defteri: protonasyon durumu, "beşler kuralı" tanımları, konformasyonel örnekleme, kristal suyu. |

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
3. İlk hücreyi (kurulum) çalıştırın. Ücretsiz Colab'da tipik olarak 30-60 saniye sürer.
4. Hücreleri sırayla çalıştırın. Defter iki modda kullanılabilir: *gösterim*
   (hoca çalıştırır, ~10 dk) ve *uygulama* (öğrenci kendi çalıştırır).

D bölümündeki py3Dmol görüntüleri yapıları (1HVR, 1HXB) doğrudan RCSB PDB'den
çeker, bu yüzden internet bağlantısı gerekir.

## Yazılım ve sürümler

| Yazılım | Sürüm | Kullanım |
|---|---|---|
| Python | 3 (Colab varsayılanı) | Defter çekirdeği |
| RDKit | 2026.09.3 (bu sürümle test edildi) | Tanımlayıcılar, ETKDGv3 konformer üretimi, MMFF |
| py3Dmol | 3.0.0 (PyPI'deki güncel sürüm) | Defterde 3B görüntüleme |
| pandas, NumPy | Colab'daki sürüm | Tablolar ve RMSD hesapları |

Kurulum hücresi sürüm sabitlemez (`%pip install rdkit py3Dmol`); kullanılan
sürümler hücre çıktısında yazdırılır. Tekrarlanabilirlik için sürümleri
sabitlemek isterseniz: `%pip install rdkit==2026.9.3 py3Dmol==3.0.0`.

Sayfadaki konformer koordinatları RDKit ETKDGv3 ile sabit tohumla üretilip
MMFF ile iyileştirilmiştir. HIV-1 proteaz kapak suyu ölçümleri 1HVR ve 1HXB
mmCIF dosyalarından hesaplanmıştır; ayrıntılar ve sınırlılıklar sayfada yazılıdır.

## Lisans önerisi

Depoya henüz bir lisans dosyası eklenmedi. Öneri:

- **Metin ve öğretim materyali:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.tr)
  (atıf yapılarak serbestçe kullanılabilir ve uyarlanabilir).
- **Kod (defter hücreleri ve sayfadaki çizici):** [MIT](https://opensource.org/license/mit).
- **NEXUS Sempozyumu logosu** bu lisansların dışındadır; hakları düzenleyicilere aittir.

Kaynaklardaki bulgular, ilgili yayınların kendi lisanslarına tabidir; sayfada
APA biçiminde DOI'leriyle verilmiştir.

## Atıf

Gündeğer, E. (2026). *Bir molekülün yolculuğu: Bilgisayar destekli ilaç tasarımı
atölyesi* [Öğretim materyali]. İSTÜN Eczacılık Fakültesi, CoBiG.
https://github.com/egundeger/cadd-nexus-2026

Materyal yapay zekâ desteğiyle hazırlanmış ve öğretim üyesi tarafından denetlenmiştir.
