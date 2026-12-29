# Gök Salıncağı — Birinci Şahıs 360° Salıncak Oyunu

**Gök Salıncağı**, baharda renkli bir Akdeniz/Ege sahil kasabasında geçen, **52 metre** yükseklikteki dev A-direklere bağlı **50 metre** sarkaç uzunluğuna sahip birinci şahıs (first-person) **360°** salıncak oyunudur. Tüm 3D modeller ve materyaller hazır asset kullanılmadan **Unity C# (`AssetFactory.BuildAll`)** ile prosedürel olarak üretilip `com.unity.cloud.gltfast` kullanılarak senkron GLB formatında dışa aktarılmıştır.

---

## Klasör Yapısı

- `unity/` — Unity (`6000.7.1f1`) prosedürel low-poly 3D model ve materyal üretim projesi (`Assets/Editor/AssetFactory.cs`)
- `web/` — Vite + TypeScript + Three.js oyunu ve Playwright otomatik doğrulama testleri
  - `web/public/models/` — Unity tarafından üretilen 21 adet `.glb` modeli

---

## Üretilen 3D Modeller (`1 birim = 1 metre`)

`AssetFactory.BuildAll` aşağıdaki **21 adet** low-poly modeli düz renkli materyallerle üretip `web/public/models/` dizinine aktarır:

- **Oyuncu:** `player_torso.glb` (gövde), `player_leg.glb` (eklemli bacak), `player_shoe.glb` (ayakkabı), `player_arm.glb` (eklemli kol), `player_hand.glb` (zinciri kavrayan el)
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

### 3. Oynanış

- **Basılı Tut (Dokunmatik ekran / Fare sol tuş / `Boşluk` tuşu):** Geriye yaslan ve bacaklarını ileri uzat.
- **Bırak:** Öne eğil ve bacaklarını geriye topla.
- **Zamanlama:**
  - **İleri giderken basılı tutmak** ve **geri giderken bırakmak** salıncağa hız kazandırır.
  - Ters zamanlama hızınızı azaltır.
  - İyi zamanlamayla yaklaşık **45–52 saniye** içinde **102 metre** tepe noktasını aşarak tam **360°** tur atabilirsiniz!
- **Arayüz:** Yuvarlak SVG açı kadranı, anlık yükseklik (`m`), hız (`km/sa`), tam turda `"360°"` kutlaması, tur sayacı, **`Tekrar`** sıfırlama düğmesi, **`Ses`** aç/kapa ve **`Oto`** (otomatik oynama test modu) düğmesi.

### 4. Otomatik Oynama Test Modu ve Playwright Doğrulaması

Oyunu doğrudan otomatik oynayan test modunda açmak için:

- `http://localhost:5173/?autoplay=1` (veya üst menüdeki **`Oto`** düğmesi)

Playwright uçtan uca doğrulama testini çalıştırmak (21 GLB yüklemesini kontrol eder, baş aşağı `180°` anının dikey ekran görüntüsünü `web/test-screenshots/02-bas-asagi-180.png` olarak kaydeder ve `360°` tam tur kutlamasını doğrular):

```powershell
cd web
npm run test:e2e
```
