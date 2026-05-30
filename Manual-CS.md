<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📖 Uživatelský manuál — CurieFinder</h1>
<blockquote>
<p>🇬🇧 <a href="https://github.com/ATonda/CurieFinder_app/wiki/Manual-EN">English version</a> &nbsp;|&nbsp; 🏠 <a href="https://github.com/ATonda/CurieFinder_app/wiki/Home">Zpět na Home</a></p>
</blockquote>
<hr>
<h2>Obsah</h2>
<ol>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#1-ekosyst%C3%A9m-curiefinder">Ekosystém CurieFinder</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#2-instalace-a-prvn%C3%AD-spu%C5%A1t%C4%9Bn%C3%AD">Instalace a první spuštění</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#3-p%C5%99ipojen%C3%AD-za%C5%99%C3%ADzen%C3%AD">Připojení zařízení</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#4-hlavn%C3%AD-obrazovka">Hlavní obrazovka</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#5-mapa-a-gps">Mapa a GPS</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#6-trasy-a-soubory">Trasy a soubory</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#7-body-z%C3%A1jmu-poi">Body zájmu (POI)</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#8-heatmapa">Heatmapa</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#9-curiefinder-hw-za%C5%99%C3%ADzen%C3%AD">CurieFinder HW zařízení</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curieb%D1%82-modul--extern%C3%AD-bt-adapt%C3%A9r">CurieBT modul — externí BT adaptér</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#11-kompatibiln%C3%AD-za%C5%99%C3%ADzen%C3%AD-t%C5%99et%C3%ADch-stran">Kompatibilní zařízení třetích stran</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#12-%C5%99e%C5%A1en%C3%AD-probl%C3%A9m%C5%AF">Řešení problémů</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#13-technick%C3%A9-parametry">Technické parametry</a></li>
</ol>
<hr>
<h2>Úvod</h2>
<p>CurieFinder <strong>není náhrada originálních aplikací výrobců dozimetrů</strong>. Je to nástroj určený především pro terénní práci — lokalizaci zdrojů ionizujícího záření, mapování ploch se zvýšenou aktivitou, prospekci a vyhledávání rudných žil a jejich směru. Aplikace je optimalizována pro práci na malém území — typicky v řádech metrů až stovek metrů — kde GPS záznam slouží ke korelaci naměřených hodnot s konkrétními místy v terénu. Není určena pro tvorbu tras na velké vzdálenosti.</p>
<hr>
<h2>1. Ekosystém CurieFinder</h2>
<p>CurieFinder je otevřený ekosystém pro měření ionizujícího záření. Skládá se z Android aplikace, vlastních hardwarových zařízení a podpory kompatibilních přístrojů třetích stran.</p>
<h3>1.1 Aplikace CurieFinder</h3>
<p>Android aplikace je centrálním prvkem ekosystému. Přijímá data z připojeného zařízení, zobrazuje je v reálném čase a umožňuje jejich záznam, analýzu a export.</p>
<ul>
<li>Zobrazení CPS (impulzů za sekundu) a µSv/h</li>
<li>Průběžný graf a klouzavý průměr</li>
<li>GPS logování trasy s hodnotami záření do CSV souboru</li>
<li>Heatmapa záření na mapovém podkladu OpenStreetMap</li>
<li>Body zájmu (POI) s ikonami, popisem a přesunem</li>
<li>Import a export dat (CSV, PNG)</li>
<li>Zvuková signalizace — klik nebo tón</li>
<li>Podpora 6 jazyků: CS, SK, IT, EN, PL, HU</li>
</ul>
<h3>1.2 CurieFinder HW zařízení</h3>
<p>Vlastní přenosný dozimetr založený na scintilačním detektoru — fotonásobiči (PMT) s krystalickým scintilátorem.</p>
<p><strong>Hlavní vlastnosti:</strong></p>
<ul>
<li>Připojení vlastního PMT</li>
<li>Nastavitelné vysoké napětí (HV) do cca 1 200 V pro napájení PMT</li>
<li>Nastavitelná hlasitost zvukové odezvy</li>
<li>Plynulá dělička četnosti cvakání</li>
<li>Přepínání zvukové odezvy: cvakání / plynulý tón</li>
<li>Při startu automaticky změří 10 s pozadí a odesílá hodnotu <code>BG=</code> přes Bluetooth</li>
<li>Pozadí (BG) se průběžně dopočítává během měření</li>
<li>Odesílá pouze CPS, 4× za sekundu — hodnotu µSv/h nepodporuje</li>
<li>Komunikuje s aplikací přes Bluetooth Classic SPP</li>
</ul>
<h3>1.3 CurieBT — externí BT modul</h3>
<p>Firmware pro mikrokontrolér ESP32 WROOM-32, který přidá Bluetooth konektivitu do libovolného stávajícího přístroje s Geiger-Müllerovým detektorem. Modul čte impulzy z výstupu komparátoru, přepočítává je na CPS a µSv/h a streamuje data přes SPP. Odesílá data 4× za sekundu. Blíže viz <a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curieb%D1%82-modul--extern%C3%AD-bt-adapt%C3%A9r">kapitola 10</a>.</p>
<h3>1.4 Kompatibilní zařízení třetích stran</h3>

Zařízení | Protokol | CPS | µSv/h | BG | Poznámka
-- | -- | -- | -- | -- | --
CurieFinder HW | BT Classic SPP | ✓ | — | ✓ | Primární HW, pouze CPS
CurieBT modul | BT Classic SPP | ✓ | ✓ | — | Ext. adaptér
Raysid | BLE | ✓ | ✓ | — | Auto-detect
RadiaCode RC-10x | BLE | ✓ | ✓ | — | Auto-detect
RadPro (FNIRSI GC-01) | USB CDC | ✓ | ✓ | — | Vyžaduje RadPro FW 3.1.1+


<h3>Formát BT komunikace</h3>
<pre><code>CPS=5.00 RATE=2.78              — každých 250 ms
CPS=5.00 RATE=2.78 VBAT=3800mV — každých 5 s
CPS=5.00 BG=240.00              — CurieFinder HW
</code></pre>
<hr>
<blockquote>
<p>© ATonda — Free to use with attribution &nbsp;|&nbsp; 🇬🇧 <a href="https://github.com/ATonda/CurieFinder_app/wiki/Manual-EN">English version</a></p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># 📖 Uživatelský manuál — CurieFinder

> 🇬🇧 [[English version](https://github.com/ATonda/CurieFinder_app/wiki/Manual-EN)](https://github.com/ATonda/CurieFinder_app/wiki/Manual-EN) &nbsp;|&nbsp; 🏠 [[Zpět na Home](https://github.com/ATonda/CurieFinder_app/wiki/Home)](https://github.com/ATonda/CurieFinder_app/wiki/Home)

---

## Obsah

1. [[Ekosystém CurieFinder](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#1-ekosyst%C3%A9m-curiefinder)](#1-ekosystém-curiefinder)
2. [[Instalace a první spuštění](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#2-instalace-a-prvn%C3%AD-spu%C5%A1t%C4%9Bn%C3%AD)](#2-instalace-a-první-spuštění)
3. [[Připojení zařízení](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#3-p%C5%99ipojen%C3%AD-za%C5%99%C3%ADzen%C3%AD)](#3-připojení-zařízení)
4. [[Hlavní obrazovka](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#4-hlavn%C3%AD-obrazovka)](#4-hlavní-obrazovka)
5. [[Mapa a GPS](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#5-mapa-a-gps)](#5-mapa-a-gps)
6. [[Trasy a soubory](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#6-trasy-a-soubory)](#6-trasy-a-soubory)
7. [[Body zájmu (POI)](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#7-body-z%C3%A1jmu-poi)](#7-body-zájmu-poi)
8. [[Heatmapa](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#8-heatmapa)](#8-heatmapa)
9. [[CurieFinder HW zařízení](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#9-curiefinder-hw-za%C5%99%C3%ADzen%C3%AD)](#9-curiefinder-hw-zařízení)
10. [[CurieBT modul — externí BT adaptér](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curieb%D1%82-modul--extern%C3%AD-bt-adapt%C3%A9r)](#10-curiebт-modul--externí-bt-adaptér)
11. [[Kompatibilní zařízení třetích stran](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#11-kompatibiln%C3%AD-za%C5%99%C3%ADzen%C3%AD-t%C5%99et%C3%ADch-stran)](#11-kompatibilní-zařízení-třetích-stran)
12. [[Řešení problémů](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#12-%C5%99e%C5%A1en%C3%AD-probl%C3%A9m%C5%AF)](#12-řešení-problémů)
13. [[Technické parametry](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#13-technick%C3%A9-parametry)](#13-technické-parametry)

---

## Úvod

CurieFinder **není náhrada originálních aplikací výrobců dozimetrů**. Je to nástroj určený především pro terénní práci — lokalizaci zdrojů ionizujícího záření, mapování ploch se zvýšenou aktivitou, prospekci a vyhledávání rudných žil a jejich směru. Aplikace je optimalizována pro práci na malém území — typicky v řádech metrů až stovek metrů — kde GPS záznam slouží ke korelaci naměřených hodnot s konkrétními místy v terénu. Není určena pro tvorbu tras na velké vzdálenosti.

---

## 1. Ekosystém CurieFinder

CurieFinder je otevřený ekosystém pro měření ionizujícího záření. Skládá se z Android aplikace, vlastních hardwarových zařízení a podpory kompatibilních přístrojů třetích stran.

### 1.1 Aplikace CurieFinder

Android aplikace je centrálním prvkem ekosystému. Přijímá data z připojeného zařízení, zobrazuje je v reálném čase a umožňuje jejich záznam, analýzu a export.

- Zobrazení CPS (impulzů za sekundu) a µSv/h
- Průběžný graf a klouzavý průměr
- GPS logování trasy s hodnotami záření do CSV souboru
- Heatmapa záření na mapovém podkladu OpenStreetMap
- Body zájmu (POI) s ikonami, popisem a přesunem
- Import a export dat (CSV, PNG)
- Zvuková signalizace — klik nebo tón
- Podpora 6 jazyků: CS, SK, IT, EN, PL, HU

### 1.2 CurieFinder HW zařízení

Vlastní přenosný dozimetr založený na scintilačním detektoru — fotonásobiči (PMT) s krystalickým scintilátorem.

**Hlavní vlastnosti:**
- Připojení vlastního PMT
- Nastavitelné vysoké napětí (HV) do cca 1 200 V pro napájení PMT
- Nastavitelná hlasitost zvukové odezvy
- Plynulá dělička četnosti cvakání
- Přepínání zvukové odezvy: cvakání / plynulý tón
- Při startu automaticky změří 10 s pozadí a odesílá hodnotu `BG=` přes Bluetooth
- Pozadí (BG) se průběžně dopočítává během měření
- Odesílá pouze CPS, 4× za sekundu — hodnotu µSv/h nepodporuje
- Komunikuje s aplikací přes Bluetooth Classic SPP

### 1.3 CurieBT — externí BT modul

Firmware pro mikrokontrolér ESP32 WROOM-32, který přidá Bluetooth konektivitu do libovolného stávajícího přístroje s Geiger-Müllerovým detektorem. Modul čte impulzy z výstupu komparátoru, přepočítává je na CPS a µSv/h a streamuje data přes SPP. Odesílá data 4× za sekundu. Blíže viz [[kapitola 10](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curieb%D1%82-modul--extern%C3%AD-bt-adapt%C3%A9r)](#10-curiebт-modul--externí-bt-adaptér).

### 1.4 Kompatibilní zařízení třetích stran

| Zařízení | Protokol | CPS | µSv/h | BG | Poznámka |
|---|---|:---:|:---:|:---:|---|
| CurieFinder HW | BT Classic SPP | ✓ | — | ✓ | Primární HW, pouze CPS |
| CurieBT modul | BT Classic SPP | ✓ | ✓ | — | Ext. adaptér |
| Raysid | BLE | ✓ | ✓ | — | Auto-detect |
| RadiaCode RC-10x | BLE | ✓ | ✓ | — | Auto-detect |
| RadPro (FNIRSI GC-01) | USB CDC | ✓ | ✓ | — | Vyžaduje RadPro FW 3.1.1+ |

> **µSv/h** se zobrazuje pouze pokud zařízení odesílá `RATE=` v datovém paketu.
> **BG** se zobrazuje pouze pokud zařízení odesílá `BG=`.

---

## 2. Instalace a první spuštění

### 2.1 Instalace aplikace

Aplikaci CurieFinder nainstalujte nahráním APK souboru přímo do telefonu. Minimální požadovaná verze Androidu je **8.0 (API 26)**.

> ⚠️ Při instalaci z APK souboru povolte instalaci z neznámých zdrojů: **Nastavení → Bezpečnost → Neznámé zdroje**

### 2.2 Potřebná oprávnění

| Oprávnění | K čemu slouží |
|---|---|
| Přístup k poloze (přesná) | GPS logování trasy, zobrazení polohy na mapě |
| Poloha na pozadí | Nepřerušený GPS záznam při zamčeném displeji |
| Bluetooth | Připojení k CurieFinder HW, CurieBT, Raysid, RadiaCode |
| Bluetooth scan | Vyhledání BLE zařízení v průvodci (Android 12+) |
| USB | Připojení RadPro přes USB CDC kabel |
| Oznámení | Stavové oznámení aktivního záznamu (Android 13+) |

### 2.3 První spuštění — průvodce připojením

Po prvním spuštění se automaticky otevře průvodce připojením.

1. Zapněte zařízení CurieFinder HW nebo CurieBT modul.
2. V průvodci se zobrazí seznam spárovaných zařízení. Zařízení začínající názvem CurieFinder nebo CurieBT jsou zvýrazněna.
3. Klepněte na název zařízení — aplikace se automaticky připojí.
4. Po úspěšném připojení se průvodce zavře a začnou se zobrazovat data.

### 2.4 Spárování zařízení v Androidu

Před použitím průvodce musí být BT zařízení spárováno v systémovém nastavení Bluetooth. Aplikace sama párování neprovádí.

1. Otevřete **Nastavení → Bluetooth** na telefonu.
2. Zapněte zařízení CurieFinder HW nebo CurieBT modul.
3. Vyhledejte název začínající "CurieFinder" nebo "CurieBT".
4. Klepněte na název a potvrďte párování. PIN není vyžadován.
5. Vraťte se do aplikace CurieFinder — zařízení se zobrazí v průvodci.

> ⚠️ Párování provádějte vždy přes systémové nastavení Bluetooth v Androidu.

---

## 3. Připojení zařízení

### 3.1 CurieFinder HW / CurieBT — Bluetooth Classic SPP

Obě zařízení komunikují přes Bluetooth Classic protokol SPP (Serial Port Profile). Tento protokol poskytuje kontinuální datový stream bez zpoždění způsobeného BLE connection intervalem.

> ⚠️ Bluetooth Classic SPP podporuje pouze originální ESP32 čip (WROOM-32, WROVER). Varianty ESP32-S3, ESP32-C3 a ESP32-S2 jej nepodporují — viz [[kapitola 10](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curieb%D1%82-modul--extern%C3%AD-bt-adapt%C3%A9r)](#10-curiebт-modul--externí-bt-adaptér).

### 3.2 BLE zařízení — automatické vyhledávání

Zařízení Raysid a RadiaCode RC-10x komunikují přes BLE. Aplikace je automaticky rozpozná podle názvu při BLE skenu v průvodci.

1. Otevřete průvodce připojením klepnutím na stavový řádek.
2. Klepněte na **HLEDAT NOVÉ ZAŘÍZENÍ** — spustí se 10sekundový BLE sken.
3. Nalezená zařízení se zobrazí se silou signálu v dBm.
4. Klepněte na název — aplikace se automaticky připojí.

### 3.3 RadPro — pouze USB CDC

Přístroje s firmware RadPro se připojují výlučně přes kabel **USB-C/USB-C**. BLE připojení není podporováno.

> 🔴 **Důležité — správné pořadí připojení:** Nejprve zapněte přístroj RadPro a teprve poté připojte kabel USB-C. Připojení USB před zapnutím způsobí, že RadPro nenabootuje správně a aplikace ho nerozpozná.

1. Zapněte přístroj RadPro.
2. Teprve poté připojte kabel USB-C/USB-C mezi přístroj a telefon.
3. Android zobrazí dotaz na povolení USB přístupu — potvrďte.
4. Aplikace se připojí automaticky.

> ⚠️ Pokud přístroj nereaguje po špatném připojení USB, proveďte reset jehličkem do resetovacího otvoru vedle USB konektoru.

### 3.4 Offline režim

Aplikaci lze používat i bez připojeného zařízení — pro prohlížení tras, práci s heatmapou nebo správu POI. V průvodci klepněte na tlačítko **OFFLINE**.

### 3.5 Automatické opakové připojení

Při přerušení Bluetooth spojení se aplikace automaticky pokusí o opakové připojení každých 10 sekund.

---

## 4. Hlavní obrazovka

### 4.1 Displej CPS a µSv/h

Klepnutím na hlavní displej lze přepínat mezi CPS a µSv/h — přepnutí je dostupné pouze pokud zařízení odesílá `RATE=`.

| Prvek | Popis |
|---|---|
| CPS | Impulzy za sekundu — surová hodnota z detektoru |
| µSv/h | Dávkový příkon — z hodnoty `RATE=` odesílané zařízením |
| PRŮMĚR | Exponenciální klouzavý průměr (EMA) — vyhlazuje náhodné výkyvy |
| POZADÍ (BG) | Hodnota přirozeného pozadí — jen pokud zařízení odesílá `BG=` |
| CPS/BG | Poměr aktuální hodnoty k pozadí — dostupné pouze s `BG=` |
| VBAT | Napětí baterie zařízení ve Voltech |
| RSSI | Síla Bluetooth signálu v dBm |

**Frekvence aktualizace dat závisí na připojeném zařízení:**

| Zařízení | Frekvence |
|---|---|
| CurieFinder HW | 4× za sekundu |
| CurieBT modul | 4× za sekundu |
| RadPro (USB) | 1× za sekundu |
| Raysid | každé 4–5 s |
| RadiaCode RC-10x | 1× za sekundu |

### 4.2 Průměr a pozadí (BG)

Radioaktivní rozpad je náhodný děj — impulzy nepřicházejí rovnoměrně, ale v náhodných intervalech. Okamžitá hodnota CPS proto přirozeně kolísá i při konstantní aktivitě zdroje. Aplikace tento rozptyl potlačuje exponenciálním klouzavým průměrem (EMA), který dává vyšší váhu novějším měřením. Výsledkem je stabilnější hodnota reagující plynule na skutečné změny záření — bez zbytečného šumu.

Pozadí (BG) se zobrazuje pouze pokud připojené zařízení odesílá hodnotu `BG=` v datovém paketu. CurieFinder HW ji měří automaticky prvních 10 sekund po zapnutí a průběžně dopočítává. Ostatní zařízení (CurieBT, Raysid, RadiaCode, RadPro) `BG=` neodesílají — pole pozadí zůstane prázdné.

### 4.3 Poměr CPS/BG

Hodnota 1,0 odpovídá přirozenému pozadí. Hodnota vyšší než 1 signalizuje zvýšené záření v dané lokalitě. Dostupné pouze pokud zařízení odesílá `BG=`.

### 4.4 Napětí baterie (VBAT) a síla signálu (RSSI)

VBAT zobrazuje napětí baterie připojeného zařízení — dostupné pouze pokud zařízení odesílá `VBAT=`. RSSI: čím méně záporné, tím silnější signál (−50 dBm = výborný, −85 dBm = hraniční).

### 4.5 Zvuková signalizace

| Režim | Chování |
|---|---|
| ZVUK (vypnuto) | Ticho |
| KLIK | Jednotlivé kliknutí při každém impulzu. Hlasitost se mění podle poměru CPS/BG. |
| TÓN | Plynulý tón, jehož výška a hlasitost se mění podle CPS. |

### 4.6 Reset průměru a grafu

- **⟳ VYNULOVAT** — resetuje průběžný průměr CPS
- **⟳ VYNULOVAT GRAF** — vymaže historii v grafu

Uložená CSV data ani GPS log tím nejsou dotčeny.

---

## 5. Mapa a GPS

### 5.1 Přepínání mapových podkladů

Aplikace podporuje více mapových podkladů přes OpenStreetMap a další tile servery. Přepínání je dostupné v panelu **🎨 VZHLED** na mapové liště.

### 5.2 Sledování polohy (follow mód)

Mapa automaticky sleduje aktuální GPS polohu telefonu. Při ručním posunutí mapy se follow mód dočasně pozastaví a obnoví se při příštím GPS updatu.

### 5.3 Kompas a orientace mapy

Kompasová růžice zobrazuje světové strany N/S/E/W. Klepnutím na kompas lze přepínat mezi severem nahoře a sledováním směru pohybu.

### 5.4 Spuštění a zastavení GPS záznamu

1. Klepněte na tlačítko **LOG** — volitelně zadejte poznámku k logu.
2. Aplikace začne zaznamenávat body trasy s GPS souřadnicemi, hodnotou CPS a časovým razítkem.
3. Pro zastavení záznamu klepněte znovu na LOG a potvrďte.
4. Soubor CSV se automaticky uloží do úložiště telefonu.

> ℹ️ GPS záznam pokračuje i při zamčeném displeji, pokud je povoleno oprávnění pro polohu na pozadí.

### 5.5 Poznámka k logu

Při spuštění záznamu lze zadat textovou poznámku (název lokality, datum měření apod.). Uloží se do záhlaví CSV souboru.

### 5.6 Obnova přerušeného logu

Pokud aplikace neočekávaně skončí během záznamu, při příštím spuštění detekuje nedokončený log. Soubor CSV zůstává na disku nedotčen.

---

## 6. Trasy a soubory

### 6.1 Panel tras

Panel tras se otevírá tlačítkem **📂 TRASA** na mapové liště. Zobrazuje seznam všech uložených CSV souborů s datem, poznámkou a velikostí.

### 6.2 Zobrazení tras na mapě

- 👁 **VŠECHNY** — zobrazí všechny trasy najednou
- 👁 **VÝBĚR** — zobrazí pouze zaškrtnuté soubory
- 👁 **SKRÝT** — skryje všechny trasy

### 6.3 Styl zobrazení

Trasy lze zobrazit jako barevnou linii nebo jako jednotlivé body. Barva odpovídá intenzitě záření — přechod zelená → žlutá → červená.

### 6.4 Smazání tras

Vyberte soubory zaškrtnutím a klepněte na Smazat. Smazání je nevratné.

### 6.5 Sdílení a export CSV

Vybrané soubory lze sdílet přes Android sdílení (e-mail, Disk Google, Bluetooth...) ve formátu CurieFinder CSV v1.

### 6.6 Import CSV

CSV soubory lze importovat tlačítkem **📂 IMPORT**. Aplikace automaticky rozpozná typ souboru podle záhlaví.

### 6.7 Vlastní CSV — struktura souboru

**Trasa — formát CurieFinder CSV v1:**
```
# CurieFinder CSV v1
# title=Název trasy
# created=2026-05-28 10:50:00

timestamp,lat,lon,cps,poi,label,icon,rate
2026-05-28 10:50:15,50.0872,14.4213,5.20,,,,2.89
```

**Body zájmu (POI) a vrstvy:**
```
# CurieFinder
lat,lon,label,icon,desc
50.0872,14.4213,Štola Antonín,mine,Hloubka 45m
```

**Důlní díla:** importujte CSV s hlavičkou obsahující sloupce `lat`, `lon`, `label` — aplikace automaticky použije odpovídající ikonu.

> ℹ️ Soubory s názvem `CF_heat_` jsou automaticky rozpoznány jako heatmapa.

---

## 7. Body zájmu (POI)

### 7.1 Přidání bodu

1. Dlouze podržte prst na místě v mapě (cca 1 sekundu).
2. Zadejte název bodu.
3. Volitelně zadejte popis.
4. Vyberte ikonu ze seznamu.
5. Potvrďte — bod se okamžitě zobrazí na mapě.

### 7.2 Přesun bodu

V detailu bodu (klepnutí na bod) zvolte **Přesunout**:
- Aktuální GPS pozici telefonu
- Střed aktuálního zobrazení mapy

### 7.3 Smazání bodu

V detailu bodu klepněte na Smazat. Smazání je nevratné.

### 7.4 Zobrazení a skrytí POI

Hromadné zobrazení nebo skrytí všech bodů přes přepínač v panelu tras.

---

## 8. Heatmapa

### 8.1 Co je heatmapa

Barevná vizualizace prostorového rozložení intenzity záření na mapovém podkladu. Generuje se z bodů zaznamenaných GPS tras. Přechod barev: zelená → žlutá → oranžová → červená.

### 8.2 Parametry

| Parametr | Popis | Výchozí |
|---|---|---|
| Poloměr oblasti (m) | Jak daleko každý bod ovlivňuje okolí | 100 m |
| Max vzdálenost bodů (m) | Body vzdálenější se nespojí linií | 3 m |
| Rozlišení gridu (m) | Přesnost mřížky — menší = detailnější | 1 m |
| Průhlednost (%) | Průhlednost přes mapový podklad | 100 % |

### 8.3 Generování a správa

- **⚡ GENEROVAT** — generuje heatmapu z vybraných tras
- **➕ PŘIDAT K EXISTUJÍCÍ** — přidá data k již vygenerované heatmapě (použije maximum)
- **👁 ZOBRAZIT/SKRÝT** — přepíná viditelnost
- **🗑 SMAZAT** — odstraní heatmapu z paměti

### 8.4 Export

- **💾 EXPORT CSV** — mřížka bodů lat/lon/cps pro GIS nástroje (QGIS, Python)
- **🖼 EXPORT PNG** — 1024×1024 px s OSM podkladem

> ⚠️ Export PNG vyžaduje aktivní připojení k internetu.

---

## 9. CurieFinder HW zařízení

Přenosný dozimetr s fotonásobičem (PMT) a krystalickým scintilátorem. Komunikuje přes Bluetooth Classic SPP, odesílá data 4× za sekundu.

- **Zapnutí:** krátký stisk tlačítka napájení
- **Vypnutí:** podržení tlačítka napájení 3 sekundy
- **Nabíjení:** USB-C konektor (červená = nabíjí, zelená = nabito, cca 2–3 hodiny)
- **Spárování:** viz [[kapitola 2.4](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#24-sp%C3%A1rov%C3%A1n%C3%AD-za%C5%99%C3%ADzen%C3%AD-v-androidu)](#24-spárování-zařízení-v-androidu)

---

## 10. CurieBT modul — externí BT adaptér

Firmware pro ESP32, který přidá Bluetooth konektivitu do libovolného stávajícího přístroje s Geiger-Müllerovým detektorem.

### 10.1 Podporované desky

> 🔴 Firmware CurieBT používá Bluetooth Classic SPP. Podporuje **POUZE ESP32 WROOM-32 / WROVER**.

| Varianta | BT Classic SPP | BLE NUS |
|---|:---:|:---:|
| ESP32 WROOM-32 / WROVER | ✓ | ✓ |
| ESP32-S3 | — | ✓ |
| ESP32-C3 | — | ✓ |
| ESP32-S2 | — | — |

### 10.2 Hardwarové zapojení

**GPIO 23 — vstup impulzů z komparátoru**

ESP32 GPIO není 5V tolerantní! Maximální napětí: **3,3 V**.

```
V_komp ── R1 ──┬── GPIO 23 (ESP32)
               │
              R2
               │
             GND
```

`V_GPIO = V_komp × R2 / (R1 + R2)` — podmínka: V_GPIO < 3,3 V

| R1 (kΩ) | R2 (kΩ) | V na GPIO při 5V vstupu |
|:---:|:---:|:---:|
| 10 | 18 | 2,81 V ✓ |
| 22 | 33 | 3,00 V ✓ |
| 100 | 100 | 2,50 V ✓ |

**GPIO 34 — měření napětí baterie**

| Typ baterie | Max. Vbat | R1 (kΩ) | R2 (kΩ) |
|---|:---:|:---:|:---:|
| Li-Ion / LiPo 1S | 4,2 V | 100 | 150 |
| 3× AA NiMH | 3,9 V | 100 | 100 |
| 4× AA alkalické | 6,4 V | 100 | 56 |
| 9 V blok | 9,5 V | 100 | 39 |
| 12 V | 12,6 V | 100 | 27 |

### 10.3 Konfigurační WiFi portál

Po každém zapnutí se na **60 sekund** spustí WiFi AP pro konfiguraci.

1. Připojte se k síti: `CurieBT 192.168.4.1`
2. Otevřete v prohlížeči: `http://192.168.4.1`

**Sekce BT & WiFi:** název zařízení, WiFi heslo (min. 8 znaků)

**Sekce GM trubice:**

| Trubice | Citlivost (CPM/µSv/h) | Faktor (µSv/CPS) |
|---|:---:|:---:|
| SBM-20 | 108 | 0,5556 |
| SBM-19 | 150 | 0,4000 |
| SI-3BG / LND-712 | 120 | 0,5000 |
| SI-22G | 470 | 0,1277 |
| J305 | 108 | 0,5556 |

**Sekce Baterie (VBAT):** zapnout odesílání VBAT=, zadat R1 a R2

### 10.4 Deep sleep

Modul přejde do deep sleep po **5 minutách bez BT připojení**. Probuzení: reset tlačítkem EN/RST nebo odpojením napájení.

| Stav | Spotřeba |
|---|---|
| Aktivní (BT připojeno) | ~100–160 mA |
| Aktivní (BT nepřipojeno) | ~80–120 mA |
| Konfigurační AP + BT | ~150–200 mA |
| Deep sleep | < 0,01 mA |

---

## 11. Kompatibilní zařízení třetích stran

### 11.1 Raysid

BLE dozimetr, automaticky rozpoznán při BLE skenu. Odesílá CPS i µSv/h, frekvence aktualizace cca 4–5 s.

### 11.2 RadiaCode RC-10x

BLE spektrometr a dozimetr, automaticky rozpoznán při BLE skenu. Odesílá CPS i µSv/h, frekvence 1 s.

### 11.3 RadPro (FNIRSI GC-01) — pouze USB CDC

Vyžaduje firmware RadPro **3.1.1 a novější**. Frekvence aktualizace 1× za sekundu.

> 🔴 **Pořadí připojení:** nejprve zapnout RadPro, teprve poté připojit USB-C — viz [[kapitola 3.3](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#33-radpro--pouze-usb-cdc)](#33-radpro--pouze-usb-cdc).

### 11.4 Nastavení GM faktoru

Faktor pro přepočet CPS → µSv/h se nastavuje v konfiguračním webovém rozhraní CurieBT modulu.

`µSv/CPS = 60 / citlivost [CPM/µSv/h]`

Příklad: SBM-20 (108 CPM/µSv/h) → faktor = 60/108 = **0,5556 µSv/CPS**

---

## 12. Řešení problémů

| Problém | Příčina | Řešení |
|---|---|---|
| Aplikace se nepřipojí | Zařízení není spárováno | Spárujte v Nastavení → Bluetooth |
| Zařízení není vidět v BT | Deep sleep | Reset tlačítkem EN/RST |
| 0,00 CPS při záření | Vadné zapojení GPIO 23 | Zkontrolujte zapojení, ověřte voltmetrem |
| VBAT chybná | Špatné R1/R2 | Zkontrolujte R1/R2 v portálu 192.168.4.1 |
| GPS nezaznamenává | Chybí oprávnění | Povolte polohu na pozadí v nastavení |
| Portál 192.168.4.1 nereaguje | 60s okno vypršelo | Resetujte modul |
| RadPro nerozpoznán | Špatné pořadí připojení | Zapnout RadPro → poté USB |
| Export PNG bez mapy | Není internet | Zkontrolujte připojení |

---

## 13. Technické parametry

### Aplikace CurieFinder

| Parametr | Hodnota |
|---|---|
| Minimální Android | 8.0 (API 26) |
| Doporučený Android | 10.0 (API 29)+ |
| Bluetooth | Classic SPP + BLE |
| Jazyky | CS, SK, IT, EN, PL, HU |
| Mapový podklad | OpenStreetMap (Leaflet) |

### CurieBT modul

| Parametr | Hodnota |
|---|---|
| Hardware | ESP32 WROOM-32 (Xtensa LX6, 240 MHz) |
| Bluetooth | Classic SPP / BLE NUS |
| GPIO impulzy | GPIO 23, FALLING, INPUT_PULLUP |
| GPIO baterie | GPIO 34, ADC 12bit, 11 dB, input-only |
| CPS výpočet | Ring buffer 4× 250 ms + EMA α = 0,3 |
| Interval odesílání | 250 ms (normální) / 1 000 ms (při AP) |
| Interval VBAT | každých 5 s |
| WiFi AP | 60 s po zapnutí, 192.168.4.1 |
| Deep sleep | 5 min bez BT |
| ADC korekční faktor | 0,6114 (pro ESP32 WROOM-32) |

### Formát BT komunikace

```
CPS=5.00 RATE=2.78              — každých 250 ms
CPS=5.00 RATE=2.78 VBAT=3800mV — každých 5 s
CPS=5.00 BG=240.00              — CurieFinder HW
```

---

> © ATonda — Free to use with attribution &nbsp;|&nbsp; 🇬🇧 [[English version](https://github.com/ATonda/CurieFinder_app/wiki/Manual-EN)](https://github.com/ATonda/CurieFinder_app/wiki/Manual-EN)