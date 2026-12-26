<p align="center"><img src="res/batteryhub.png" width="112" alt="TrayHub icon"></p>

<h1 align="center">TrayHub v1.0.0</h1>

<p align="center">
<b>Ultra-lightweight Rust peripheral battery &amp; live hardware monitor for Windows.</b><br>
Track your wireless mouse, headset, keyboard, controller, CPU, GPU, RAM, disk health &amp; network speed<br>
right on your taskbar and in a calm, glass-layered desktop dashboard.
</p>

<p align="center">
<a href="https://github.com/fth2745/TrayHub/releases/latest"><img src="https://img.shields.io/badge/release-v1.0.0-7FA8D6?logo=github" alt="Release v1.0.0"></a>
<img src="https://img.shields.io/badge/written%20in-Rust-dea584?logo=rust" alt="Written in Rust">
<img src="https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6?logo=windows" alt="Windows 10/11">
<img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="GPL-3.0">
</p>

---

> [!IMPORTANT]
> **TrayHub** is a customized, rebranded build based on [BatteryHub v3.0](https://github.com/ferloom/Wireless-Device-Battery-Monitor) (Rust recode by `ferloom`, originally inspired by [krisgfx9/Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor)) integrated with hardware telemetry monitoring inspired by **TrayHardwareMonitor**. All original copyrights, protocols, and GPL-3.0 licensing are preserved and credited below.

---

## İçindekiler / Contents

- [Özellikler / Features](#özellikler--features)
- [İndirme ve Kurulum / Download & Install](#indirme-ve-kurulum--download--install)
- [Donanım İzleme / Hardware Monitor](#donanım-izleme--hardware-monitor)
- [Arayüz ve Tasarım Dili / Calm Depth & Liquid Glass](#arayüz-ve-tasarım-dili--calm-depth--liquid-glass)
- [Görev Çubuğu Okunabilirlik Modları / SensorStyle](#görev-çubuğu-okunabilirlik-modları--sensorstyle)
- [Derleme / Building from Source](#derleme--building-from-source)
- [Teknik Notlar ve Güncelleme Politikası](#teknik-notlar-ve-güncelleme-politikası)
- [Atıflar ve Lisans / Credits & License](#atıflar-ve-lisans--credits--license)

---

## Özellikler / Features

### Kablosuz Cihaz Pil İzleme (Wireless Peripheral Battery)
- **Doğrudan görev çubuğunda** canlı pil yüzdesi, halka veya çubuk göstergeleri (fare, kulaklık, klavye, oyun kolu, kulaklık + kutu/L-R).
- **Sıfır ek yük / hafif bellek kullanımı:** Rust + native Win32/GDI mimarisiyle arka planda minimal RAM/CPU tüketimi.
- **Akıllı pil analizi:** Son 24 saat / 3 gün / 7 gün / 30 gün grafikleri, eksik aralıklarda uydurma eğri olmadan gerçek boşluk gösterimi, ortalama pil ömrü, kalan süre ve şarj/boşalma hızı hesaplamaları.
- **Mouse / Klavye / Kulaklık yapılandırması:** Desteklenen cihazlarda DPI aşamaları, polling rate, lift-off distance, uyku süresi, ANC/şeffaflık ve RGB kontrolleri.
- **Çoklu dil desteği:** Türkçe ve İngilizce dahil **23 yerleşik dil paketi** (`lang/*.txt`).

### Canlı Donanım İzleme (Hardware Monitor — `Components` Add-on)
- **Sensörler:** CPU toplam & çekirdek yükleri, CPU sıcaklığı, RAM kullanımı, GPU yükü / VRAM / sıcaklığı, ağ indirme/yükleme hızı, disk sıcaklık ve sağlık (S.M.A.R.T.) verileri.
- **Anlık Min / Maks / Ort takibi**, arama/filtreleme ve tek tıkla sıfırlama.
- **İşlemler ve Diskler:** En çok CPU ve RAM tüketen süreçlerin arka plan thread'iyle (`ProcWorker`) arayüzü kilitlemeden taranması, korumalı Windows süreçlerini engelleyen güvenli **Görevi Sonlandır** (`terminate_verified`), NVMe/SATA disk S.M.A.R.T. durumu.
- **Seans Kaydı & CSV Dışa Aktarım:** Oturum başlat/durdur, süre + CPU/GPU min/ort/maks + tepe RAM/VRAM özeti ve CSV olarak kaydetme.
- **Donanım Alarmları:** CPU sıcaklığı, GPU sıcaklığı, disk sıcaklığı ve düşük SSD ömrü kuralları; bekleme/soğuma süresi, ses ve tam ekranda susturma.
- **Entegre Ayarlar Sekmesi:** `Donanım → Ayarlar` sekmesi `addons::widget::manifest()` üzerinden **Eklentiler → Bileşenler** ile aynı ortak depoyu kullanır ve her zaman senkron kalır.

### Tasarım ve Kullanıcı Deneyimi
- **2-Zone "Calm Depth" Yerleşimi:** Tam boy sol sidebar (`TrayHub` marka başlığı, `Cihazlarım`, `Eklentiler`, `Donanım`, `Testler`, `Görev çubuğum`, `Geçmiş`, `Yapılandır`, sabit `Hızlı tur ›` + ayarlar dişlisi) ve sadeleştirilmiş sağ çalışma alanı.
- **Apple Liquid Glass Yüzeyleri:** Tek katmanlı pencere arka planı, yönlü `1px` `specular_rim` ışık kırılması, dikey gradyanlı `liquid_card` bileşeni ve `1px` hairline ayırıcılar.
- **`ui-moments` İlhamlı Mikro-Etkileşimler:**
  - Doğal yay eğrisi (`ease_spring`)
  - **Ink Switch** (açıp kapatırken sıvı damla gibi yatay esneyen anahtar topuzu)
  - Yumuşatılmış sekme, liste ve baskı geçişleri (`motion.rs`)
  - **Copy Button** anlık onay geri bildirimi (`Tanılamayı kopyala` → ✓)
- **Yazı Tipi Seçici (`UiFont`) & Netlik:** `Segoe UI Variable`, `Segoe UI`, `Cascadia Mono`, `Consolas`, `Calibri`, `Verdana`, `Arial` seçenekleri ve `CLEARTYPE_NATURAL_QUALITY` metin keskinliği.
- **Görev Çubuğu Konum Senkronu:** `Widget konumu` (`Solda` / `Sağda` / `Simgelerin yanında` / `Simgelerden önce`) değiştiğinde elle serbest bırakılmamış (`SIDE_FREE`) sensör şeritleri de cihazlarla birlikte hareket eder.

---

## İndirme ve Kurulum / Download & Install

[**Releases → v1.0.0**](https://github.com/fth2745/TrayHub/releases/tag/v1.0.0) sayfasından uygun dosyayı indirin:

| Dosya | Açıklama |
|---|---|
| `TrayHub-Setup-v1.0.0.exe` | Windows x64 kurulum sihirbazı (yönetici izni gerektirmez, kullanıcı bazlı kurulum) |
| `batteryhub-taskbar.exe` | Taşınabilir ana uygulama |
| `batteryhub-json.exe` | JSON çıktı/CLI aracı |
| `BatteryHub-Components-Addon-x64.dll` | Güncel donanım izleme eklentisi |
| `SHA256SUMS.txt` | Dosya doğrulama özetleri |

> [!TIP]
> Tam görsel keskinlik için ilk açılışta **Ayarlar → Görünüm → Ölçek** ayarını **%100** olarak seçin.

---

## Görev Çubuğu Okunabilirlik Modları (`SensorStyle`)

**Donanım → Ayarlar → Sensör görünümü** üzerinden 4 farklı gösterim seçilebilir:

| Mod | Görünüm |
|---|---|
| **Sadece ikon (`0`)** | Kompakt klasik görünüm (`1%`, `45 °C`, `32%`) |
| **Ayrı ikonlar (`1`, varsayılan)** | Kullanımda CPU/GPU ikonu + `%`; sıcaklıklarda **termometre ikonu** + altında **`CPU` / `GPU` / `SSD`** etiketi |
| **Etiketli (`2`)** | Tüm sensörlerde satır içi kısa etiket (`CPU 1%`, `CPU 45°C`, `RAM 32%`, `GPU 1%`, `GPU 31°C`, `SSD 44°C`) |
| **İki satır (`3`)** | Tüm sensörlerde üstte etiket / altta değer |

---

## Donanım İzleme / Hardware Monitor

Donanım sekmesine sol menüdeki **Donanım** öğesinden ulaşılır:

1. **Sensörler:** Canlı tablo, kategori bazında gruplanmış `12px` kartlar, `%` ve `°C` için satır içi seviye çubukları, arama kutusu ve görev çubuğuna sabitleme (`pin`).
2. **İşlemler ve Diskler:** NVMe/SATA disk S.M.A.R.T. sağlığı, arka plan thread'li en çok CPU/RAM tüketen süreç listesi ve güvenli görev sonlandırma.
3. **Alarmlar:** Sesli uyarı, tam ekranda susturma ve eşik / süre / soğuma ayarlı 4 alarm kuralı.
4. **Ayarlar:** `Eklentiler → Bileşenler` ile %100 senkron dinamik ayarlar, `Sensör görünümü`, sıcaklık birimi, kırmızı eşik, disk yenileme aralığı, CPU sıcaklık sürücüsü (kur/kaldır) ve 7 görev çubuğu widget anahtarı.

---

## Derleme / Building from Source

Gereksinimler: **Windows 10/11**, **Rust (MSVC toolchain)** (`x86_64-pc-windows-msvc`).

```powershell
# 1. Resmi eklentileri derle ve SHA-256 özetlerini ortam değişkenlerine al
foreach ($a in @("music", "microphone", "components")) {
    cargo build --release --manifest-path "addons\$a\Cargo.toml" --target x86_64-pc-windows-msvc --target-dir target\addons
    $h = (Get-FileHash "target\addons\x86_64-pc-windows-msvc\release\batteryhub_addon_$a.dll" -Algorithm SHA256).Hash.ToLower()
    Set-Item "env:BH_ADDON_SHA_$($a.ToUpper())" $h
}

# 2. Ana ikilileri derle (eklenti SHA özetleri gömülür)
cargo build --release --locked --bins

# 3. Kurulum dosyasını derle
$env:BH_PAYLOAD_DIR = "$PWD\target\release"
Copy-Item "target\addons\x86_64-pc-windows-msvc\release\batteryhub_addon_components.dll" "$env:BH_PAYLOAD_DIR\BatteryHub-Components-Addon-x64.dll" -Force
cargo build --release --locked --manifest-path installer\Cargo.toml
```

### Testleri Çalıştırma

```powershell
cargo test --release --locked --bin batteryhub-taskbar -- drawn::
cargo test --release --locked --lib -- dashboard:: gui:: update:: addons::tests::
cargo test --release --manifest-path addons\components\Cargo.toml
```

---

## Teknik Notlar ve Güncelleme Politikası

- **Otomatik Güncelleme Kontrolü (Gölgelenmiş):** Bu sürümde dış GitHub güncelleme kontrolleri (`src/update.rs::UPDATES_DISABLED`, `src/addons.rs::ADDON_UPDATES_DISABLED`, `check_for_updates`) yerel/paketlenmiş bileşenleri korumak amacıyla kapatılmıştır. İstenirse bu bayraklar `false` yapılarak yeniden açılabilir.
- **Paketlenmiş DLL Koruması:** `src/addons.rs::is_bundled()`, exe yanında bulunan yerel DLL'in SHA-256 özetiyle eşleşen kurulu eklentinin üzerine uzak sürüm yazılmasını önler.
- **Deadlock & Performans Düzeltmeleri:**
  - `drawn::readings()` ve `drawn::shown()` kilit kapsamları ayrıldı (`WIDGETS`/`OWN` AB-BA deadlock giderildi + regresyon testi eklendi).
  - `openmouse::with_bound` ve `xbox_headset` kilitleri I/O dışına çıkarıldı.
  - Donanım paneli `SendMessageTimeoutW` süresi `250 ms`'ye düşürüldü, `watch` sinyali `3 sn` aralığa çekildi, süreç taraması `ProcWorker` arka plan thread'ine taşındı ve `gui::set_ui_font()` gereksiz GDI işlemlerine karşı önbelleklendi.
- **Uyumluluk:** Mevcut ayarların, geçmişin ve IPC sözleşmesinin bozulmaması için iç crate adı (`batteryhub`), pencere sınıfları ve kayıt defteri yolları korunmuştur; tüm kullanıcıya görünen etiketler **TrayHub** olarak güncellenmiştir.

---

## Atıflar ve Lisans / Credits & License

- **Orijinal Rust uygulaması:** [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) (BatteryHub v3.0)
- **Orijinal C++ projesi & protokoller:** [krisgfx9/Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor)
- **Animasyon ilhamı:** [guanmo-ai/ui-moments](https://guanmo-ai.github.io/ui-moments/) (MIT)
- **Lisans:** [GPL-3.0](LICENSE) — Özgür yazılımdır, her zaman ücretsizdir.

---

## Referans / Reference

Bu proje aşağıdaki açık kaynak çalışmalara dayanmakta ve onlardan ilham almaktadır:

- **BatteryHub v3.0 (Rust):** [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) — Ana mimari, görev çubuğu widget sistemi ve cihaz sürücüleri.
- **Wireless Device Battery Monitor (C++):** [krisgfx9/Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor) — Orijinal fikir, görev çubuğu görünümü ve protokol keşifleri.
- **UI Moments:** [guanmo-ai/ui-moments](https://guanmo-ai.github.io/ui-moments/) (MIT) — Mikro-etkileşim ve animasyon ilhamı.
