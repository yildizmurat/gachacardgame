# PROJE: BOŞLUK EFENDİSİ (VOID MASTER) — GELİŞTİRME PLANI (PLAN.MD)

> **Yapay Zeka Asistanı İçin Talimat:** Bu belge, *Boşluk Efendisi* oyununun çekirdek mimarisini, veri yapılarını, oynanış sistemlerini ve faz bazlı uygulama yol haritasını tanımlar. Kod üretirken her sistemi birbirinden gevşek bağlı (decoupled), olay güdümlü (event-driven) ve veri odaklı (data-driven / JSON-ScriptableObject) tasarlayın. Önce çalışan çekirdek döngüyü (MVP) kurun, ardından katmanları ekleyin.

---

## 1. PROJE VİZYONU VE TÜR KİMLİĞİ

* **Yüksek Konsept:** Oyuncu, boyutlararası boşlukta sürüklenen bir sığınağın üzerindeki görünmez **"Efendi"dir**. Dünyamızdan çekilen sıradan insanlar (itfaiyeci, kaynak ustası, acil tıp teknisyeni, borsacı, kasap) birer otonom karakter kartına dönüşür.
* **Hibrit Tür Birleşimi:**
  1. **Sığınak Katmanı (Clicker + Koloni Sim):** Kaynak yönetimi, ritimli demircilik, teşvik panosu, dedikodu ağı ve Kilise kurban mekaniği.
  2. **Keşif Katmanı (Otonom AI + FRP/D&D):** 5 kişilik ekiplerle zindan yarıklarına iniş, d20 zar kontrolleri, kamp/nöbet ve anlatı odaları.
  3. **Müdahale Katmanı (Top-Down Hack-and-Slash + Zar Bükme):** Kriz anlarında tek bir kartın bedenine inip (Avatar) aksiyon kontrolünü ele alma veya Clicker enerjisiyle d20 zarına Avantaj verme.
  4. **Makro Katman (Asenkron PvP / Co-op):** Turbo uzay motorlu korsan gemileriyle baskınlar, vergi/vasallık ekonomisi ve global kurtarma kontratları.
* **Görsel ve Teknik Yaklaşım:** Tek bir 2D Top-Down görsel dil (koyu mürekkepli *Dark Souls / Darkest Dungeon* atmosferi ile okunabilir *RimWorld* karakter mimarisi). Aynı karakter sprite ve animasyon seti hem üste çalışırken hem zindanda yürürken hem de Hack-and-Slash kombolarında kullanılır.
* **Önerilen Motor:** Godot 4 (C# veya GDScript) veya Unity (2D URP).

---

## 2. ÇEKİRDEK VERİ ŞEMALARI (DATA-DRIVEN ARCHITECTURE)

Tüm kartlar, meslekler, eşyalar ve olaylar harici JSON/veri şemaları üzerinden okunmalıdır.

### 2.1 Karakter Kartı Veri Şeması (`CharacterCard`)
```json
{
  "id": "card_041",
  "name": "Kemal 'Kıvılcım' Arslan",
  "starRating": 1,
  "isAwakened": false,
  "realWorldBackground": "Welder",
  "dndClass": "Artificer",
  "subclass": "PlasmaSmith",
  "level": 3,
  "alignment": {
    "lawChaos": "Lawful",
    "goodEvil": "Neutral"
  },
  "bond": "Üsteki genç çırakları korumak",
  "flaw": "Otoriteye Şüpheci",
  "stats": {
    "STR": 14,
    "AGI": 10,
    "END": 15,
    "INT": 13,
    "PER": 12,
    "WIL": 16,
    "CHA": 9,
    "LCK": 11,
    "AMB": 12,
    "ATT": 13
  },
  "hiddenStats": {
    "awareness": 48,
    "faith": 62,
    "stress": 25,
    "exhaustion": 10
  },
  "feats": ["SonOfFire", "ArmorPatch"],
  "attunedItems": ["item_sentient_cleaver_01"],
  "maxAttunement": 3,
  "memories": [
    {
      "eventId": "mem_01",
      "description": "14. katta Şoför nöbette uyuyakaldı, pusuya düştük.",
      "targetCardId": "card_012",
      "impact": -35
    }
  ],
  "relationships": {
    "card_012": { "trust": -40, "fear": 10, "admiration": 5 }
  },
  "currentAspiration": "SalvageLostTorch_Floor15"
}
```

### 2.2 Bilinçli Eşya ve Kilise Mirası Şeması (`SentientItem`)
```json
{
  "id": "item_sentient_cleaver_01",
  "name": "Kasap'ın Çığlığı",
  "baseType": "HeavyCleaver",
  "requiresAttunement": true,
  "soulOriginCardId": "card_007_sacrificed",
  "itemAlignment": "ChaoticNeutral",
  "itemWillpower": 14,
  "activeSkillId": "PlasmaChainPull",
  "curse": "BloodlustOnLowHP"
}
```

---

## 3. OTONOM YAPAY ZEKA MİMARİSİ (UTILITY AI & SOSYAL SİMÜLASYON)

Karakterler sabit `if-else` ağaçları yerine **Fayda Tabanlı Karar Motoru (Utility AI)** ile her karar adımında (tick) mevcut tüm eylemleri `0–100` arası puanlar.

### 3.1 Karar Puanlama Formülü
$$\text{Eylem Skoru} = \text{Temel İhtiyaç} + \text{Stat/Yönelim Ağırlığı} + \text{Sosyal Bağ/Anı} + (\text{Efendi Emri} \times \text{Sadakat Katsayısı})$$

* **Sadakat Katsayısı:** `faith` (0–100) ve `awareness` (0–100) değerlerinden türetilir. `awareness > 70` (Uyanış Evresi) ve `faith < 30` durumunda katsayı **negatife** döner; karakter emrin tersini yapmaya veya sabotaj planlamaya başlar.
* **4 Davranış Arketipi:**
  1. *Kör İtaat:* Yüksek `faith`, düşük `awareness`.
  2. *Taktiksel İnisiyatif:* Yüksek `INT` + `PER`. Emri bozmadan önce tuzağı çözer.
  3. *Kriz Çöküşü:* Düşük `WIL` + yüksek `stress`. Silahı atıp kaçar veya donakalır.
  4. *Bilinçli Direniş:* Yüksek `awareness`, düşük `faith`. Efendi'yle doğrudan arayüzden pazarlık başlatır veya Beden İnmesi kontrolüne gecikme ekler.

### 3.2 Bilgi Asimetrisi, Dedikodu ve Fraksiyonlar
* **Tanıklık Sistemi:** Kilise kurbanı gibi travmatik olaylar üsse otomatik yayılmaz; yalnızca o an odada bulunan tanıkların `knownEvents` listesine eklenir.
* **Taverna Yayılımı:** Tanık kartlar Tavernaya girdiğinde, `CHA` statlarına ve `relationships` grafiğine bağlı olarak bilgiyi diğer kartlara aktarır.
* **Organik Klikler:** Benzer travmaya sahip veya `faith` değeri eşik altına düşen kartlar otomatik olarak alt gruplar (ör. *Kilise Karşıtları*) oluşturur; zayıf kartları saklayabilir, kaynak tırtıklayabilir (Kara Borsa) veya gece firarı planlayabilirler.
* **Dolaylı Yönetim Araçları:** Oyuncu kartları zorla sürüklemek yerine **Ödül/Teşvik Panosu** (bina/zindan primleri), **Sığınak Yasaları** (alkol yasağı, eşit vs. liyakat ganimet dağılımı) ve **Sosyal Mühendislik** (sadık Ozan sızdırma) kullanır.

---

## 4. FRP / D&D KURALLARI VE STAT FORMÜLLERİ

* **Zar Bonusu:** $\text{Bonus} = \lfloor (\text{Stat} - 10) / 2 \rfloor$.
* **Yetenek Kontrolleri:** `1d20 + StatBonusu + MeslekUzmanlığı` vs. Zorluk Derecesi (`DC`).
* **Clicker Zar Bükme (Avantaj / Dezavantaj):** Oyuncu `DivineEnergy` harcayarak kritik zarlara **Avantaj** (`Math.Max(d20(), d20())`) verebilir. Her kullanım ilgili kartın `awareness` değerini `+3` artırır.
* **Doğal 20 / Doğal 1:** `20` kritik başarı (ör. blöfle korsan gemisi kaçırma), `1` kritik felaket veya lanetli eşya üretimi tetikler.
* **Ölüm Kurtarma Zarları (Death Saves):** `HP <= 0` olan kart anında silinmez; 3 başarılı / 3 başarısız tur bazlı/süreli zar sürecine girer. Bu sürede diğer bir kartla müdahale edilip kaldırılabilir; 3 başarısızlıkta **kalıcı ölüm** gerçekleşir ve ceset/eşyalar o zindan odasında kalır.
* **Uyumlanma (Attunement) ve Sınır Kırma:** Her kart en fazla 3 büyülü/bilinçli eşya kuşanabilir. İmkansız bir olayı aşan düşük yıldızlı kartlar `isAwakened = true` olur ve stat tavanı kalkar; ancak bakım maliyeti ve PvP radar görünürlüğü (Boşluk Parıltısı) artar.

---

## 5. OYNANIŞ MODÜLLERİ

### 5.1 Sığınak (Base) ve Aktif Clicker ("İlahi Müdahale")
* **5 Temel Bina:**
  1. *Tarım:* Gıda/bakım üretir (`END` odaklı).
  2. *Demircilik:* Ekipman, savunma topu ve gemi modülü üretir (`STR` + `INT`). Ritimli tıklama mini-oyunu ile eşyaya özel Hack-and-Slash yeteneği eklenir.
  3. *Taverna:* Stres azaltır, ilan panosu ve dedikodu merkezidir (`CHA`).
  4. *Antrenman Odası:* Pasif stat artışı ve otonom mentorluk (`AMB`).
  5. *Kilise:* Kart feda edip 1 seviye üstü kart çağırır; feda edilen ruh yeni karta **Ruh Yankısı** olarak aktarılabilir veya Demircilik'te **Bilinçli Silah**a mühürlenir.
* **Sistem Isısı (Kaos Barı):** Clicker Overclock ve savaş içi müdahaleler ısı barını doldurur. Taşarsa boşluktaki korsanlara konum sinyali gider veya zindana elit **Avcı** yaratık iner.

### 5.2 Canlı Zindanlar ve Kamp Ekonomisi
* **Prosedürel ve Adapte Olan Katlar:** Sunucu/oyuncu metasına göre (ör. aşırı ateş hasarı kullanımına karşı ateş dirençli düşman ve dar koridor üreterek) mutasyon geçiren katlar.
* **Kısa ve Uzun Dinlenme:** Büyü yuvaları ve `exhaustion` yenilemek için güvenli odada kamp kurulur. Uzun Dinlenme sırasında nöbetçi kart gizli `PER` zarı atar; başarısız olursa pusu tetiklenir. Kamp ateşinde AI diyalogları kalıcı takım pasifleri açar.

### 5.3 Beden İnmesi (Top-Down Hack-and-Slash Controller)
* Oyuncu tek bir karta odaklandığında kamera yakınlaşır ve `WASD + Mouse` (hareket, dodge, parry, hafif/ağır kombo, 3 aktif yetenek) kontrolü açılır.
* **Fiziksel Sınırlar & Senkronizasyon:** Karakterin `AGI`, `END` ve `STR` değerleri hız, dayanıklılık barı ve vuruş ağırlığını doğrudan belirler. `faith` düşükse input gecikmesi (Input Lag simülasyonu) ve kontrol reddi yaşanır.

### 5.4 Turbo Motorlu Boşluk Korsanlığı ve Feodal Vergi (Asenkron PvP)
* **Gemi İnşası:** Kanca, top bataryası, kalkan ve çıkarma kapsülü modülleri.
* **Baskın ve Vasallık:** Asenkron hayalet veri (Ghost Data) ile başka oyuncuların üslerine baskın yapılır. Yenilen üs yıkılmaz; 48 saat boyunca üretiminin %15–20'sini haraç öder (karşılığında diğer korsanlara karşı koruma kalkanı alır) veya gizli ekip yetiştirip **İsyan Pususu** kurar.
* **Global Kurtarma Kontratları:** Ölen elit kartların eşyalarını zindandan geri getirmek için Taverna İlan Panosu üzerinden diğer oyunculara ödüllü görev açılabilir.

---

## 6. KLASÖR YAPISI (ÖNERİLEN MODÜLER MİMARİ)

```text
/ProjectRoot
  /Data
    /Cards          # Gerçek dünya meslek şablonları (JSON)
    /Classes        # D&D sınıf ve yetenek tanımları
    /Items          # Normal, lanetli ve bilinçli eşya verileri
    /Events         # Zindan, kamp ve sığınak FRP olay düğümleri
  /Core
    DiceRoller.cs           # d20, Avantaj/Dezavantaj, Doğal 20/1 motoru
    EventBus.cs             # Sistemler arası gevşek bağlı olay yöneticisi
    SaveSystem.cs           # Çevrimdışı üs simülasyonu & durum kaydı
  /AI
    UtilityBrain.cs         # Eylem puanlama ve karar seçici
    ActionDefinitions.cs    # Tarım, demircilik, kaçış, sabotaj eylemleri
    SocialGraph.cs          # Dedikodu yayılımı, ilişkiler ve fraksiyonlar
    SquadCaptainAI.cs       # Zindan içi takım formasyonu ve kriz kararları
  /BaseManagement
    BuildingSystem.cs       # 5 temel bina ve üretim döngüleri
    ClickerIntervention.cs  # İlahi basınç, ritimli demircilik, Sistem Isısı
    ChurchSacrifice.cs      # Kurban, Ruh Yankısı ve Bilinçli Silah üretimi
  /DungeonAndCombat
    DungeonGenerator.cs     # Prosedürel oda ve tuzak üretimi
    CampSystem.cs           # Kısa/Uzun dinlenme ve nöbet algı kontrolleri
    AvatarController.cs     # Top-Down Hack-and-Slash Beden İnmesi kontrolcüsü
    DeathSaveManager.cs     # Ölüm zarları ve kalıcı ölüm/ceset bırakma
  /VoidPiracy
    ShipBuilder.cs          # Korsan gemisi modülleri ve üs motorları
    RaidSimulator.cs        # Asenkron Ghost PvP ve vergi/isyan döngüsü
  /UI
    BaseHUD.cs
    DiceOverlayUI.cs
    ActionHUD.cs
    VoidMapUI.cs
```

---

## 7. FAZ BAZLI UYGULAMA YOL HARİTASI (STEP-BY-STEP BUILD PLAN)

Yapay zeka asistanı kodu aşağıdaki sırayla, her fazı çalışır ve test edilebilir halde teslim ederek ilerlemelidir:

### Faz 1: Çekirdek Veri ve d20 Kader Motoru (Hafta 1–2)
* [ ] `CharacterCard` veri yapısını ve 10+2 stat hesaplayıcıyı (D&D Zar Bonusu dahil) kodla.
* [ ] `DiceRoller` modülünü (`1d20`, Avantaj/Dezavantaj, Doğal 1/20 olayları) ve basit bir test konsolu/UI penceresini oluştur.
* [ ] En az 5 gerçek dünya mesleği (İtfaiyeci, Kaynakçı, Sağlıkçı, Borsacı, Kasap) için JSON şablonları yaz.

### Faz 2: Yaşayan Sığınak ve Utility AI (Hafta 3–5)
* [ ] 2D Top-Down haritada 5 temel binayı (Tarım, Demirci, Taverna, Antrenman, Kilise) yerleştir.
* [ ] `UtilityBrain` karar motorunu ve temel ihtiyaç/stat ağırlıklı eylem seçimini bağla.
* [ ] `SocialGraph` (tanıklık, dedikodu yayılımı, güven/kin değişimi) ve `Awareness` evrelerini (Şok, Şüphe, Uyanış) ekle.
* [ ] Kilise kurban mekaniğini, Ruh Yankısı miras sistemini ve Teşvik Panosu dolaylı yönetim araçlarını tamamla.

### Faz 3: Clicker Müdahale Katmanı (Hafta 6)
* [ ] Binalar için İlahi Basınç (Overclock) tıklama mekaniğini ve yorgunluk/sakatlık riskini ekle.
* [ ] Demircilik için zamanlama tabanlı ritimli dövme mini-oyununu ve `SentientItem` (Bilinçli Silah) üretimini kodla.
* [ ] Ekran kenarı **Sistem Isısı (Kaos Barı)** taşma tetikleyicilerini bağla.

### Faz 4: Zindan Keşfi, Kamp ve FRP Olayları (Hafta 7–9)
* [ ] Odalardan oluşan prosedürel zindan üreticisini ve tuzak/keşif `d20` kontrollerini yaz.
* [ ] 5 kişilik ekip AI'sını (`SquadCaptainAI`), kriz ikilemlerini (kurtarma vs. yağma) ve dallanan anlatı odalarını ekle.
* [ ] Kısa/Uzun Dinlenme, nöbet `PER` zarı, pusu mekaniği ve `DeathSaveManager` (kalıcı ölüm + ceset bırakma) sistemlerini tamamla.

### Faz 5: Beden İnmesi — Top-Down Hack-and-Slash (Hafta 10–12)
* [ ] Tek tuşla herhangi bir kartın kontrolünü devralan `AvatarController` (hareket, dodge, parry, kombo, 3 yetenek) sistemini inşa et.
* [ ] Karakter statlarını (`AGI`, `END`, `STR`) aksiyon fiziğine bağla; düşük `faith` için senkronizasyon direnci ekle.
* [ ] İmkansız boss zaferleri için **Uyanış (Awakened)** sınır kırma tetikleyicisini ekle.

### Faz 6: Boşluk Korsanları ve Asenkron PvP (Hafta 13–15)
* [ ] Korsan gemisi modül sistemini (`ShipBuilder`) ve asenkron Ghost Data baskın simülasyonunu kur.
* [ ] 48 saatlik Vergiye Bağlama (Vasallık), koruma kalkanı ve gizli İsyan Pususu döngüsünü kodla.
* [ ] Global Kurtarma Kontratları ilan panosunu ve çevrimdışı Sığınak Günlüğü özetini tamamla.

---

## 8. KODLAMA İLKELERİ VE KISITLAR

1. **Tek Sorumluluk ve Olay Güdümlü İletişim:** Savaş sistemi UI'ı doğrudan güncellememeli; `EventBus` üzerinden `OnDeathSaveRolled`, `OnCardAwakened`, `OnGossipSpread` gibi olaylar fırlatmalıdır.
2. ** deterministik & Kaydedilebilir Durum:** Tüm rastgelelikler (zarlar, zindan üretimi) tohumlanabilir (seedable) yapıda olmalı ve tüm dünya durumu tek bir JSON dosyasına serileştirilebilmelidir.
3. **Önce Oynanabilir Prototip (Greybox):** Görsel cilaya geçmeden önce basit şekiller ve net debug loglarıyla (ör. kartların o an neden o kararı verdiğini gösteren Utility AI puan tablosuyla) mekanikler doğrulanmalıdır.