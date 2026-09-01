[English](README.md) · **Türkçe** · [Русский](README.ru.md)

# Adyghe & Kabardian (ady, kbd) Keyboards

**Adıgece (`ady`) ve Kabartayca (`kbd`) için Kiril tabanlı klavye düzeni.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22216981.svg)](https://doi.org/10.5281/zenodo.22216981)

Güncel sürüm: **1.2.1** (22 Ağustos 2026) — Windows

macOS sürümü hazırlanmaktadır; bkz. [macOS](#macos).

---

## Neden bu klavye?

Adıge yazı sisteminin en ayırt edici harfi olan **paloçka**, standart Rus klavyesinde
kodlanmamıştır ve Windows'un Rusça için kullandığı Windows-1251 kod sayfasında da yer almaz.
Bu yüzden yazarlar onun yerine görünüşte benzeyen karakterleri kullanır — ve kod sayfası,
paloçkanın kendisini içermediği hâlde bu benzerlerin **tamamını** içerir:

| Yazılan | Kod noktası | CP1251 | Sonuç |
|---|---|---|---|
| `I` | U+0049 Latin büyük I | var | metin aranamaz, makine işleyemez |
| `l` | U+006C Latin küçük l | var | aynı |
| `1` | U+0031 rakam bir | var | aynı |
| `І` | U+0406 Ukrayna Kiril İ | var | aynı |
| **`Ӏ`** | **U+04C0 Cyrillic Letter Palochka** | **yok** | ✅ doğru |
| **`ӏ`** | **U+04CF Cyrillic Small Letter Palochka** | **yok** | ✅ doğru |

Bu düzen doğru kod noktalarını üretir. Yazdığınız metin arama motorlarında bulunabilir,
sözlüklerde eşleşir ve dil modelleri için eğitim verisi olarak kullanılabilir.

---

## Kurulum

**Kısaca:** paketi [Releases](https://github.com/nemerko/circassian-keyboards/releases/latest) sayfasından indirip açın, `setup.exe` çalıştırın,
bilgisayarı yeniden başlatın, görev çubuğundaki dil simgesinden **Rusça → ady-kbd** seçin.

Ayrıntılı, adım adım talimat tek bir dosyada, **İngilizce, Türkçe ve Rusça** olarak sırayla
yer almaktadır: [`windows/INSTALL.txt`](windows/INSTALL.txt)

### Hazır paket

Kurulum dosyaları ve talimat bir arada, `Adyghe-Kabardian-Keyboard-Windows-v1.2.1.zip`
adıyla [Releases](https://github.com/nemerko/circassian-keyboards/releases/latest)
sayfasından indirilebilir.

Paketin içinde `setup.exe`, MSI paketleri, DLL'ler ve `INSTALL.txt` bulunur.

---

## Tuş düzeni

Düzen, standart Rusça ЙЦУКЕН dizilimini temel alır ve üzerine iki katman ekler.

**Paloçka tuşu:** Enter'ın solundaki `\` tuşu (`OEM_5`).
Normalde `ӏ`, Shift ile `Ӏ` üretir. Caps Lock bu tuşta harf gibi davranır.

**Kesme işareti** (`'`) **Shift+2** konumundadır.

**AltGr katmanı** — Rusça dizilimde bulunmayan, Türkçe ve İngilizce metinde gereken işaretler:

| Tuş | AltGr | Tuş | AltGr |
|---|---|---|---|
| `1` | `>` | `2` | `£` |
| `3` | `#` | `4` | `$` |
| `5` | `½` | `6` | `&` |
| `7` | `{` | `8` | `[` |
| `9` | `]` | `0` | `}` |
| `-` | `\` | `=` | `\|` |
| `й` | `@` | `ц` | `"` |
| `у` | `€` | `к` | `₽` |
| `е` | `₺` | `х` | `` ` `` |
| `ъ` | `~` | `ё` | `<` |
| `\` | `/` | `я` | `«` |
| `ч` | `»` | | |

### Katman görselleri

`images/` klasöründe her katmanın tuş haritası bulunmaktadır:

| Görsel | Katman |
|---|---|
| [`ady-kbd-v1.2.1-base.jpg`](images/ady-kbd-v1.2.1-base.jpg) | Temel |
| [`ady-kbd-v1.2.1-shift.jpg`](images/ady-kbd-v1.2.1-shift.jpg) | Shift |
| [`ady-kbd-v1.2.1-capslock.jpg`](images/ady-kbd-v1.2.1-capslock.jpg) | Caps Lock |
| [`ady-kbd-v1.2.1-altgr.jpg`](images/ady-kbd-v1.2.1-altgr.jpg) | AltGr |
| [`ady-kbd-v1.2.1-ctrl.jpg`](images/ady-kbd-v1.2.1-ctrl.jpg) | Ctrl |

---

## Kaynak dosya

Düzenin doğruluk kaynağı, Microsoft Keyboard Layout Creator (MSKLC) ile düzenlenen
tek bir metin dosyasıdır:

```
windows/source/ady-kbd-keyboard-v1.2.1.klc
```

Kurulum paketleri (`.msi`, `.dll`, `setup.exe`) bu dosyadan MSKLC ile üretilir. Düzende
değişiklik yapmak isteyen herkes bu dosyadan başlamalıdır.

---

## Sürüm geçmişi

Sürümleme [Semantic Versioning](https://semver.org/) izler.

### 1.2.1 — 22 Ağustos 2026 *(güncel)*

Deponun ilk yayımlanan sürümü. Önceki sürümler yalnızca kişisel web sitesi üzerinden
dağıtılmıştı.

- Kesme işareti `'` (U+0027) AltGr+ц → **Shift+2** konumuna alındı
- Çift tırnak `"` (U+0022) Shift+2 → **AltGr+ц** konumuna alındı
- Klavye tanımındaki `Adgyhe` yazım hatası düzeltildi
- Klavye adındaki fazladan tire kaldırıldı (`ady-kbd-` → `ady-kbd`)

### 1.2 — 27 Haziran 2025
- `'` (U+0027) = AltGr+ц eklendi
- `` ` `` (U+0060) = AltGr+х eklendi

### 1.1 — 6 Ekim 2019
- `«` (U+00AB) = AltGr+я eklendi
- `»` (U+00BB) = AltGr+ч eklendi

### 1.0 — 4 Temmuz 2018
İlk yayın. Yüksek lisans tezi ekinde dağıtıldı.

Ayrıntılı kayıt: [CHANGELOG.md](CHANGELOG.md).

Depoda yalnızca güncel sürümün kurulum dosyaları tutulur.

---

## Desteklenen sistemler

Windows 7, 8, 10 ve 11 üzerinde sınandı. Daha eski sürümlerde (XP, Vista) çalışması
beklenir ancak sınanmamıştır. i386, amd64, ia64 ve wow64 mimarileri için ayrı MSI
paketleri bulunmaktadır.

---

## macOS

macOS sürümü 2018'de yüksek lisans tezi ekinde bir kez yayımlanmıştı; sonraki sürümlerde
Windows'a eklenen karakterler ona hiç işlenmedi ve iki platform zamanla birbirinden saptı.

Düzen, 1.2.1 için macOS'ta yeniden hazırlandı ve Windows kaynağıyla tuş tuş hizalandı.
Ancak sınama sırasında macOS'a özgü, henüz kapatılmamış sorunlar çıktı. Yayımlanmamış bir
klavyeyi eksik hâliyle dağıtmaktansa çalışmayı tamamlamayı tercih ediyoruz; macOS paketi
hazır olduğunda bu depoya ayrı bir sürüm olarak eklenecektir.

Mac kullanıcısı olup sınamaya katkı vermek isterseniz bir issue açabilirsiniz.

---

## Bilinen kısıt: dil kaydı

Windows'ta bu düzen, klavye listesinde **Rusça altında** görünür — Adıgece ya da Kabartayca
altında değil.

Nedeni araçta değil, işletim sistemindedir. Microsoft Keyboard Layout Creator, bir klavye
düzenine yalnızca Windows'un yerel veritabanında hâlihazırda tanımlı olan dillerden birinin
atanmasına izin verir. Adıgece ve Kabartayca bu veritabanında bulunmadığından düzen zorunlu
olarak `ru-RU` yereli altında kaydedilmiştir. Bu seçim aynı zamanda varsayılan kod sayfasını
Windows-1251 olarak sabitler ve paloçka o kod sayfasında yer almaz. Düzen Unicode çıktı
ürettiği için bu, paloçkanın yazılmasını engellemez; yalnızca Unicode desteklemeyen çok eski
uygulamalarda sorun çıkarabilir.

**Kurulumdan sonra klavyeyi Rusça dilinin altında arayın.**

Kalıcı çözüm, dillerin işletim sistemlerinin yerel listelerine asıl kaynağından girmesidir.
Adıgece ve Kabartayca Unicode CLDR deposuna eklenmiş olup CLDR 49 ile yayımlanması
beklenmektedir.

Bu gerekli bir adımdır ama yeterli değildir. CLDR, Unicode Konsorsiyumu'nun veri deposudur;
Windows kendi NLS yerel veritabanını ayrı tutar ve onu kendi takvimiyle günceller. `ady` ve
`kbd` Windows'un yerel listesinde göründüğünde düzen, `ru-RU` yerine `ady-RU` ile yeniden
derlenebilecek ve kendi dilinin altında listelenecektir. O güne kadar aracın kabul ettiği tek
değer `ru-RU`'dur.

Windows'a özgü bir ara çözüm olarak Microsoft Locale Builder ile ek yerel (supplemental
locale) tanımlanabilir. Bu yol tercih edilmemiştir: ek yereller gerçek bir dil tanımlayıcısı
almaz, kullanılacakları her makineye ayrı ayrı kurulmaları gerekir ve yalnızca tek bir
işletim sistemi ailesinde işe yarar.

---

## Katkı

Hata bildirimi ve öneriler için issue açabilirsiniz. Özellikle şunlar yararlı olur:

- Farklı Windows sürümlerinde kurulum sonuçları
- Eksik ya da yanlış konumlanmış karakter bildirimleri
- macOS sınaması
- Diğer platformlar için düzen talepleri (Linux, Android, iOS)

---

## Atıf

Bu sürüm Zenodo'da arşivlenmiştir ve DOI'ye sahiptir:

- **Concept DOI** — hep en güncel sürüme gider:
  [10.5281/zenodo.22216981](https://doi.org/10.5281/zenodo.22216981)
- **Sürüm 1.2.1**: [10.5281/zenodo.22216982](https://doi.org/10.5281/zenodo.22216982)

Makine okunur künye [CITATION.cff](CITATION.cff) dosyasındadır; GitHub'ın
"Cite this repository" düğmesi onu okur.

## Lisans

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) — kullanabilir,
değiştirebilir, dağıtabilir ve ticari olarak kullanabilirsiniz; tek koşul kaynak
göstermenizdir.

---

Geliştiren: **M. Uğur Nemlioğlu** · [nemerko.org](https://www.nemerko.org/) ·
ORCID [0000-0002-1969-2356](https://orcid.org/0000-0002-1969-2356)
