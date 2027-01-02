<div align="center">
  <img src="https://alihankaradag.github.io/HanOS-Web/hanos_logo.jpg" alt="HanOS Logo" width="140" />
  <h1>HanOS — ESP32-S31 Embedded Linux Desktop OS</h1>
  <p><b>Resmi Dağıtım, Flash / SD Kart İmajları &amp; Kablosuz OTA Güncelleme Merkezi</b></p>
  <p><b>Official Binary Releases, Flash / SD Card Images &amp; Wireless OTA Update Hub</b></p>
  <p>
    <a href="https://alihankaradag.github.io/HanOS-Web/"><b>▶ Canlı Web Simülatörü &amp; Tek Tık Web Flasher</b></a> •
    <a href="https://github.com/alihankaradag/HanOS-Releases/releases/latest"><b>⬇ Son Sürümü İndir (Latest Release)</b></a> •
    <a href="https://github.com/alihankaradag/HanOS-Apps"><b>🧩 HanStore Uygulama Mağazası</b></a>
  </p>
</div>

---

## 🇹🇷 Türkçe

### HanOS Nedir?
**HanOS**, Espressif **ESP32-S31-Korvo-1** (Çift Çekirdek RISC-V 320 MHz, 16 MB Flash, 16 MB Octal PSRAM — yalnızca **10 MB kullanılabilir Linux RAM**) üzerinde **gerçek Linux 7.3.9 (Sv32 MMU)** ve **LVGL 9.6.1** ile geliştirilmiş tam teşekküllü grafik masaüstü işletim sistemidir.

<p align="center">
  <img src="https://alihankaradag.github.io/HanOS-Web/img/fresh_desktop.png" alt="HanOS Temiz Masaüstü" width="48%" />
  <img src="https://alihankaradag.github.io/HanOS-Web/img/fresh_wp_prince.png" alt="HanOS Küçük Prens Duvar Kağıdı" width="48%" />
  <br/>
  <img src="https://alihankaradag.github.io/HanOS-Web/img/fresh_qs.png" alt="HanOS Hızlı Ayarlar" width="48%" />
  <img src="https://alihankaradag.github.io/HanOS-Web/img/fresh_start.png" alt="HanOS Başlat Menüsü" width="48%" />
  <br/>
  <img src="https://alihankaradag.github.io/HanOS-Web/img/fresh_files.png" alt="HanOS Dosyalar" width="48%" />
  <img src="https://alihankaradag.github.io/HanOS-Web/img/fresh_media_istanbul.png" alt="HanOS Medya Oynatıcı" width="48%" />
  <br/>
  <img src="https://alihankaradag.github.io/HanOS-Web/img/fresh_doom.png" alt="HanOS Tam Ekran DOOM" width="48%" />
  <img src="https://alihankaradag.github.io/HanOS-Web/img/fresh_nes_mario.png" alt="HanOS 60 FPS NES" width="48%" />
  <br/>
  <img src="https://alihankaradag.github.io/HanOS-Web/img/fresh_nes_tank.png" alt="HanOS NES Tank 1990" width="48%" />
  <img src="https://alihankaradag.github.io/HanOS-Web/img/fresh_nes_road.png" alt="HanOS NES Road Fighter" width="48%" />
</p>

### ⚡ Öne Çıkan Mühendislik Özellikleri
- **3 Özel Linux Çekirdek Sürücüsü:**
  - **`hanos_ppa.ko`** — ESP32-S31 **PPA 2D/SRM** donanım kompozitörü & **donanım Baseline JPEG çözücüsü (`1.24 ms`)** (**5.6× daha hızlı** masaüstü, `25 FPS` donanım `.avi` video, **800×480** tam ekran DOOM & NES).
  - **`hanos_audio.ko`** — Sıfır ALSA yüküyle paylaşımlı `16 KB` DMA üzerinde tam çift yönlü I2S0 TX+RX + ES8389 motoru: **`+8.0 dB` hoparlör**, canlı dalga formlu **Ses Kaydedici (`+36.5 dB` çift mikrofon)**, 4 fiziksel buton ADC1 ve **Bluetooth 5.4 A2DP Auto-Switch**.
  - **`hanos_cam.ko`** — ESP32-S31 donanımsal **`LCD_CAM` `YUV422→RGB565`** (`hw_conv=4`), kapalıyken **0 KB RAM**, otomatik beyaz dengeli **Pro Kamera** (`IMG_*.jpg` + sesli `VID_*.avi`) ve tıklanabilir hızlı adaptif **Wi-Fi / URL / Metin QR Tarayıcı**.
- **`0.35 sn` Anlık Açılış, `12.8 sn` Soğuk Açılış & `NO SD CARD` Koruması:** Parlayan kırmızı Boğa + gerçek `Montserrat-Medium` Türkçe fontlu tek tip bootloader, çekirdek, `hanos_splashd`, Kilit Ekranı ve Kapatma deneyimi; SD kart yoksa net **`NO SD CARD`** uyarısı gösterir.
- **125 Hz Doğrudan `/dev/fb0` Fare & Boşta `%95 Idle` CPU:** Save-under sprite fare imleciyle **%0 duvar kağıdı yeniden çizimi**, sıfır-`fork` `AF_UNIX` Wi-Fi motoru, evrensel Progressive JPG görüntüleyici ve canlı USB hotplug.
- **Dinamik `.so` Uygulama Mağazası (HanStore):** **800×480 PPA tam ekran DOOM** (klavye + fare + Xbox kontrolcü), 60 FPS 2 kişilik **800×476 NES**, **Minesweeper**, **Tetris**, **LED Control (24 renk RGB)**, **I2C Scan** ve **RemoteDesk**.
- **Modern Obsidyen + Bordo Arayüz:** Kompakt Hızlı Ayarlar (Sistem Tepsisi), Başlat Menüsü, masaüstü & Dosyalar sağ tık menüleri (kısayol ekle/kaldır, kopyala/yapıştır) + QR Ağ Paylaşımı, açılış/kapanış sesleri, 5 özel `800×480` duvar kağıdı, donanım hızlandırmalı 3 modlu Medya Oynatıcı (MP3/WAV/AVI + gerçek 800×480 tam ekran) ve anlık **TR / EN** dil desteği.

### 💿 Sıfırdan Kurulum Kılavuzu (2 Basit Adım)

#### Adım 1 — SPI Flash Yaz (`0x0`)
- **Yöntem A — Tek Tık WebSerial Flasher (Önerilen):**
  1. ESP32-S31 kartını **UART Type-C** portundan PC'ye bağlayın.
  2. Chrome veya Edge'den [HanOS-Web → ⚡ Yükleme](https://alihankaradag.github.io/HanOS-Web/) sekmesini açın.
  3. **⚡ USB Bağla & Otomatik Flaşla** butonuna tıklayıp seri portu seçin — tarayıcı en güncel imajı doğrudan repodan otomatik çekip SHA-256 doğrular ve karta yazar (~60 sn).
- **Yöntem B — Espressif Flash Download Tool:**
  1. [Latest Release](https://github.com/alihankaradag/HanOS-Releases/releases/latest) sayfasından `hanos-esp32s31-flash.bin` dosyasını indirin.
  2. **ChipType:** `ESP32-S31` | **Dosya:** `hanos-esp32s31-flash.bin` | **Adres:** `0x0` | **SPI Mode:** `DIO` | **Flash Size:** `16MB` | **Baud:** `921600` → **START**.

#### Adım 2 — Rufus ile MicroSD Kart Hazırlama
1. [Latest Release](https://github.com/alihankaradag/HanOS-Releases/releases/latest) sayfasından `hanos-sdcard-v2.18.0.img.xz` (~60 MB) dosyasını ve [Rufus](https://rufus.ie/) aracını indirin.
2. En az 2 GB MicroSD kartı PC'ye takın (adaptörün yanındaki `LOCK` mandalının açık olduğundan emin olun).
3. Rufus'ta **SEÇ** → `hanos-sdcard-v2.18.0.img.xz` dosyasını seçin (Rufus `.xz` arşivini otomatik açar).
4. **BAŞLAT**'a basın; *"Çoklu disk bölümü algılandı"* uyarısında **OK** deyin (~30 sn).
5. MicroSD kartı ESP32-S31'e takıp güç verin — **HanOS** masaüstü açılır!

#### Sonraki Güncellemeler (Kablosuz OTA)
Cihazda **Ayarlar → Güncellemeler → Denetle → Yükle** adımıyla SHA-256 doğrulamalı ve otomatik geri alma korumalı güncellemeleri (çekirdek `.ko` sürücüleri dahil) Wi-Fi'dan tek tıkla alabilirsiniz.

### 🚀 Gelecek Sürümlerde Neler Var?
- **📻 İnternet Radyo (Canlı Wi-Fi Akışı)**, **⚡ Slim Linux 7.3.9 Çekirdeği (`+1.5–1.9 MB` RAM)**, **🌐 Taurus Web Tarayıcı**, **🖥 Harici HDMI (Aktif USB 2.0 Adaptör)**, **📡 Hızlı Ayarlar 2. Satır / Dosya Zaman Damgası**, **Game Boy & 2048**.

### ⚖️ Lisans, Donanım & Telif Notu
- **Desteklenen Donanım:** Yalnızca **Espressif ESP32-S31-Korvo-1 V1.1** kartı içindir.
- **Kullanım & Üçüncü Parti Bildirimleri:** Kişisel ve eğitim amaçlı ücretsiz kullanıma açıktır ([LICENSE](LICENSE), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)). NES görselleri yalnızca uyumluluk testi içindir; dağıtılan paketler ticari ROM içermez.

---

## 🇬🇧 English

### What is HanOS?
**HanOS** is a complete graphical desktop operating system running **real Linux 7.3.9 (RISC-V Sv32 MMU)** and **LVGL 9.6.1** on Espressif **ESP32-S31-Korvo-1** (Dual-Core RISC-V 320 MHz, 16 MB Flash, 16 MB Octal PSRAM — just **10 MB usable Linux RAM**).

### ⚡ Engineering Highlights
- **3 Custom Linux Kernel Drivers:**
  - **`hanos_ppa.ko`** — Hardware **PPA 2D/SRM** compositor & **hardware Baseline JPEG decoder (`1.24 ms`)** (**5.6× faster** UI, locked `25 FPS` `.avi` video, **800×480** fullscreen DOOM & NES).
  - **`hanos_audio.ko`** — Zero-ALSA full-duplex I2S0 TX+RX + ES8389 on a shared `16 KB` DMA ring: **`+8.0 dB` speaker boost**, live-waveform **Voice Recorder (`+36.5 dB` dual-mic)**, SAR ADC1 4-button reader, and **Bluetooth 5.4 A2DP Auto-Switch**.
  - **`hanos_cam.ko`** — ESP32-S31 hardware **`LCD_CAM` `YUV422→RGB565`** (`hw_conv=4`), **0 KB idle RAM**, Auto White Balance **Pro Camera** (`IMG_*.jpg` + audio `VID_*.avi`), and fast adaptive clickable **Wi-Fi / URL / Text QR Scanner**.
- **`0.35s` Instant Splash, `12.8s` Cold Boot & `NO SD CARD` Guard:** Unified glowing crimson Bull + real `Montserrat-Medium` Turkish fonts across Bootloader, Kernel, `hanos_splashd`, Lock Screen, and Shutdown, plus automatic **`NO SD CARD`** recovery screen.
- **125 Hz Direct `/dev/fb0` Cursor & `95% Idle` CPU:** Save-under RGB565 sprite cursor with **0% wallpaper redraws**, zero-`fork` `AF_UNIX` Wi-Fi engine, universal Progressive JPG viewer, and live USB hotplug.
- **Dynamic `.so` App Store (HanStore):** **800×480 PPA fullscreen DOOM** (keyboard + mouse + Xbox gamepad), 60 FPS 2-player **800×476 NES**, **Minesweeper**, **Tetris**, **LED Control (24-color RGB)**, **I2C Scan**, and **RemoteDesk**.
- **Obsidian + Crimson Desktop UX:** Compact Quick Settings tray, categorized Start Menu, Desktop & Files right-click menus (shortcuts, copy/paste) & QR Network Drop, startup/shutdown sounds, 5 custom `800×480` wallpapers, hardware-accelerated 3-mode Media Player (MP3/WAV/AVI + true 800×480 fullscreen), and live **TR / EN** switching.

### 💿 Fresh Install Guide (2 Easy Steps)

#### Step 1 — Flash SPI Memory (`0x0`)
- **Method A — One-Click WebSerial Flasher (Recommended):**
  1. Connect ESP32-S31 via **UART Type-C** to your PC.
  2. Open [HanOS-Web → ⚡ Install](https://alihankaradag.github.io/HanOS-Web/) in Chrome or Edge.
  3. Click **⚡ Connect USB & Auto-Flash** and pick your serial port — the browser automatically fetches the latest firmware from GitHub, verifies SHA-256, and flashes your board (~60s).
- **Method B — Espressif Flash Download Tool:**
  1. Download `hanos-esp32s31-flash.bin` from [Latest Release](https://github.com/alihankaradag/HanOS-Releases/releases/latest).
  2. **ChipType:** `ESP32-S31` | **File:** `hanos-esp32s31-flash.bin` | **Offset:** `0x0` | **SPI Mode:** `DIO` | **Flash Size:** `16MB` | **Baud:** `921600` → **START**.

#### Step 2 — Write MicroSD Card with Rufus
1. Download `hanos-sdcard-v2.18.0.img.xz` (~60 MB) from [Latest Release](https://github.com/alihankaradag/HanOS-Releases/releases/latest) and launch [Rufus](https://rufus.ie/).
2. Insert a MicroSD card (2 GB+, verify physical `LOCK` switch is unlocked).
3. Click **SELECT** → choose `hanos-sdcard-v2.18.0.img.xz` (Rufus decompresses `.xz` automatically).
4. Click **START**; click **OK** if prompted with *"Multiple partitions detected"* (~30s).
5. Insert the MicroSD into ESP32-S31 and power on — **HanOS** boots straight to desktop!

#### Future Updates (Wireless OTA)
Open **Settings → Updates → Check → Install** on the device for SHA-256 verified updates (including kernel `.ko` modules) with automatic crash rollback protection.

### 🚀 Coming Soon
- **📻 Internet Radio (Live Wi-Fi Streaming)**, **⚡ Slim Linux 7.3.9 Kernel (`+1.5–1.9 MB` RAM)**, **🌐 Taurus Web Browser**, **🖥 External HDMI (Active USB 2.0 Adapter)**, **📡 Quick Settings Row 2 / File Timestamps**, and **Game Boy & 2048**.

### ⚖️ License, Hardware & Legal Notice
- **Supported Hardware:** Built specifically for **Espressif ESP32-S31-Korvo-1 V1.1**.
- **License & Notices:** Free for personal & educational use ([LICENSE](LICENSE), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)). NES screenshots demonstrate emulator compatibility only; zero commercial ROMs are distributed.
