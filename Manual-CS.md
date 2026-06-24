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
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#6-panel-trasa">Panel TRASA</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#7-z%C3%A1lo%C5%BEka-body">Záložka BODY</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#8-body-z%C3%A1jmu-poi">Body zájmu (POI)</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#9-heatmapa">Heatmapa</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curiefinder-hw-za%C5%99%C3%ADzen%C3%AD">CurieFinder HW zařízení</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#11-curieb%D1%82-modul--extern%C3%AD-bt-adapt%C3%A9r">CurieBT modul — externí BT adaptér</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#12-kompatibiln%C3%AD-za%C5%99%C3%ADzen%C3%AD-t%C5%99et%C3%ADch-stran">Kompatibilní zařízení třetích stran</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#13-%C5%99e%C5%A1en%C3%AD-probl%C3%A9m%C5%AF">Řešení problémů</a></li>
<li><a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#14-technick%C3%A9-parametry">Technické parametry</a></li>
</ol>
<hr>
<h2>Úvod</h2>
<p>CurieFinder <strong>není náhrada originálních aplikací výrobců dozimetrů</strong>. Je to nástroj určený především pro terénní práci — lokalizaci zdrojů ionizujícího záření, mapování ploch se zvýšenou aktivitou, prospekci a vyhledávání rudných žil a jejich směru. Aplikace je optimalizována pro práci na malém území — typicky v řádech metrů až stovek metrů — kde GPS záznam slouží ke korelaci naměřených hodnot s konkrétními místy v terénu. Není určena pro tvorbu tras na velké vzdálenosti.</p>
<hr>
<h2>1. Ekosystém CurieFinder</h2>
<p>CurieFinder je otevřený ekosystém pro měření ionizujícího záření. Skládá se z Android aplikace, vlastních hardwarových zařízení a podpory kompatibilních přístrojů třetích stran.</p>
<h3>1.1 Aplikace CurieFinder</h3>
<ul>
<li>Zobrazení CPS (impulzů za sekundu) a µSv/h</li>
<li>Průběžný graf a exponenciální klouzavý průměr (EMA)</li>
<li>GPS logování trasy s hodnotami záření → CSV</li>
<li>Heatmapa záření na mapovém podkladu OpenStreetMap</li>
<li>Body zájmu (POI) s ikonami a popisem</li>
<li>Import a export dat (CSV, PNG)</li>
<li>Zvuková signalizace — klik nebo tón</li>
<li>6 jazyků: CS, SK, IT, EN, PL, HU</li>
</ul>
<h3>1.2 CurieFinder HW zařízení</h3>
<p>Vlastní přenosný dozimetr s fotonásobičem (PMT) a krystalickým scintilátorem.</p>
<p><strong>Vlastnosti:</strong></p>
<ul>
<li>Připojení vlastního PMT</li>
<li>Nastavitelné vysoké napětí (HV) do cca 1 200 V</li>
<li>Nastavitelná hlasitost zvukové odezvy</li>
<li>Plynulá dělička četnosti cvakání</li>
<li>Přepínání zvukové odezvy: cvakání / plynulý tón</li>
<li>Při startu automaticky změří 10 s pozadí → odesílá <code>BG=</code> přes Bluetooth</li>
<li>Pozadí (BG) se průběžně dopočítává</li>
<li>Odesílá pouze CPS, 4× za sekundu — µSv/h nepodporuje</li>
<li>Komunikace přes Bluetooth Classic SPP</li>
</ul>
<h3>1.3 CurieBT — externí BT modul</h3>
<p>Firmware pro ESP32 WROOM-32 přidávající Bluetooth konektivitu do libovolného přístroje s GM detektorem. Odesílá data 4× za sekundu. Viz <a href="https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#11-curieb%D1%82-modul--extern%C3%AD-bt-adapt%C3%A9r">kapitola 11</a>.</p>
<h3>1.4 Kompatibilní zařízení třetích stran</h3>

Zařízení | Protokol | CPS | µSv/h | BG | Poznámka
-- | -- | -- | -- | -- | --
CurieFinder HW | BT Classic SPP | ✓ | — | ✓ | Pouze CPS
CurieBT modul | BT Classic SPP | ✓ | ✓ | — | Ext. adaptér
Raysid | BLE | ✓ | ✓ | — | Auto-detect
RadiaCode RC-10x | BLE | ✓ | ✓ | — | Auto-detect
RadPro (FNIRSI GC-01) | USB CDC | ✓ | ✓ | — | RadPro FW 3.1.1+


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
6. [[Panel TRASA](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#6-panel-trasa)](#6-panel-trasa)
7. [[Záložka BODY](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#7-z%C3%A1lo%C5%BEka-body)](#7-záložka-body)
8. [[Body zájmu (POI)](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#8-body-z%C3%A1jmu-poi)](#8-body-zájmu-poi)
9. [[Heatmapa](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#9-heatmapa)](#9-heatmapa)
10. [[CurieFinder HW zařízení](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#10-curiefinder-hw-za%C5%99%C3%ADzen%C3%AD)](#10-curiefinder-hw-zařízení)
11. [[CurieBT modul — externí BT adaptér](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#11-curieb%D1%82-modul--extern%C3%AD-bt-adapt%C3%A9r)](#11-curiebт-modul--externí-bt-adaptér)
12. [[Kompatibilní zařízení třetích stran](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#12-kompatibiln%C3%AD-za%C5%99%C3%ADzen%C3%AD-t%C5%99et%C3%ADch-stran)](#12-kompatibilní-zařízení-třetích-stran)
13. [[Řešení problémů](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#13-%C5%99e%C5%A1en%C3%AD-probl%C3%A9m%C5%AF)](#13-řešení-problémů)
14. [[Technické parametry](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#14-technick%C3%A9-parametry)](#14-technické-parametry)

---

## Úvod

CurieFinder **není náhrada originálních aplikací výrobců dozimetrů**. Je to nástroj určený především pro terénní práci — lokalizaci zdrojů ionizujícího záření, mapování ploch se zvýšenou aktivitou, prospekci a vyhledávání rudných žil a jejich směru. Aplikace je optimalizována pro práci na malém území — typicky v řádech metrů až stovek metrů — kde GPS záznam slouží ke korelaci naměřených hodnot s konkrétními místy v terénu. Není určena pro tvorbu tras na velké vzdálenosti.

---

## 1. Ekosystém CurieFinder

CurieFinder je otevřený ekosystém pro měření ionizujícího záření. Skládá se z Android aplikace, vlastních hardwarových zařízení a podpory kompatibilních přístrojů třetích stran.

### 1.1 Aplikace CurieFinder

- Zobrazení CPS (impulzů za sekundu) a µSv/h
- Průběžný graf a exponenciální klouzavý průměr (EMA)
- GPS logování trasy s hodnotami záření → CSV
- Heatmapa záření na mapovém podkladu OpenStreetMap
- Body zájmu (POI) s ikonami a popisem
- Import a export dat (CSV, PNG)
- Zvuková signalizace — klik nebo tón
- 6 jazyků: CS, SK, IT, EN, PL, HU

### 1.2 CurieFinder HW zařízení

Vlastní přenosný dozimetr s fotonásobičem (PMT) a krystalickým scintilátorem.

**Vlastnosti:**
- Připojení vlastního PMT
- Nastavitelné vysoké napětí (HV) do cca 1 200 V
- Nastavitelná hlasitost zvukové odezvy
- Plynulá dělička četnosti cvakání
- Přepínání zvukové odezvy: cvakání / plynulý tón
- Při startu automaticky změří 10 s pozadí → odesílá `BG=` přes Bluetooth
- Pozadí (BG) se průběžně dopočítává
- Odesílá pouze CPS, 4× za sekundu — µSv/h nepodporuje
- Komunikace přes Bluetooth Classic SPP

### 1.3 CurieBT — externí BT modul

Firmware pro ESP32 WROOM-32 přidávající Bluetooth konektivitu do libovolného přístroje s GM detektorem. Odesílá data 4× za sekundu. Viz [[kapitola 11](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#11-curieb%D1%82-modul--extern%C3%AD-bt-adapt%C3%A9r)](#11-curiebт-modul--externí-bt-adaptér).

### 1.4 Kompatibilní zařízení třetích stran

| Zařízení | Protokol | CPS | µSv/h | BG | Poznámka |
|---|---|:---:|:---:|:---:|---|
| CurieFinder HW | BT Classic SPP | ✓ | — | ✓ | Pouze CPS |
| CurieBT modul | BT Classic SPP | ✓ | ✓ | — | Ext. adaptér |
| Raysid | BLE | ✓ | ✓ | — | Auto-detect |
| RadiaCode RC-10x | BLE | ✓ | ✓ | — | Auto-detect |
| RadPro (FNIRSI GC-01) | USB CDC | ✓ | ✓ | — | RadPro FW 3.1.1+ |

> **µSv/h** se zobrazuje pouze pokud zařízení odesílá `RATE=` v datovém paketu.
> **BG** (pozadí) se zobrazuje pouze pokud zařízení odesílá `BG=`. Aktuálně pouze CurieFinder HW.

---

## 2. Instalace a první spuštění

### 2.1 Instalace aplikace

Nainstalujte APK soubor přímo do telefonu. Minimální Android: **8.0 (API 26)**.

> ⚠️ Povolte instalaci z neznámých zdrojů: **Nastavení → Bezpečnost → Neznámé zdroje**

### 2.2 Potřebná oprávnění

| Oprávnění | K čemu slouží |
|---|---|
| Přístup k poloze (přesná) | GPS logování trasy, zobrazení polohy na mapě |
| Poloha na pozadí | Nepřerušený GPS záznam při zamčeném displeji |
| Bluetooth | Připojení k CurieFinder HW, CurieBT, Raysid, RadiaCode |
| Bluetooth scan | Vyhledání BLE zařízení v průvodci (Android 12+) |
| USB | Připojení RadPro přes USB CDC kabel |
| Oznámení | Stavové oznámení aktivního záznamu (Android 13+) |

### 2.3 Průvodce připojením

Po prvním spuštění se automaticky otevře průvodce. Lze ho kdykoli otevřít klepnutím na stavový blok vpravo nahoře.

Průvodce zobrazuje:
- **Naše zařízení** — naposledy používaná zařízení CurieFinder/CurieBT
- **Ostatní spárovaná zařízení** — ostatní BT zařízení spárovaná v Androidu
- **Tlačítko HLEDAT NOVÉ ZAŘÍZENÍ** — spustí 10s BLE sken pro Raysid a RadiaCode

Po úspěšném připojení se v horní části průvodce zobrazí zelený pruh s názvem připojeného zařízení. Název zařízení se zobrazuje také ve stavovém řádku za ikonou BT / USB.

### 2.4 Spárování BT zařízení v Androidu

Před použitím průvodce musí být BT zařízení spárováno v systémovém nastavení Bluetooth. Aplikace sama párování neprovádí.

1. Otevřete **Nastavení → Bluetooth** na telefonu.
2. Zapněte CurieFinder HW nebo CurieBT modul.
3. Vyhledejte název začínající "CurieFinder" nebo "CurieBT".
4. Klepněte a potvrďte párování. PIN není vyžadován.
5. Vraťte se do aplikace — zařízení se zobrazí v průvodci.

> ⚠️ Párování provádějte vždy přes systémové nastavení Bluetooth v Androidu.

---

## 3. Připojení zařízení

### 3.1 CurieFinder HW / CurieBT — Bluetooth Classic SPP

Obě zařízení komunikují přes Bluetooth Classic SPP — kontinuální datový stream bez zpoždění BLE connection intervalu.

> ⚠️ BT Classic SPP podporuje pouze originální ESP32 WROOM-32/WROVER. Varianty ESP32-S3, C3 a S2 jej nepodporují.

### 3.2 BLE zařízení — Raysid a RadiaCode

Aplikace je automaticky rozpozná při BLE skenu v průvodci.

1. Klepněte na stavový blok → otevře se průvodce.
2. Klepněte na **HLEDAT NOVÉ ZAŘÍZENÍ** — 10s BLE sken.
3. Vyberte zařízení ze seznamu.

### 3.3 RadPro — pouze USB CDC

Vyžaduje firmware RadPro 3.1.1+. Připojuje se výlučně přes kabel **USB-C/USB-C**.

> 🔴 **Správné pořadí:** Nejprve zapněte RadPro, teprve poté připojte USB kabel. Připojení USB před zapnutím způsobí, že RadPro nenabootuje správně.

1. Zapněte přístroj RadPro.
2. Připojte kabel USB-C/USB-C.
3. Potvrďte dotaz na USB přístup v Androidu.

> ⚠️ Pokud přístroj nereaguje, proveďte reset jehličkem do otvoru vedle USB konektoru.

### 3.4 Offline režim

V průvodci klepněte na **OFFLINE** — aplikace funguje bez připojeného zařízení (prohlížení tras, heatmapa, POI).

### 3.5 Automatické opakové připojení

Při výpadku BT spojení aplikace automaticky opakuje připojení každých 10 sekund.

---

## 4. Hlavní obrazovka

### 4.1 Displej CPS a µSv/h

Klepnutím na hlavní displej přepínáte mezi CPS a µSv/h — dostupné pouze pokud zařízení odesílá `RATE=`.

| Prvek | Popis |
|---|---|
| CPS | Impulzy za sekundu — surová hodnota z detektoru |
| µSv/h | Dávkový příkon z `RATE=` — ne všechna zařízení odesílají |
| PRŮMĚR | Exponenciální klouzavý průměr (EMA) |
| POZADÍ (BG) | Přirozené pozadí — pouze pokud zařízení odesílá `BG=` |
| CPS/BG | Poměr aktuální hodnoty k pozadí — pouze s `BG=` |
| VBAT | Napětí baterie zařízení — pouze pokud odesílá `VBAT=` |
| RSSI | Síla BT signálu v dBm |

**Frekvence aktualizace:**

| Zařízení | Frekvence |
|---|---|
| CurieFinder HW | 4× za sekundu |
| CurieBT modul | 4× za sekundu |
| RadPro (USB) | 1× za sekundu |
| Raysid | každé 4–5 s |
| RadiaCode RC-10x | 1× za sekundu |

### 4.2 Průměr a pozadí (BG)

Radioaktivní rozpad je náhodný děj — impulzy nepřicházejí rovnoměrně. Okamžitá hodnota CPS proto přirozeně kolísá i při konstantní aktivitě zdroje. Aplikace tento rozptyl potlačuje exponenciálním klouzavým průměrem (EMA), který dává vyšší váhu novějším měřením. Výsledkem je stabilnější hodnota reagující plynule na skutečné změny záření — bez zbytečného šumu.

Pozadí (BG) se zobrazuje pouze pokud připojené zařízení odesílá `BG=`. CurieFinder HW ho měří automaticky prvních 10 sekund po zapnutí a průběžně dopočítává. Ostatní zařízení `BG=` neodesílají — pole pozadí zůstane prázdné.

### 4.3 Poměr CPS/BG

Hodnota 1,0 odpovídá přirozenému pozadí. Nad 1 = zvýšené záření. Dostupné pouze s `BG=`.

### 4.4 Zvuková signalizace

| Režim | Chování |
|---|---|
| ZVUK (vypnuto) | Ticho |
| KLIK | Kliknutí při každém impulzu. Hlasitost podle poměru CPS/BG. |
| TÓN | Plynulý tón — výška a hlasitost podle CPS. |

### 4.5 Reset průměru a grafu

- **⟳ VYNULOVAT** — resetuje průběžný průměr
- **⟳ VYNULOVAT GRAF** — vymaže historii v grafu

Uložená CSV data ani GPS log tím nejsou dotčeny.

---

## 5. Mapa a GPS

### 5.1 Mapová lišta

Na spodní hraně mapy se nachází lišta s tlačítky:

| Tlačítko | Funkce |
|---|---|
| LOG | Spustit / zastavit GPS záznam |
| 📊 GRAF | Zobrazit / skrýt průběhový graf na mapě |
| 🎨 VZHLED | Panel mapových podkladů a barevné škály tras |
| 📂 TRASA | Otevřít panel správy uložených tras |
| 🌡️ HEAT | Otevřít panel heatmapy |

### 5.2 Přepínání mapových podkladů

Dostupné v panelu **🎨 VZHLED**. Podporuje OpenStreetMap a další tile servery.

### 5.3 Sledování polohy (follow mód)

Mapa automaticky sleduje GPS polohu telefonu. Ruční posun mapy follow mód dočasně pozastaví — obnoví se automaticky.

### 5.4 Kompas a orientace mapy

Kompasová růžice zobrazuje světové strany N/S/E/W. Klepnutím přepínáte mezi severem nahoře a sledováním směru pohybu.

### 5.5 GPS záznam

1. Klepněte na **LOG** — volitelně zadejte poznámku k logu (název lokality apod.).
2. Aplikace zaznamenává body s GPS souřadnicemi, CPS a časovým razítkem.
3. Pro zastavení klepněte znovu na LOG a potvrďte.
4. Soubor CSV se uloží automaticky.

> ℹ️ Záznam pokračuje i při zamčeném displeji — vyžaduje oprávnění pro polohu na pozadí.

### 5.6 Obnova přerušeného logu

Pokud aplikace neočekávaně skončí, při příštím spuštění detekuje nedokončený log. Soubor CSV zůstává na disku nedotčen.

---

## 6. Panel TRASA

Panel tras se otevírá tlačítkem **📂 TRASA** na mapové liště.

### 6.1 Seznam souborů

Zobrazuje všechny uložené CSV soubory. Každý řádek obsahuje:
- **Zaškrtávací pole (zelené)** — zobrazit / skrýt trasu na mapě
- **Název a datum** souboru, volitelně poznámka
- **Zaškrtávací pole (žluté)** — vybrat soubor pro akce (smazat, sdílet...)

Klepnutím na řádek aplikace přeskočí na danou trasu v mapě. Dlouhým stiskem otevřete editor poznámky.

### 6.2 Třídění

Tlačítka v záhlaví panelu:
- **📅** — třídit podle data (nejnovější nahoře)
- **AZ** — třídit abecedně
- **✏️** — třídit podle poznámky

### 6.3 Zobrazení a skrytí tras

Tlačítko **👁 VŠE** cykluje třemi režimy:
- **VŠE** — zobrazí všechny trasy najednou
- **VÝBĚR** — zobrazí pouze trasy zaškrtnuté ze seznamu
- **SKRÝT** — skryje všechny trasy z mapy

Jednotlivou trasu lze zobrazit nebo skrýt zeleným zaškrtávacím polem na jejím řádku.

### 6.4 Akce nad vybranými soubory

Vyberte soubory žlutým zaškrtávacím polem a použijte tlačítka:
- **🗑 SMAZAT** — smazat vybrané soubory (nevratné, vyžaduje potvrzení)
- **📤 SDÍLET** — sdílet přes Android (e-mail, Disk Google, Bluetooth...)
- **💾 RAM** — uložit aktuální session z paměti (bez GPS souřadnic)
- **📥 IMPORT** — importovat CSV soubor z úložiště telefonu

### 6.5 Formát CSV

```
# CurieFinder CSV v1
# title=Název trasy
# created=2026-05-28 10:50:00

timestamp,lat,lon,cps,poi,label,icon,rate
2026-05-28 10:50:15,50.0872,14.4213,5.20,,,,2.89
```

### 6.6 Vlastní CSV — důlní díla a vrstvy

Libovolný CSV soubor s hlavičkou `lat,lon,label` lze importovat jako vlastní vrstvu:

```
# CurieFinder
lat,lon,label,icon,desc
50.0872,14.4213,Štola Antonín,mine,Hloubka 45m
```

> ℹ️ Soubory s názvem `CF_heat_` jsou automaticky rozpoznány jako heatmapy a zobrazí se v sekci HEATMAPY záložky BODY.

---

## 7. Záložka BODY

Záložka **📍 BODY** (přepínač záložek dole) obsahuje dvě sekce:

### 7.1 Sekce HEATMAPY

Správa uložených heatmap. Každá heatmapa má:
- **Zaškrtávací pole (zelené)** — zobrazit / skrýt heatmapu na mapě
- **Název** — upravitelný dlouhým stiskem
- **Zaškrtávací pole (žluté)** — vybrat pro akce

**Tlačítko VŠE / VÝBĚR / SKRÝT** (cyklické) — přepíná viditelnost všech heatmap.

Tlačítka akcí: **DAT** (třídit dle data), **AZ** (abecedně), **SMAZAT**, **SDÍLET**, **IMPORT**

Krátký klik na heatmapu v seznamu přeskočí na ni v mapě.
Dlouhý stisk otevře přejmenování.

### 7.2 Sekce BODY (POI)

Správa bodů zájmu. Viz [[kapitola 8](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#8-body-z%C3%A1jmu-poi)](#8-body-zájmu-poi).

---

## 8. Body zájmu (POI)

### 8.1 Přidání bodu

1. Na záložce MAPA klepněte na ikonu zaměřovacího kříže 🎯 (nebo přes menu bodu).
2. Přesuňte mapu tak, aby střed odpovídal požadované poloze.
3. Potvrďte ✅ nebo zrušte ❌.
4. Zadejte název, volitelně popis a vyberte ikonu.

### 8.2 Přesun bodu

V detailu bodu (klepnutí na bod v mapě) zvolte **Přesunout**:
- Na aktuální GPS pozici telefonu
- Na střed aktuálního zobrazení mapy

### 8.3 Zobrazení a skrytí POI

V menu bodu (ikona 🎯 → Zobrazit/skrýt body) nebo v záložce BODY přes zaškrtávací pole.

### 8.4 Smazání bodu

V detailu bodu klepněte na Smazat. Smazání je nevratné.

---

## 9. Heatmapa

### 9.1 Co je heatmapa

Barevná vizualizace prostorového rozložení intenzity záření na mapovém podkladu. Generuje se z bodů GPS tras metodou IDW (Inverse Distance Weighting — interpolace váhovaná inverzní vzdáleností). Přechod barev: zelená → žlutá → oranžová → červená.

### 9.2 Panel HEAT

Panel se otevírá tlačítkem **🌡️ HEAT** na mapové liště. Obsahuje parametry generování a ovládací tlačítka.

### 9.3 Parametry generování

| Parametr | Popis | Výchozí |
|---|---|---|
| Radius oblasti (m) | Poloměr oblasti kolem středu mapy, ze které se berou body | 100 m |
| Max vzdál. bodů (m) | Body vzdálenější od sebe se nespojí | 3 m |
| Rozlišení gridu (m) | Přesnost výpočetní mřížky — menší = detailnější, pomalejší | 1 m |
| Průhlednost (%) | Průhlednost heatmapy přes mapový podklad | 100 % |

> ℹ️ **Oblast zájmu (ROI):** Heatmapa se generuje vždy z oblasti kolem **středu aktuálního pohledu mapy**. Před generováním přesuňte mapu tak, aby střed ležel na místě zájmu. Poloměr oblasti určuje, kolik okolních metrů se zahrne do výpočtu.

### 9.4 Generování

1. V panelu TRASA zaškrtněte trasy, ze kterých chcete heatmapu generovat.
2. Přesuňte mapu na místo zájmu (střed mapy = střed oblasti výpočtu).
3. Nastavte parametry v panelu HEAT.
4. Klepněte na **⚡ GENEROVAT**.

### 9.5 Přidání dat k existující heatmapě

Tlačítko **➕ PŘIDAT K EXISTUJÍCÍ** přidá body z nově vybraných tras k již vygenerované heatmapě. V každé buňce mřížky se použije maximum z obou zdrojů. Umožňuje postupné rozšiřování bez nutnosti přegenerovat vše.

### 9.6 Viditelnost a smazání

- **👁️ ZOBRAZIT/SKRÝT** — přepíná viditelnost aktuální heatmapy bez ztráty dat
- **🗑️ SMAZAT** — odstraní aktuální heatmapu z paměti (zdrojová CSV data zůstávají)

Uložené heatmapy jsou k dispozici v záložce **BODY → sekce HEATMAPY**.

### 9.7 Export PNG

Tlačítko **🖼️ EXPORT PNG** uloží heatmapu jako obrázek 1024×1024 px s mapovým podkladem OSM.

> ⚠️ Export PNG vyžaduje aktivní připojení k internetu pro stažení mapových dlaždic.

---

## 10. CurieFinder HW zařízení

Přenosný dozimetr s PMT a krystalickým scintilátorem. Komunikuje přes BT Classic SPP, odesílá data 4× za sekundu.

- **Zapnutí:** krátký stisk tlačítka napájení
- **Vypnutí:** podržení tlačítka napájení 3 sekundy
- **Nabíjení:** USB-C (červená = nabíjí, zelená = nabito, ~2–3 hodiny)
- **Spárování:** viz kapitola 2.4

---

## 11. CurieBT modul — externí BT adaptér

Firmware pro ESP32 přidávající Bluetooth konektivitu do libovolného přístroje s GM detektorem.

### 11.1 Podporované desky

> 🔴 BT Classic SPP podporuje **pouze ESP32 WROOM-32 / WROVER**.

| Varianta | BT Classic SPP | BLE NUS |
|---|:---:|:---:|
| ESP32 WROOM-32 / WROVER | ✓ | ✓ |
| ESP32-S3 | — | ✓ |
| ESP32-C3 | — | ✓ |
| ESP32-S2 | — | — |

### 11.2 Hardwarové zapojení

**GPIO 23 — vstup impulzů (max. 3,3 V)**

```
V_komp ── R1 ──┬── GPIO 23 (ESP32)
               │
              R2
               │
             GND
```

`V_GPIO = V_komp × R2 / (R1 + R2)` — podmínka: V_GPIO < 3,3 V

| R1 (kΩ) | R2 (kΩ) | V při 5V vstupu |
|:---:|:---:|:---:|
| 10 | 18 | 2,81 V ✓ |
| 22 | 33 | 3,00 V ✓ |
| 100 | 100 | 2,50 V ✓ |

**GPIO 34 — měření napětí baterie (max. 3,3 V, input-only)**

| Typ baterie | Max. Vbat | R1 (kΩ) | R2 (kΩ) |
|---|:---:|:---:|:---:|
| Li-Ion / LiPo 1S | 4,2 V | 100 | 150 |
| 3× AA NiMH | 3,9 V | 100 | 100 |
| 4× AA alkalické | 6,4 V | 100 | 56 |
| 9 V blok | 9,5 V | 100 | 39 |
| 12 V | 12,6 V | 100 | 27 |

### 11.3 Konfigurační WiFi portál

Po každém zapnutí se na **60 sekund** spustí WiFi AP.

1. Připojte se k síti: `CurieBT 192.168.4.1`
2. Otevřete v prohlížeči: `http://192.168.4.1`

**Sekce BT & WiFi:** název zařízení (max. 20 znaků), WiFi heslo (min. 8 znaků)

**Sekce GM trubice:**

| Trubice | Citlivost (CPM/µSv/h) | Faktor (µSv/CPS) |
|---|:---:|:---:|
| SBM-20 | 108 | 0,5556 |
| SBM-19 | 150 | 0,4000 |
| SI-3BG / LND-712 | 120 | 0,5000 |
| SI-22G | 470 | 0,1277 |
| J305 | 108 | 0,5556 |

**Sekce Baterie (VBAT):** zapnout odesílání VBAT=, zadat R1 a R2

### 11.4 Deep sleep

Modul přejde do deep sleep po **5 minutách bez BT připojení**. Probuzení: reset EN/RST nebo odpojení napájení.

---

## 12. Kompatibilní zařízení třetích stran

### 12.1 Raysid

BLE dozimetr, automaticky rozpoznán při BLE skenu. Odesílá CPS i µSv/h, frekvence ~4–5 s.

### 12.2 RadiaCode RC-10x

BLE spektrometr, automaticky rozpoznán. Odesílá CPS i µSv/h, frekvence 1 s.

### 12.3 RadPro (FNIRSI GC-01) — pouze USB CDC

Vyžaduje RadPro FW 3.1.1+. Frekvence 1× za sekundu. Viz [[kapitola 3.3](https://claude.ai/chat/1314c469-ed48-4368-b2c8-0eac31989763#33-radpro--pouze-usb-cdc)](#33-radpro--pouze-usb-cdc) — důležité pořadí připojení.

### 12.4 Nastavení GM faktoru

Faktor pro přepočet CPS → µSv/h se nastavuje v konfiguračním portálu CurieBT (kapitola 11.3).

`µSv/CPS = 60 / citlivost [CPM/µSv/h]`

Příklad: SBM-20 → 60/108 = **0,5556 µSv/CPS**

---

## 13. Řešení problémů

| Problém | Příčina | Řešení |
|---|---|---|
| Aplikace se nepřipojí | Zařízení není spárováno | Spárujte v Nastavení → Bluetooth |
| Zařízení není vidět v BT | Deep sleep | Reset EN/RST nebo odpojení napájení |
| 0,00 CPS při záření | Vadné zapojení GPIO 23 | Zkontrolujte zapojení, ověřte voltmetrem |
| VBAT chybná hodnota | Špatné R1/R2 | Zkontrolujte v portálu 192.168.4.1 |
| GPS nezaznamenává | Chybí oprávnění | Povolte polohu na pozadí |
| Portál 192.168.4.1 nereaguje | 60s okno vypršelo | Resetujte modul |
| RadPro nerozpoznán | Špatné pořadí připojení | Nejprve zapnout RadPro → pak USB |
| Export PNG bez mapy | Není internet | Zkontrolujte připojení |
| Heatmapa prázdná / málo bodů | Střed mapy mimo trasu | Přesuňte mapu na místo trasy, pak generujte |

---

## 14. Technické parametry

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