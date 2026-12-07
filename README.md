# Metasploit Framework — Saldırı Yeteneklerini Anlamak, Savunmayı Güçlendirmek

Kurulumdan modül anatomisine, tarama bulgularından exploit doğrulamaya, Meterpreter’dan pivoting’e ve tespit mühendisliğine kadar uçtan uca **Türkçe** teknik rehber.

| | |
|---|---|
| **Sürüm** | 1.1 |
| **Tarih** | Aralık 2026 |
| **Dil** | Türkçe |
| **Odak** | Metasploit Framework **6.5.x** (karşılaştırma etiketi: Rapid7 **6.5.9**) |
| **PDF** | [`Metasploit-Framework-Turkce.pdf`](./Metasploit-Framework-Turkce.pdf) |
| **Lisans (kitap metni)** | [AGPL-3.0-only](https://www.gnu.org/licenses/agpl-3.0.html) |
| **Hazırlayan** | [Cuma KURT](https://www.linkedin.com/in/cuma-kurt-34414917/) |

> Bu depo, kitabın Markdown kaynaklarını, derleme betiğini ve üretilmiş PDF’ini içerir. Rapid7 veya Metasploit projesiyle resmî bir bağlantısı, sponsorluğu ya da onayı yoktur.

---

## Yasal ve etik uyarı

Bu kitaptaki teknikler yalnızca **yazılı izin verilmiş sistemlerde**, kapsamı ve kuralları belirlenmiş testlerde ve **eğitim laboratuvarlarında** kullanılmalıdır.

İzinsiz erişim, erişim denemesi, veri okuma/değiştirme veya hizmet aksatma birçok ülkede suçtur. Türkiye’de 5237 sayılı TCK’nın **243.** ve **244.** maddeleri ilgili fiilleri düzenler. Ayrıntılar için kitabın künye bölümüne ve **Bölüm 23 (Hukuk, Etik ve Yönetişim)**’e bakın.

---

## Bu kitap ne sunar?

Metasploit Framework’ü bir “komut listesi” olarak değil, **kanıta dayalı bir çalışma yöntemi** olarak anlatır:

1. **Kanıta dayalı anlatım** — Teknik açıklamalar resmî belgeler ve kaynak kodla ilişkilendirilir; sürüme bağlı iddialar Rapid7’nin 6.5.9 etiketiyle karşılaştırılır.
2. **Basit ve sıralı öğrenme** — Temel kavramlar ilk geçtikleri yerde açıklanır; yeni başlayanlar için sıra önerilir, her bölüm tek başına da okunabilir.
3. **Savunma merkezli bakış** — Her saldırı tekniğinin yanında tespit, sertleştirme ve purple team karşılığı yer alır.

### Kimler için?

- Temel Linux ve ağ bilgisi olan öğrenciler
- SOC analistleri
- Zafiyet yönetimi uzmanları
- Sistem yöneticileri

### Ne beklememelisiniz?

- Metasploit’in yerini tutan bir zafiyet tarayıcısı kılavuzu değildir.
- İzinsiz kullanım veya “yakalanmama” vaadi içermez.
- Tüm konsol çıktıları her kurulumda birebir aynı olmayabilir; temsili örnekler künyede açıklanır.

---

## Hızlı başlangıç

### PDF’i okumak

Hazır PDF deponun kökündedir:

```text
Metasploit-Framework-Turkce.pdf
```

GitHub’da **Releases** veya dosya görünümünden indirebilirsiniz.

### Kaynaktan PDF üretmek

Gereksinimler:

- Python 3
- [Pandoc](https://pandoc.org/)
- [WeasyPrint](https://weasyprint.org/) (`weasyprint` komutu PATH’te olmalı)

```bash
# Depoyu klonlayın
git clone <bu-deponun-urlsi>.git
cd metasploit_framework   # veya klonladığınız dizin adı

# PDF derleyin
python3 build/build.py --out Metasploit-Framework-Turkce.pdf
```

Yalnızca ara HTML üretmek için:

```bash
python3 build/build.py --html-only
```

Derleme, `kitap/icerik.txt` manifestine göre bölümleri birleştirir, `build/style.css` ile biçimlendirir ve WeasyPrint ile PDF yazar.

---

## Depo yapısı

```text
.
├── Metasploit-Framework-Turkce.pdf   # Üretilmiş kitap (PDF)
├── README.md                         # Bu dosya
├── logo.png                          # Kapak / marka görseli
├── build/
│   ├── build.py                      # Markdown → HTML → PDF derleyici
│   └── style.css                     # Baskı stilleri
└── kitap/
    ├── icerik.txt                    # Bölüm sırası (manifest)
    ├── 00-kapak.html                 # Kapak
    ├── 00-kunye.md                   # Künye, lisans, yasal uyarı
    ├── 00-onsoz.md                   # Ön söz
    ├── 01-…41-*.md                   # Ana bölümler
    ├── 43-…46-*.md                   # Ekler A–D
    ├── 47-kolofon.md
    ├── 49-konu-dizini.md
    ├── _kitap.html                   # Derleme ara çıktısı (yeniden üretilir)
    └── gorseller/                    # Kitap içi görseller
```

---

## İçerik haritası

Kitap **41 bölüm**, **yedi ana kısım** ve **dört ek**ten oluşur.

| Kısım | Konu | Bölümler |
|---|---|---|
| **I — Temeller** | Giriş, kurulum, mimari, `msfconsole` | 1–4 |
| **II — Modül sistemi** | Anatomi, türler, payload / stager / handler | 5–7 |
| **III — Keşif ve veri** | Workspace, `db_nmap`, servis keşfi, bulgular | 8–11 |
| **IV — Exploitation ve oturumlar** | Exploit, `msfvenom`, Meterpreter, post, pivot, AD, web | 12–18 |
| **V — Savunma ve yönetişim** | Tespit, sertleştirme, VM, purple team, hukuk | 19–23 |
| **VI — İleri kullanım** | Modül yazımı, RPC / JSON-RPC / MCP, plugin, sorun giderme | 24–27 |
| **VII — Kapsam genişletme** | Encoder/evasion, ağ, kimlik, Windows/Linux, DB, bulut, mobil/IoT, istemci, ileri Meterpreter, yol haritası, sözlük | 28–41 |
| **Ekler** | Komut kitabı, modül dizini, Meterpreter referansı, laboratuvar senaryoları | A–D |

Her bölümün sonunda kaynaklar; çoğunda uygulama kutuları bulunur.

---

## Sürüm ve doğrulama

| Alan | Değer |
|---|---|
| Kitap sürümü | 1.1 (Aralık 2026) |
| Odak Framework | Metasploit Framework 6.5.x |
| Karşılaştırma etiketi | Rapid7 [`6.5.9`](https://github.com/rapid7/metasploit-framework/tree/6.5.9) |
| Etiket commit | `f8175651db7f6bd641398fb64fc7db19471f02ea` |
| İlk baskıda bildirilen ortam | Kali Rolling, `6.5.9-dev` (temsili çıktılar) |

Sürüme bağlı davranış için kendi kurulumunuzun belge ve kaynak koduna başvurun. Modül sayıları ve konsol çıktıları temsili olabilir; `msfconsole --version` ile kendi sürümünüzü kaydedin.

Resmî belgeler: [docs.metasploit.com](https://docs.metasploit.com/)

---

## Örnek laboratuvar adresleri

Kurgusal örneklerde RFC 5737 dokümantasyon ağları kullanılır:

| Rol | Adres | Açıklama |
|---|---|---|
| Saldırgan / test makinesi | `192.0.2.10` | TEST-NET-1 |
| Hedef | `198.51.100.23` | TEST-NET-2 |
| Pivot / ara sistem | `203.0.113.50` | TEST-NET-3 |

Bu adresler internette gerçek bir hedefi temsil etmez.

---

## Katkı

Geri bildirim, yazım düzeltmesi, güncel Framework davranışıyla çelişen noktaların bildirimi ve kaynak iyileştirmeleri memnuniyetle karşılanır.

1. Sorunu veya öneriyi net yazın (bölüm, PDF sayfası veya kaynak dosya yolu varsa ekleyin).
2. Mümkünse Rapid7 belgesi / 6.5.x kaynak kodu bağlantısı verin.
3. Metin değişikliklerinde Türkçe anlatımı ve savunma vurgusunu koruyun.
4. Değişiklikten sonra PDF’i yeniden derleyip temel bölümlerin bozulmadığını kontrol edin.

İletişim: [cuma.kurt@nscsoft.com](mailto:cuma.kurt@nscsoft.com)

---

## Lisans

Bu **kitap metni** (Markdown kaynaklar ve üretilen PDF dahil) **AGPL-3.0-only** altında dağıtılır.

- Tam metin: <https://www.gnu.org/licenses/agpl-3.0.html>
- SPDX: `AGPL-3.0-only`

**Metasploit Framework** yazılımı ayrı bir lisansla (**BSD-3-Clause**) dağıtılır. Bu kitabın AGPL lisansı Framework’ün lisansını değiştirmez; yalnızca kitap içeriğini kapsar. Alıntılanan resmî belgeler ve üçüncü taraf içerikler kendi lisanslarına tabidir.

---

## Bağımsızlık ve markalar

Bu çalışma bağımsız bir eğitim ürünüdür. Rapid7, Inc. veya Metasploit projesiyle resmî bağı yoktur.

“Metasploit”, “Metasploit Framework”, “Meterpreter” ve ilgili adlar ilgili hak sahiplerinin ticari markalarıdır. Kitapta geçen diğer ürün ve hizmet adları kendi sahiplerine aittir.

---

## Teşekkür

Metasploit Framework’ü geliştiren Rapid7 ekibine, modül katkıcılarına, açık belgeleri sürdüren topluluğa ve bu kitabın doğrulanmasında kullanılan açık kaynak araçların geliştiricilerine teşekkürler.
