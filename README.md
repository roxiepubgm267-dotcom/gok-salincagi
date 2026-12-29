# Gök Salıncağı — Birinci Şahıs 360° Salıncak Oyunu

**Gök Salıncağı**, baharda renkli bir Akdeniz/Ege sahil kasabasında geçen, **52 metre** yükseklikteki dev A-direklere bağlı **50 metre** sarkaç uzunluğuna sahip birinci şahıs (first-person) **360°** salıncak oyunudur. Tüm 3D modeller ve materyaller hazır asset kullanılmadan **Unity C# (`AssetFactory.BuildAll`)** ile prosedürel olarak üretilip `com.unity.cloud.gltfast` kullanılarak senkron GLB formatında dışa aktarılmıştır.

---

## Klasör Yapısı

- `unity/` — Unity (`6000.7.1f1`) prosedürel low-poly 3D model ve materyal üretim projesi (`Assets/Editor/AssetFactory.cs`)
- `web/` — Vite + TypeScript + Three.js oyunu ve Playwright otomatik doğrulama testleri
  - `web/public/models/` — Unity tarafından üretilen 22 adet `.glb` modeli

---

## Üretilen 3D Modeller (`1 birim = 1 metre`)

`AssetFactory.BuildAll` aşağıdaki **22 adet** low-poly modeli düz renkli materyallerle üretip `web/public/models/` dizinine aktarır:

- **Oyuncu:** `player_head.glb` (şapkalı ve güneş gözlüklü baş — Dron modunda görünür), `player_torso.glb` (gövde), `player_leg.glb` (eklemli bacak), `player_shoe.glb` (ayakkabı), `player_arm.glb` (eklemli kol), `player_hand.glb` (zinciri kavrayan el)
- **Salıncak:** `chain_link.glb` (zincir halkası), `swing_seat.glb` (koltuk), `a_frame.glb` (52 m renkli A-direkler)
- **Zemin:** `grass_strip.glb` (çiçekli çim şerit), `sand_area.glb` (kum alanı)
- **4 Bahar Ağacı:** `tree_cherry.glb` (pembe çiçekli kiraz/erguvan), `tree_jacaranda.glb` (mor çiçekli jakaranda), `tree_citrus.glb` (çiçekli narenciye), `tree_pine.glb` (sahil fıstık çamı)
- **5 Kiremit Çatılı Ev:** `house_1.glb`, `house_2.glb`, `house_3.glb`, `house_4.glb`, `house_5.glb`
- **Ulaşım:** `road_segment.glb` (kaldırımlı sahil yolu), `car.glb` (sahil arabası)

---

## Çalıştırma Adımları

### 1. (İsteğe Bağlı) 3D Modelleri Unity ile Yeniden Üretme

Modeller halihazırda `web/public/models/` klasöründe üretilmiş durumdadır. Sıfırdan tekrar üretmek için proje kök dizininde (`gok-salincagi/`) şu komutu çalıştırın:

```powershell
& "C:\Program Files\Unity\Hub\Editor\6000.7.1f1\Editor\Unity.exe" -batchmode -quit -projectPath unity -executeMethod AssetFactory.BuildAll -logFile unity.log
```

### 2. Web Oyununu Geliştirme Modunda Başlatma

```powershell
cd web
npm install
npm run dev
```

Tarayıcıda `http://localhost:5173` adresini açın (mobil dikey ekran öncelikli tasarlanmıştır).

### 3. Oynanış, Serbest Bakış, PlayStation Kolu ve VR

- **Salınma (Dokunmatik / Fare / Klavye):**
  - **Basılı Tut (`Boşluk` tuşu, ekran veya alttaki durum kapsülü):** Geriye yaslan ve bacaklarını ileri uzat.
  - **Bırak:** Öne eğil ve bacaklarını geriye topla.
  - **İleri giderken basılı tutmak** ve **geri giderken bırakmak** salıncağa hız kazandırır; iyi zamanlamayla **~48 saniyede** 102 m tepe noktasını aşarak tam **360°** tur atabilirsiniz.
- **Kaydırarak Etrafa Bakma (360° Serbest Bakış):**
  - Parmağınızı veya fareyi ekranda **kaydırarak** (veya klavyede `WASD` / `Yön Tuşları` ile) sağa-sola, yukarıdaki 52 m A-direklere ve aşağıdaki sahil kasabasına serbestçe bakabilirsiniz.
  - **`Bakışı Sıfırla`** düğmesi (veya `C` tuşu) kamerayı tekrar ileri merkeze hizalar.
- **PlayStation (DualSense / DualShock 4) Kol Desteği:**
  - **`✕` (Çarpı) / `R2` / `L2` / `▢`:** Basılı tut = Geriye yaslan, Bırak = Öne eğil
  - **Sağ Analog Çubuk (`R-Stick`) / D-Pad:** Etrafa bakma (`R3`: Bakışı sıfırla)
  - **`△` (Üçgen) / `Options`:** Tekrar (Sıfırla) • **`◯` (Yuvarlak):** Otomatik mod • **`L1`:** Ses aç/kapa
  - Yüksek hızda rüzgar ve `360°` tam turda **DualSense / DualShock titreşim (haptics)** geri bildirimi.
- **VR Desteği (WebXR & Stereo VR):**
  - Üst menüdeki **`VR`** düğmesi WebXR destekli VR başlıklarda (Quest, Pico, PCVR vb.) doğal **`immersive-vr`** oturumunu, başlık bağlı olmayan telefon ve bilgisayarlarda ise **Çift Göz Stereo VR + Jiroskop / Kaydırma Bakışı** ve zincirler arasında 3B sanal kokpit göstergesini başlatır.
- **Dron Modu (Kendini İzle & Kasabayı Serbestçe Gez):**
  - Üstteki **`Dron`** düğmesi (klavyede `V`, PlayStation kolunda `R1`) üçüncü şahıs sinematik dron kamerasını açar.
  - **`Odak: Kendini İzle` (`F` / `R3`):** Salıncakta 360° dönen karakterinizi dışarıdan otomatik takip ederken etrafında uçabilirsiniz.
  - **`Odak: Serbest Gez` (veya ekranı kaydırma):** Sahil kasabası, çiçekli ağaçlar, evler, arabalar, deniz ve adalar üzerinde tam serbest uçuş sağlar (`WASD` / mobil uçuş çubuğu / `L-Stick` ile hareket, `E/Q` / `▲ Yüksel` `▼ Alçal` / `R2-L2` ile irtifa, `Shift` / `⚡ Hızlı` / `L3` ile hızlı uçuş, **`Yanıma Gel`** ile salıncağın yanına ışınlanma).

### 4. Otomatik Oynama Test Modu ve Playwright Doğrulaması

Oyunu doğrudan otomatik oynayan test modunda açmak için:

- `http://localhost:5173/?autoplay=1` (veya üst menüdeki **`Oto`** düğmesi)

Playwright uçtan uca doğrulama testini çalıştırmak (21 GLB yüklemesini kontrol eder, baş aşağı `180°` anının dikey ekran görüntüsünü `web/test-screenshots/02-bas-asagi-180.png` olarak kaydeder ve `360°` tam tur kutlamasını doğrular):

```powershell
cd web
npm run test:e2e
```
