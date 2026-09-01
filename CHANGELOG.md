# Changelog

Adıgece (`ady`) ve Kabartayca (`kbd`) klavye düzeninin sürüm geçmişi.
Biçim [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), sürümleme
[Semantic Versioning](https://semver.org/) izler.

Kullanıcının yazdığı karakteri ya da tuş konumunu değiştiren her madde
⚠ **Çıktıyı etkiler** işaretini taşır.

---

## [1.2.1] — 2026-08-22

DOI: [10.5281/zenodo.22216982](https://doi.org/10.5281/zenodo.22216982)

Bu, deponun ilk yayımlanan sürümüdür ve **Windows** içindir. Önceki sürümler yalnızca
kişisel web sitesi üzerinden dağıtılmıştı. macOS sürümü için aşağıya bakınız.

### Changed
- ⚠ **Çıktıyı etkiler** — Kesme işareti `'` (U+0027) AltGr+ц konumundan **Shift+2**
  konumuna alındı.
- ⚠ **Çıktıyı etkiler** — Çift tırnak `"` (U+0022) Shift+2 konumundan **AltGr+ц**
  konumuna alındı.

### Fixed
- Klavye tanımındaki `Adgyhe` yazım hatası `Adyghe` olarak düzeltildi.
- Klavye adındaki fazladan tire kaldırıldı (`ady-kbd-` → `ady-kbd`); kurulan dosya adları
  artık `ady-kbd.dll` ve `ady-kbd_*.msi` biçimindedir.
- `.klc` kaynağındaki `VERSION` alanı `1.0` yerine `1.2.1` olarak güncellendi.

### Added
- Depo iskeleti: `README.md`, `CHANGELOG.md`, `CITATION.cff`, `.zenodo.json`.
- `windows/INSTALL.txt`: tek dosyada üç dilde (İngilizce, Türkçe, Rusça) adım adım kurulum
  talimatı. Aynı dosya indirilen paketin içinde de bulunur.
- `windows/source/`: MSKLC `.klc` kaynak dosyası. Düzenin doğruluk kaynağı budur.
- Kurulum dosyaları (`.msi`, `.dll`, `setup.exe`) depo ağacında tutulmaz; yalnızca GitHub
  **Releases** üzerinden dağıtılır. Böylece indirme sayısı tek bir yerden izlenebilir.
- `images/`: sürüme ait beş katman görseli (temel, Shift, Caps Lock, AltGr, Ctrl).
- `LICENSE`: Creative Commons Attribution 4.0 International (CC BY 4.0).

---

## macOS sürümü hakkında

macOS düzeni 2018'de yüksek lisans tezi ekinde bir kez yayımlandı. 2019 (1.1) ve 2025 (1.2)
sürümlerinde Windows'a eklenen dört karakter macOS sürümüne hiç işlenmedi; dahası paloçka
iki platformda farklı tuşlara düşmüştü. İki platform zamanla birbirinden saptı.

1.2.1 için macOS düzeni yeniden hazırlandı ve Windows kaynağıyla tuş tuş hizalandı. Sınama
sırasında macOS'a özgü, henüz kapatılmamış sorunlar çıktı. Eksik bir paketi dağıtmaktansa
çalışmayı tamamlamayı tercih ediyoruz; macOS paketi hazır olduğunda bu depoya ayrı bir
sürüm olarak eklenecek ve burada belgelenecektir.

---

## Depo öncesi sürüm geçmişi

Aşağıdaki sürümlerin kurulum dosyaları depoda tutulmamaktadır; yalnızca güncel sürüm
yayımlanır. Geçmiş, izlenebilirlik için kayda geçirilmiştir.

### Windows

#### [1.2] — 2025-06-27
- ⚠ **Çıktıyı etkiler** — `'` (U+0027 APOSTROPHE) = AltGr+ц eklendi
- ⚠ **Çıktıyı etkiler** — `` ` `` (U+0060 GRAVE ACCENT) = AltGr+х eklendi

#### [1.1] — 2019-10-06
- ⚠ **Çıktıyı etkiler** — `«` (U+00AB) = AltGr+я eklendi
- ⚠ **Çıktıyı etkiler** — `»` (U+00BB) = AltGr+ч eklendi

#### [1.0] — 2018-07-04
İlk yayın. Yüksek lisans tezi ekinde Windows ve macOS sürümleri birlikte dağıtıldı.

### macOS

#### [1.0] — 2018-07-04
İlk ve tek sürüm. Ukelele ile hazırlandı, `.dmg` olarak dağıtıldı. Bu depoda tutulmuyor.
